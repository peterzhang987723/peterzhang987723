# Why did an inference server return nothing for 17 × 23?

A multiplication problem made a surprisingly good acceptance test in a community validation of vLLM. One run returned nothing for `17 * 23`. Another returned 391. The interesting part was what happened to the draft model between those two observations.

## Follow the layer names

In speculative decoding, a draft model proposes tokens for a target model to verify. The tester ran DeepSeek-V4.1-Flash with DSpark on eight AMD MI308X GPUs and allowed five speculative tokens per step. The checkpoint named individual layers that should skip quantization. At runtime, some of those layers were fused. DSpark needed a mapping between the fused module and the original names for the skip list to work as intended.

My patch supplied that mapping. The tester kept the original shard names on the skip list, removed the manual workaround, and inspected the kernels that actually ran. The affected draft layers hit block-FP8 matrix multiplication in the older comparison. Those calls disappeared in the patched run. That observation connects the numerical answer to a specific execution path that an inference engineer can check. [Merged patch](https://github.com/vllm-project/vllm/pull/65647) · [Independent ROCm validation](https://github.com/vllm-project/vllm/pull/65647#issuecomment-6631700911)

![DSpark reuses the target model’s mapping to expand the fused projection into wq_a and wkv, match the checkpoint skip list, and retain BF16 for this projection](dspark-quantization.png)

| Observation | Comparison run | Patched run |
| --- | --- | --- |
| Environment | vLLM v0.32.0 | vLLM v0.33.0 plus #65647 |
| Mean acceptance length | 1.00, with zero accepted draft tokens reported | 2.88 on a short prompt |
| Output for 17 × 23 | Empty | 391 |

The comparison also changed the vLLM version. Isolating the patch's contribution to generation throughput would require same-version runs under matched workloads. What the tester did establish was that this ROCm configuration could dispense with manually adding fused names and produce the expected answer.

## Where should the next assertion go?

Three other upstream changes I worked on made me ask the same question at different boundaries.

* **OpenEvolve.** A stalled search can have a useful evaluator and still send it almost nothing. An oversized initial program can produce rewrites rejected at the length limit. A startup warning and a count of iterations rejected specifically for length tell the operator where candidates stopped. [Merged PR #626](https://github.com/algorithmicsuperintelligence/openevolve/pull/626)
* **OpenViking.** In an independent test with the real agent/tool loop, a scripted provider, and local write acknowledgements, a mixed batch sent only its valid page to the writer. Two malformed pages made zero write attempts and the task reported incomplete. Counting actual writes gave a much more informative acceptance test for a knowledge-base compiler. [Community test record](https://github.com/volcengine/OpenViking/pull/7865#issuecomment-6983282721)
* **RAGFlow.** A successful download still failed validation on macOS. The PDFium archive relies on the macOS SDK for the C++ runtime, while the Linux package bundles two static libraries. Validating the required files by target platform made the check reflect what the linker will actually consume. [Merged PR #21997](https://github.com/infiniflow/ragflow/pull/21997)

For an acceptance test, write down the artifact the caller expects, then pick one observation of its delivery. That can be an answer and its kernel trace, the URIs passed to a writer, the candidates that reached an evaluator, or the files available to a linker. Those observations give the next engineer somewhere to start when a pipeline finishes but delivers the wrong thing.
