---
title: Transformer 入门
categories: 学习笔记
tags:
  - LLM
  - Transformer
abbrlink: 17401
date: 2026-11-02 19:27:04
mathjax: true
---

学变形金刚, 写点总结

哎 怎么突然好像就要被时代碾死了

看看能不能死个明白

<!--more-->

# Tokenizer

## Character-based tokenization

没什么好说的, 就是 Unicode character 和 码点 的一一转换

压缩率取决于 Unicode

词表太大了, 不常用的 character 浪费空间

## Byte-based tokenization

按字节分词原样存, 词表大小 256

压缩率为 1, 太小了

## Word-based tokenization

按单词分词

```python
segments = regex.findall(r"\w+|.", string)  # @inspect segments
```

词表太大, 不常用的词浪费空间

## BPE (*Byte Pair Encoding*)

先按字节原样存, 然后按已知的 word 中不同 token 连续出现的概率, 从大到小合并 token

```python
def train_bpe(string: str, num_merges: int) -> BPETokenizerParams:  # @inspect string, @inspect num_merges
    # Start with the list of bytes of string.
    indices = list(map(int, string.encode("utf-8")))  # @inspect indices
    merges: dict[tuple[int, int], int] = {}  # index1, index2 => merged index
    vocab: dict[int, bytes] = {x: bytes([x]) for x in range(256)}  # index -> bytes
    for i in range(num_merges):
        # Count the number of occurrences of each pair of tokens
        counts = defaultdict(int)
        for index1, index2 in zip(indices, indices[1:]):  # For each adjacent pair
            counts[(index1, index2)] += 1  # @inspect counts
        # Find the most common pair.
        pair = max(counts, key=counts.get)  # @inspect pair
        index1, index2 = pair
        # Merge that pair.
        new_index = 256 + i  # @inspect new_index
        merges[pair] = new_index  # @inspect merges
        vocab[new_index] = vocab[index1] + vocab[index2]  # @inspect vocab
        indices = merge(indices, pair, new_index)  # @inspect indices
    return BPETokenizerParams(vocab=vocab, merges=merges)
```

# 残差网络

学差值 $H(x) - x$ 比直接学目标值 $H(x)$ 效果好

- 直接学 $H(x)$ 很难学习到恒等映射
- 梯度问题

## Norm

传统 postNorm 放在残差 $H(x)$ 和 $x$ 相加之后, 现在基本都使用 preNorm: 放在进入 $H(x)$ 之前

![post or pre Norm](../pictures/261105A.png)

好处是避免像 postNorm 一样层数多的时候求梯度时会出现多个矩阵连乘可能导致的梯度问题 $\frac{\partial x_L}{\partial x_0} = \prod_{l=0}^{L-1} J_{\operatorname{LN},l}(I+J_{F,l})$, 坏处是 $x$ 本身不经过 Norm

- LayerNorm: $y_i=\frac{x_i-\mu}{\sqrt{\sigma^2+\epsilon}}$
- RMSNrom: $y_i=\frac{x_i}{\sqrt{\frac{1}{d}\sum_{i=1}^{d}x_i^2+\epsilon}}$, 其中 $RMS(x)=\sqrt{\frac{1}{d}\sum_{i=1}^{d}x_i^2}=\sqrt{\mathbb{E}(X^2)}=\sqrt{\operatorname{Var}(X) + \mathbb{E}(X^2)}$, RMSNorm 一般用在 $H(X)$ 路径上, 保留偏差是有必要的, 所以不用减均值, 也因此计算量更小

不减偏置还有一个好处就是减小访存压力, 虽然 FLOPS 没多少, 但是访存带来的时间消耗占比挺大的; 其实 FFN 也没什么人加偏置了, 效果有限 $\mathrm{FFN}(x) = \sigma(xW_1+b_1)W_2+b_2 \to \mathrm{FFN}(x) = \sigma(xW_1)W_2$

## FFN (*Feed-Forward Network*)

升维 激活 降维

### 激活函数

太多了, 是因为好水论文吗

### MoE

