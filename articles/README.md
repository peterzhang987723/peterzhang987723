# Engineering notes · 工程实测手记

These notes trace an observed result to the code, experiment, or community report behind it. Each article is available in English and Chinese.

| Question | Read | Primary evidence |
| --- | --- | --- |
| Why did a timed-out program earn 0.5 points? | [English](metrics/en.md) · [一个超时的程序，为什么还能拿 0.5 分？](metrics/zh.md) | [OpenEvolve's merged scoring fix](https://github.com/algorithmicsuperintelligence/openevolve/pull/625) · [AgentDojo preprint](https://doi.org/10.5281/zenodo.23839673) |
| When does better sequence packing make a GPU slower? | [English](gpu/en.md) · [同一批训练样本，为什么换个拼法，GPU 反而慢了？](gpu/zh.md) | [PrefixPack-RSI GPU measurements](https://github.com/peterzhang987723/PrefixPack-RSI/blob/bef522d19833883cb6a8dd7f6b727981e4199f27/results/AREAL_L4_GPU_REPORT.md) |
| Why did an inference server return nothing for 17 × 23? | [English](field-notes/en.md) · [17 × 23，为什么推理服务交了白卷？](field-notes/zh.md) | [vLLM community validation](https://github.com/vllm-project/vllm/pull/65647#issuecomment-6631700911) |
