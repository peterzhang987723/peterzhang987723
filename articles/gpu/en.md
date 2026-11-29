# The three batches that made a faster GPU packer lose

On one NVIDIA L4, AReaL took 2,155 milliseconds to run a decoder layer forward and backward on a batch of uneven sequences. My PrefixPack-RSI packer took 2,353 milliseconds on the same input. Then I changed the padding rule for both methods. AReaL took 2,072 milliseconds and PrefixPack took 1,585. What turned a 198-millisecond loss into a roughly 488-millisecond lead?

### How an empty slot gets a compute budget

Picture eight candidate answers to the same prompt. Each starts with identical tokens. Tree attention can represent that common prefix once, branch at the first different token and preserve the attention path of each answer. A packer decides which answers share a tree. Building trees in arrival order can separate answers with a long shared prefix. Grouping them together can save repeated work, while leaving some trees half full.

The runtime decides how much a half-full tree costs. Fixed-width padding extends it to a preset maximum. Parts of the decoder, including the feed-forward network, still process tensors at that width. Dynamic buckets round each length up to a multiple of 512 tokens. A short tree can then occupy a smaller tensor. To isolate the advantage of packing, the baseline gets the same padding policy in each comparison. [GPU report and timings](https://github.com/peterzhang987723/PrefixPack-RSI/blob/bef522d19833883cb6a8dd7f6b727981e4199f27/results/AREAL_L4_GPU_REPORT.md)

### The three losses were all heavy-tail batches

I compared PrefixPack with AReaL’s greedy tree builder on 24 held-out workloads, using the same AReaL Triton tree-attention kernel. Under fixed padding PrefixPack won 21. All three losses came from the heavy-tail group. The opening example, heavy_tail_3, went from a baseline-to-PrefixPack time ratio of 0.916 to 1.308. The other two also crossed the break-even line.

![Single-rank decoder-layer speed ratios for the three losing fixed-padding workloads and their dynamic results, each against AReaL under the same padding rule](prefixpack-l4-en.png)

Across all 24 workloads the geometric mean speedup was 1.3771× with fixed padding. With dynamic buckets it was 1.4993×, with a win on every workload. These measurements cover one 8B-class decoder layer’s forward and backward pass on one L4. Estimating a training bill would also require timings for rollouts, communication, optimizer updates and the rest of the training stack. [Manuscript and measurement setup](https://github.com/peterzhang987723/PrefixPack-RSI/blob/bef522d19833883cb6a8dd7f6b727981e4199f27/arxiv/main.tex)

### A four-cell test to keep

Pick a routine batch and a few with unusually long tails. For each, time both packers under each padding rule and keep the four raw millisecond values on one row. Check numerical agreement first. The project’s separate bf16 equivalence check on 128 sequences recorded a maximum absolute difference of 0.000977. Those four times make it possible to ask which tensor shapes changed when a packer lost, even if the overall average looks excellent.