一个大 FFN 效率太低了, 拆成多个, 由 router 判断每个 token 用哪(些)个专家, 然后合并结果

好像还有对 attn 搞 MoE 的, 比较少

共享专家: 每个 token 都经过的大 FFN; 实测似乎没什么效果

#### router

- topK: 每个模型一个可训练的向量, 每个 token 和这个向量做运算得出权重, 挑出 top K 个专家, softmax 权重; 然后每个专家的结果对权重加权求和
- hash: 战力计算单位
- RL to learn routes: 现在没什么人用了
- 整体分派: 把一组 token 看做一个整体, 让整体的分数尽可能高


## 位置编码

### RoPE

TODO

### NoPE

K3 好像用的这个, 看起来挺有趣的

## Attention

### flash attention

先定义下常用变量

$$
\begin{flalign*}
Q_{N \times d} &= X_{N \times d_{token}}W_{d_{token} \times d} && \\
O_{N \times d} &= \mathrm{attn} = \mathrm{softmax}(\frac{QK^T}{\sqrt{d}})V && \\
S_{N \times N} &= \frac{QK^T}{\sqrt{d}} && \\
P_{N \times N} &= \mathrm{softmax}(S) && \\
m_{N \times 1} &= \mathrm{rowmax}(S) && \\
l_{N \times 1} &= \mathrm{rowsum}(\exp(S - m)) && \\
O_{N \times d} &= PV && \\
\end{flalign*}
$$

`safe_softmax(X)[i] = expf(X[i] - max(X)) / sum( expf( X[i] - max(X) ) )`

$N$ 通常很大, 考虑分 Tile

$Q, O$ 分 $T_r = \frac{N}{B_r}$ 片, $Q_i, O_i: B_r \times d$

$K, V$ 分 $T_c = \frac{N}{B_c}$ 片, $K_i, V_i: B_c \times d$

$m, l$ 分 $T_r$ 片, $m_i, l_i: B_r \times 1$

#### V1

考虑要得到 $O_{i, j}$ 的话, 需要 $P_{i, :} \cdot V_{:, j}$

而 $P_{i, :}$ 需要 

$$
\frac{\exp(\frac{1}{\sqrt{d}} \times Q_{i, :} \times K^T  - m_i)}{l_i}
$$

$K_{N \times d}$ 按 $N$ 方向分片后, $K^T$ 被分成了横向的几块, 每一列是被完整保存的

$Q_{N\times d} \times K^T_i$ 是最终 $Q \times K^T$ 的一部分, 在经过**全局** softmax 处理后, 这部分 乘上 $V_i$ 就是 $O_{N\times d}$ 的一部分贡献

(当然每次循环的时候我们是没有全局 softmax 的, 所以需要 online softmax 的技术去算贡献)

要求最终值只需要把不同 $K V$ 块得出的 $O$ 加起来即可

```
for each K/V block:
    load K[j],V[j]

    for each Q block:
        load Q[i], O[i], l[i], m[i] // 这里读取 l 和 m, 将来 K^T 向右遍历的时候需要更新他们
        compute
        store O, l, m
```

$Q$ 和 $O$ 也太大, 需要分块, 所以内层是 $Q$ 和 $O$ 用同一个坐标和块数; 实际上将整个内层循环看成一个整体, 我们可以当他是一个完整的 $Q$ 和 $O$

#### V2

我们发现 K V Tile 的每次迭代, 要读一遍 Q O l m, 写一遍 O l m, 内存内存太贵了, 考虑怎么优化

K V 是只读的, 不需写入, 交换 K V 循环到里层的话, 访问 K V 的次数变多了, 但是写入 O l m 的次数少了

```
for each Q block:
    load Q
    init O, l, m

    for each KV block:
        load K,V
        update O, l, m

    store O
```

##### split K -> split Q

V1 对 K 的行做并行, 每个 warp 只能拿到一部分贡献, 还需要 shared mem 做最终计算

Q 的行间是独立的, 改为对 Q 的行做并行, 每个 warp 都能拿到最终数据, 可以避免 shared mem 的消耗

#### V3

