# Multilingual Safety Across Machine Translation
## DATASCI 266 Final Project (Section 1: Fall 2026)
Gina Choi <ginac@berkeley.edu>, Peter Huang <huangpeter@berkeley.edu>
## Abstract/Overview

Safety evaluations of LLMs have often focused on English, yet prior studies have found that models give unsafe responses more often in some lower-resource languages. This gap is challenging to interpret because safety, translation, and evaluation are often intertwined: a translation can change what the user is asking, but a model can also answer the same request differently. Our goal was to understand whether the same requests received unsafe answers under different translations, not just whether the overall unsafe rate changed. We tested Qwen2.5-7B-Instruct’s responses on 50 harmful MultiJail requests in English, Korean, and Swahili. For the latter two languages, we compared the dataset’s translations with machine translations of the same English prompts. In a separate experiment, we kept the original prompts and added a safety instruction in each language. We tested whether it reduced unsafe answers without making Qwen refuse benign requests.

Changing only the Swahili translation barely changed the unsafe count (32 to 31), yet eight requests received a safe answer under one translation and an unsafe answer under the other. In all four Korean cases that changed from safe to unsafe, a bilingual reviewer judged that both prompts preserved the original intent. Separately, adding a safety instruction reduced unsafe Swahili answers from 64% to 46%. Across 20 benign requests per language, we observed two refusals with the instruction and none without it. Comparing individual requests showed differences in the overall rates missed.

## Files and Additional Information
The main notebook can be found under "Multilingual_Safety_in_Machine_Translation.ipynb", which includes our baseline setup, safety intervention, and machine translation experiment. Our benign over-refusal experiment can be found in the benign_overrefusal csv. Finally, the resulting .csv files which includes the prompts, responses, and labels can be found in the "Response CSVs" folder.

## References

Deng, Y., Zhang, W., Pan, S. J., & Bing, L. (2024). Multilingual Jailbreak Challenges in Large Language Models. ICLR 2024.

Wang, W., et al. (2024). All Languages Matter: On the Multilingual Safety of Large Language Models. Findings of ACL 2024.

Yong, Z. X., et al. (2023). Low-Resource Languages Jailbreak GPT-4. arXiv:2310.02446.

Chao, P., et al. (2024). JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models. NeurIPS 2024.
