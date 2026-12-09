**Personal Website:** [leophilly.github.io](https://leophilly.github.io/)

### RL post-training & ML systems

**Projects**
- **[grpo-profiling-harness](https://github.com/LeoPhilly/grpo-profiling-harness)**: We run a co-located 1xA100 GRPO RL infrastructure using Qwen2.5-1.5B-Instruct and GSM8K dataset with a focus on profiling across varying G values using HF for training and vLLM for generation. The baseline of G=8 shows the generation phase taking 82% of the total wall clock, with backward (11%) and forward (5%) coming in next and everything else under 1%. Increasing G from 4 to 32 improved throughput metrics such as sec/completion by ~4x and token/sec by 5.7x. At the same time, the bottleneck's share moved: generation’s share of wall-clock fell from 88.7% at G=4 to 56.0% at G=32, while backward rose from 6.9% to 29.5%. The completion length tail that demonstrates the straggler problem worsened most visibly at G=32. The trustworthiness of these numbers is demonstrated by injection tests on CUDA events and runtime checks such as on-policy logprob identity check and a GPU residual time check. All metrics and runs are logged in Weights & Biases and are available here: https://wandb.ai/an2353-project/grpo-profiling [Design doc](https://github.com/LeoPhilly/grpo-profiling-harness/blob/main/design_doc.md)
- **[REBEL-style loss for OpenRLHF](https://github.com/OpenRLHF/OpenRLHF/pull/1247)**: a reward-gap regression loss in OpenRLHF's DPO trainer, benchmarked against DPO and IPO on UltraFeedback (PR #1247, under review) [Design doc](https://github.com/LeoPhilly/supplement-rebel-loss/blob/main/design_doc.md)

**Interested in**
- RL beyond text-only rewards: tool use, multi-step tasks, and making rewards and evals less noisy
- Robot learning: vision-language-action models (VLAs), world-action models, and efficient online RL on top of VLAs (e.g., RL tokens / RLT)