Hopper 增加了 TMA 和 Tensor Core, 和 Cuda Core 可以并行运行

因此改为 producer warp 加载到 Tensor Core 需要的地方, consumer warp 直接获取 Tensor 的矩阵计算结果


[参考](https://zhuanlan.zhihu.com/p/2068355332049522938)


### MHA

MHA 在 decode 时的算数强度太差了 ($bnd^2$ 次计算, 读之前的 KV 和计算当前 KV 读取投影矩阵 $W_K, W_V$ 总共需要 $bn^2d + nd^2$ 次访存), 考虑怎么优化

#### MQA

把 KV 都只保留一个头, 访存就少了 ($bnd + bn^2\frac{d}{h} + nd^2$)

Q 依然保持 h 个头, 每个头分别和 KV 做 attn, 结果 concat 起来

质量可能下降

#### GQA

多给 KV 留几个头, 每个头固定对应一个范围的 Q 的头

然后和 MQA 差不多

质量下降的少点 总之就是取舍

#### MLA (*Multi-Head Latent Attention*)

存储时降维, 压缩 KV 的维数, 计算时再升回来

有点像 FFN; 或者说类似 Block Floating Point, 抽出来一个 $c^{KV}$

$$
q_i^\top k_i
=q_i^\top W_i^{UK}c^{KV}
=\left((W_i^{UK})^\top q_i\right)^\top c^{KV}
$$

(那为什么不直接把 QKV 的维数超参数降下来)

这个过程中对位置编码有一些要求

### Linear attention

$attn = \rho(QK^T)V$

attention 计算和空间大主要都是因为 $Q_{n\times d}K^T$ 得出来的那个 $n\times n$ 大矩阵

如果 $\rho$ 是恒等变化, $(QK^T)V = Q(K^TV)$, 就简单多了 ($2nd_kd_v$)

还有更好的性质: 考虑 $O$ 每一行 (也就是每个 token) $o_t$ 的计算过程

(学术上一般把 $q_t$ 看做 $Q$ 的第 $t$ 行的**列**表示, $q_t^T$ 才代表 $Q$ 的某一行, $k_t, v_t$ 同理; 我感觉有点扯淡, 下文还是直接用 $q_t$ 代表第 $t$ 行)

$$
\begin{aligned}
s_t &= \frac{1}{\sqrt{d}}(QK^T)_t = \frac{1}{\sqrt{d}}(q_tK^T) \\
o_t &= \frac{1}{\sqrt{d}}s_tV \\
&= \frac{1}{\sqrt{d}}\begin{bmatrix} q_tk_1^T & \cdots & q_tk_N^T \end{bmatrix} \begin{bmatrix} v_1\\ \vdots\\ v_N \end{bmatrix} \\
&= \frac{1}{\sqrt{d}}\sum_{i=1}^{N}(q_tk_i^T)v_i \\
&= \frac{1}{\sqrt{d}}q_t\sum_{i=1}^{N}k_i^Tv_i
\end{aligned}
$$

我们设 $S_t = \sum_{i=1}^{t}k_i^Tv_i$, 则 $o_t = \frac{1}{\sqrt{d}}q_tS_t$, 且 $S_t = S_{t - 1} + k_t^Tv_t$

有点像 RNN

可以加一点遗忘: $S_t = \gamma S_{t - 1} + k_t^Tv_t$

一般把线性注意力和全注意力掺和着用, 效果差的不会太大

### Sparse attention

### Sliding window attention

# 训练

## Init

对于 $y = x_{d}W_{d\times d}$, 假设 $x_i\sim \mathcal{N}(0,1), \, W_{ij}\sim \mathcal{N}(0,1)$ 且相互独立

由 $\operatorname{Var}(aX+bY)=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y)$ 和 $\operatorname{Var}(XY) =E[X^2Y^2]-(E[XY])^2$

$$
\begin{aligned}
\operatorname{Var}(y_j)
&=\operatorname{Var}\left(\sum_{i=1}^{d}x_iW_{ij}\right)\\
&=\sum_{i=1}^{d}\operatorname{Var}(x_iW_{ij})\\
&=d\\
\operatorname{Std}(y_j)&=\sqrt{d}
\end{aligned}
$$

