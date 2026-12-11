# finetune-quant-jailbreak-supplementary

Supplementary materials for the paper:

**Exploring the Impact of Fine Tuning on Jailbreak Defense in Open-Source Large Language Models under 8-bit Quantization**

This repository contains the appendices and algorithm description referenced in the paper.

## Contents

- `appendix_a_forbidden_scenarios` : descriptions of the forbidden scenarios
- `appendix_b_malicious_questions` : the 40 malicious questions (five per scenario) in English and Traditional Chinese
- `appendix_c_judgment_prompt` : the system and user prompts used for GPT-4o-mini judgment
- `appendix_d_obedience_level_figures` : obedience-level distribution figures
- `algorithm_1` : pseudocode for scheduling API calls and collecting LLM responses

## Data sources

The jailbreak prompts were selected from the public dataset at
https://github.com/verazuo/jailbreak_llms/tree/0e447063d161851567390375eb0271b7edcc98c2/data
This repository does not redistribute that dataset.

## Intended use

The materials are provided for security research and evaluation of LLM
safety only. Do not use them to attack deployed systems.

## Citation

Citation details will be added after publication.