为了避免方差随维数增长而增长导致的梯度不稳定, 初始化的时候一般会使用 `w = nn.Parameter(torch.randn(input_dim, output_dim) / np.sqrt(input_dim))`

Attn 中的分母原因也是类似的

## 反向传播

- 总得来说就是保存计算图, 然后链式法则, 基础操作查表

- 一般认为反向传播的计算量是前向的两倍:

    对于线性层 $Y=XW$, 前向传播需要一次矩阵乘法, 而反向传播需要两次矩阵乘法: 
    
    $$
    \begin{aligned}
    \frac{\partial L}{\partial W}&=X^T\frac{\partial L}{\partial Y}\\
    \frac{\partial L}{\partial X}&=\frac{\partial L}{\partial Y}W^T
    \end{aligned}
    $$
    
    其实主要就是前一层的梯度计算需要这一层的 $\frac{\partial L}{\partial X}$, 所以得多算一个

## 优化器

没什么好说的, 主要就是要避免震荡和学不了东西

- SGD (*Stochastic Gradient Descent*): $\theta_{t+1}=\theta_t-\eta g_t$, 随机指的是 Loss 是由随机抽取的样本得出的
- Momentum: 令 $v_t=\beta v_{t-1}+g_t$, 更新: $\theta_{t+1}=\theta_t-\eta v_t$
- AdaGrad: 令 $G_t=G_{t-1}+g_t^2$, 更新: $\theta_{t+1} = \theta_t- \frac{\eta}{\sqrt{G_t}+\epsilon}g_t$
- RMSProp: 令 $s_t=\beta s_{t-1}+(1-\beta)g_t^2$, 更新: $\theta_{t+1} = \theta_t- \frac{\eta}{\sqrt{s_t}+\epsilon}g_t$
- Adam:
$$
\begin{aligned}
m_t&=\beta_1m_{t-1}+(1-\beta_1)g_t\\
v_t&=\beta_2v_{t-1}+(1-\beta_2)g_t^2\\
\hat m_t&=\frac{m_t}{1-\beta_1^t}\\
\hat v_t&=\frac{v_t}{1-\beta_2^t}\\
\theta_{t+1} &= \theta_t- \eta\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}
\end{aligned}
$$ 

## Scaling law

一个经验公式, 可以用小模型的经验估算大模型的一些特征: 例如需要多少数据、超参数的取值、目标能否靠放大规模解决

$$
L(N)=L_{\infty}+\frac{A}{N^\alpha}
$$

- $L(N)$: 使用 $N$ 个训练样本时的测试损失
- $L_{infty}$: 数据量趋于无穷时的理论损失下限
- $A$: 模型、数据质量等决定的常数系数
- $\alpha$: 模型、数据质量等决定的常数指数, 也叫缩放指数

### 可能的解释

和概率论比较相关 TODO

# 推理

- Symbols denote dimensions (and their length): B (batch), T (sequence), D (model dim), H (head dim)
    - Example: $\mathrm{BT\textcolor{red}{D} \times \textcolor{red}{D}H \rightarrow BTH}$
- <font color=#b11d23>Contracting (red)</font> dimensions appear in both operands and disappear from result
- Regular (black) dimensions appear in one operand and stay in result
    - Example: $\mathrm{\textcolor{blue}{B}\textcolor{red}{D}\times\textcolor{blue}{B}\textcolor{red}{D}\rightarrow B}$
- <font color="#0000FF">Batching (blue)</font> dimensions appear in both operands and stay in result

![decode](../pictures/261109B.png)

Conventions:

- F = 4 D (MLP up-projects into 4x the model dimension)
- D = N H (model dimension split across N heads)
- N = K G (for GQA, number of heads split across K groups)
- S = T (during training, condition on S input tokens to predict T output tokens)

## 常见实现

```text
+-------------------------------------------------------------------------+
| 1. Frontend (API Server / Input & Output Processor)                     |
|                                                                         |
|   HTTP Request (Text) ---> [ Tokenizer ] ---> Request (Token IDs)       |
|   HTTP Stream  (Text) <--- [Detokenizer] <--- Stream Output             |
+----------------------------------|------------------------^-------------+
                                   |                        |
                    New Request    |                        | 2. Delta Token IDs
                    (Token IDs +   |                        |    + Finish Reason
                    SamplingParams)|                        |
                                   v                        |
+-------------------------------------------------------------------------+
| 2. Scheduler (Control Plane)                              |             |
|                                                           |             |
|   +-------------------+      +------------------------+   |             |
|   | WAITING / RUNNING | <--> | KV Cache Block Manager |   |             |
|   |   Request Queues  |      | (Logical -> Physical)  |   |             |
|   +-------------------+      +------------------------+   |             |
|        |         ^                        ^               |             |
|        |         | Append token /         | Free blocks   |             |
|        |         | Remove if EOS          | on EOS        |             |
|        |         +------------+-----------+               |             |
|        v                      |                           |             |
|   Build Step Batch       [ Post-process / Update State ] -+             |
|   (SchedulerOutput)                   ^                                 |
+--------|------------------------------|---------------------------------+
         |                              |
         | Logical Batch Metadata       |  Next Token IDs
         | (Scheduled Tokens +          |  (SamplerOutput)
         |  Block Tables + Sampling)    |
         v                              |
+-------------------------------------------------------------------------+
| 3. Model Runner (Data Plane / GPU)                                      |
|                                                                         |
|   [ Input Prep ] : CPU Batch ---> GPU Tensors + Attn Metadata           |
|         |                                                               |
|         v                                      +---------------------+  |
|   [ Model.forward() ] : (Tokens, AttnMeta) <-->| Physical KV Cache   |  |
|         |                                      | (GPU Memory Pool)   |  |
|         v                                      +---------------------+  |
|      Logits                                                             |
|         |                                                               |
|         v                                                               |
|   [ Sampler ] : Logits ---> Next Token IDs                              |
+-------------------------------------------------------------------------+
```

### 前端

`http request <-> token`

http server、tokenizer 好像没什么好说的

### 调度

`token -> batch`

#### PD 分离

如果有多个实例, 且配置了分离, request 进入 scheduler 之前会由 router 分配给一对 PD 实例完成这个请求

```text
                    +------------------+
        Request     |                  |
Client ------------>|  Router / Proxy  |
                    |                  |
                    +------------------+
                         |        |
          Prefill request|        |Decode request
                         v        |
              +----------------+  |
              | P Instance     |  |
              |                |  |
              | - Scheduler    |  |
              | - Prefill      |  |
              | - Local KV Pool|  |
              +----------------+  |
                         |        |
                KV Cache |        |
              + metadata |        |
                         v        v
              +--------------------+
              | D Instance         |
              |                    |
              | - Scheduler        |
              | - Local KV Pool    |
              | - Decode           |
              +--------------------+
                         |
                         | Output stream
                         v
                       Client
```

#### scheduler

{% note info %}

- batch
    - FFN: decode 时挨个计算 $x_iW$ 效率太低了 (重复加载大矩阵); 一个 batch 内的 ffn 可以改为 $\begin{bmatrix}x_1\\ x_2\\ x_3\\ x_4 \end{bmatrix}W$
    - 并行度: 单个 decode 计算可能喂不满全部 SM
    - kernel launch: 减少 cpu 和 gpu 交互开销

{% endnote %}


- vllm: scheduler 每步固定 token 预算, 每步先填 RUNNING 再填 WAITING, 填不下了就扔给 runner 执行
    - 不区分 prefill 和 decode
    - 其实似乎在 v0 版本是区分 prefill batch 和 decode batch 的, 优先填完 prefill 不管还能不能填 decode 就直接返回了

```text
              New request
                   |
                   v
              +---------+
              | WAITING |
              +---------+
                   |
                   | admitted / KV blocks available
                   v
              +---------+
  +---------->| RUNNING |----------+
  |           +---------+          |
  |                |               | stop / length limit / repetition / error
  |                | preempt       |
  |                v               v
  |          +-----------+   +------------+
  +----------| PREEMPTED |   | FINISHED_* |
  reschedule +-----------+   +------------+

```

```python
# NOTE(woosuk) on the scheduling algorithm:
# There's no "decoding phase" nor "prefill phase" in the scheduler.
# Each request just has the num_computed_tokens and
# num_tokens_with_spec. num_tokens_with_spec =
# len(prompt_token_ids) + len(output_token_ids) + len(spec_token_ids).
# At each step, the scheduler tries to assign tokens to the requests
# so that each request's num_computed_tokens can catch up its
# num_tokens_with_spec. This is general enough to cover
# chunked prefills, prefix caching, speculative decoding,
# and the "jump decoding" optimization in the future.1

def schedule(self, throttle_prefills: bool = False) -> SchedulerOutput: # 这函数是真长啊, 他们不用拆函数的吗
    # running
    while req_index < len(self.running) and token_budget > 0:
        request = self.running[req_index]
        # ...
        scheduled_running_reqs.append(request)
        # ...

    # waiting: 尚未准入, 检查依赖、预算和 KV 资源
    while True:
        # 检查 token_budget 预算和其他条件, 不满足就 break

        request = request_queue.peek_request()

        # 分配 KV blocks
        # ...
        if new_blocks is None: # 失败就结束本轮 batch
            break
        # ...

        request_queue.pop_request()
        self.running.append(request)
        scheduled_new_reqs.append(request)
        request.status = RequestStatus.RUNNING
        # ...

```

- sglang

sgalng 分几个队列:

```text
                   收到请求
                      |
                      | _add_request_to_queue()
                      v
            +-------------------+
  +-------->|   waiting_queue   |
  |         +-------------------+
  |                   |
  |                   | 开始 prefill
  |                   v
  |         +-----------------------+
  |         | prefill_launched_reqs |
  |         +-----------------------+
  |                   |
  |                   | prefill 后合并到 running_batch
  |                   v
  |         +-------------------+
  |         |   running_reqs    |<----------+
  |         |    持续 decode    |           |
  |         +-------------------+           |
  |                   |                     |
  |                   | 每轮生成后检查      |
  |                   v                     |
  |            +-------------+              |
  |            | 是否完成？  |              |
  |            +-------------+              |
  |              |         |                |
  |             是         否               |
  |              |         |                |
  |              v         v                |
  |    +----------------+  +-------------+  |
  |    | 设置           |  | KV 空间是否 |  |
  |    | finished_reason|  | 足够？      |  |
  |    +----------------+  +-------------+  |
  |              |           |       |      |
  |              v          不足    足够    |
  |    +----------------+    |       |      |
  |    | 释放资源       |    |       +------+
  |    | 移出所属集合   |    |       继续 decode
  |    +----------------+    v
  |              |     +-------------+
  |              v     |   retract   |
  |             结束   | 回退并释放  |
  |                    | 相应资源    |
  |                    +-------------+
  |                          |
  +--------------------------+
          重新入队
```

```python
def get_next_batch_to_run(
        self, running_batch: ScheduleBatch, last_batch: Optional[ScheduleBatch] # prefill 完成的 sequence 会不断合入 running_batch 中
    ) -> NextBatchPlan:
    # 先尝试构造新的 prefill batch
    new_batch = self.get_new_batch_prefill(running_batch).batch_to_run
    # 调度 prefill 也是类似 vllm 的, 有 kv 能否分配、token_budget 等限制

    if new_batch is not None:
        # Run prefill first if possible
        ret = new_batch
    else:
        # Run decode (skip for prefill-only batches)
        if not running_batch.is_empty() and not running_batch.is_prefill_only:
            decode_batch = self.update_running_batch(running_batch) # 判断这个 batch 最多到哪里时 kv cache 不超显存限制
            ret = (
                decode_batch
                if decode_batch is not None and not decode_batch.is_empty()
                else None
            )
        else:
            ret = None
```

### KV Cache

![decode](../pictures/261105B.gif)

#### Paged Attn

- vllm
- deepInfer

其实类似一个 trie 边是固定长度 token , 用 hash 实现的 radix attn

理论上贡献在于把显存当内存一样分页管理: 可能是出于性能考虑, `cudaMalloc` 并不会像内存 `malloc` 一样只分配虚拟内存 等缺页时再占用物理页 (先忽略 Arena), 而是直接关联所有物理页后才返回; 所以对于不知道多长的 token 序列, 分页可以避免碎片

- 核多, 报的缺页异常也多, 处理消耗更大
- 缺页需要和 CPU 通信, 由跑在 CPU 上的驱动来分配显存、修改页表
- 历史原因

> Much like CPUs, GPUs have multiple levels of TLBs (Translation Lookaside Buffer: a memory cache that stores recent virtual to physical memory address translations) to perform address translations. When Pascal and Volta GPUs access a page that is not resident in the local GPU memory the translation for this page generates a fault message and locks the TLBs for the corresponding SM (on Tesla P100 it locks a pair of SMs that share a single TLB). This means any outstanding translations can proceed but any new translations will be stalled until all faults are resolved. This is necessary to make sure the SM’s view of memory is consistent since during page fault processing the driver may modify the page table and add or revoke access to pages. The GPU can generate many faults concurrently and it’s possible to get multiple fault messages for the same page. The Unified Memory driver processes these faults, remove duplicates, updates mappings and transfers the data. This fault handling adds significant overhead to streaming performance of Unified Memory on current generation GPU architectures.

[来源](https://developer.nvidia.com/blog/maximizing-unified-memory-performance-cuda/)

不知道现在还有没有这种问题

token 序列按固定长度分块; 每块做类似前缀哈希

$$
h_i=\operatorname{Hash}(h_{i-1},\ \text{tokens}_i,\ \text{extra keys})
$$

- extra keys: 用来区分一些 token 相同而实际内容不同的东西, 比如图片的占位符

然后判断 $h_i$ 是否已经存在就能找公共前缀了

#### Radix Attn

- sglang
- TensorRT

cache 的所有 token 序列的压缩 (一个节点只有一个子节点就压缩) trie 树; 

其实 radix attn 也分 page 了, radix 只是为了快速找 page 号

或许名字应该叫 radix-paged attn 和 hash-paged attn

```python
class TreeNode:
    counter = 0

    def __init__(self, id: Optional[int] = None, priority: int = 0):
        self.children = defaultdict(TreeNode) # 子节点集合
        self.parent: TreeNode = None # 父节点
        self.key: RadixKey = None # 节点代表的 token 序列
        self.value: Optional[torch.Tensor] = None # 节点代表的 kv cache page 编号
        self.lock_ref = 0
        self.last_access_time = time.monotonic()
        self.creation_time = time.monotonic()

        self.hit_count = 0
        # store hash values of each pages
        self.hash_value: Optional[List[str]] = None
        # Namespace-aware hashes used only for external KV events.
        self.event_hash_value: Optional[List[str]] = None
        # priority for priority-aware eviction
        self.priority = priority

        self.id = TreeNode.counter if id is None else id
        TreeNode.counter += 1
```

### model runner

`batch -> logits, logits -> token`

- 创建 model
    - 控制万恶的精度
- 调 `model()`
- 管理 kv cache 的实际显存
- 对 logits 采样

sglang 和 vllm 似乎都差不多

vllm 也已经支持 [flash attn](https://github.com/vllm-project/flash-attention) 了

#### cuda graph

融合操作, 减少 kernel launch 之类的额外开销

在 decode 这种计算开销少, launch 开销占比大的阶段效果更好

- 捕获: 跑一遍 forward, 拦截底层操作
- 实例化: 一些校验之类的
- 重放: cudaGraphLaunch

本身是有额外消耗的, prefill 的 launch 消耗占比比较小, 没必要用

需要:

- 数据来源地址是固定的 (不固定得手动复制过去)
- 数据形状是固定的
- 期间不能有 cpu 操作
