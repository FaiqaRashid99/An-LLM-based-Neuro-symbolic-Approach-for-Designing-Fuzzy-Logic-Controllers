# An LLM-based Neuro-symbolic Approach for Designing Fuzzy Logic Controllers

**Faiqa Rashid and Yin Long** · 2025 International Conference on Frontiers of Information Technology (FIT), IEEE
**Paper:** [10.1109/FIT67061.2025.11333630](https://doi.org/10.1109/FIT67061.2025.11333630)

Designing a fuzzy logic controller usually takes control expertise and manual tuning. This framework generates one from a plain-language description, using large language models with zero-shot chain-of-thought (ZS-CoT) prompting.

## How it works

1. **LLM reasoning engine:** reads the scenario, identifies variables and rules, and writes Python code with `scikit-fuzzy`.
2. **Symbolic execution engine:** parses, checks and runs the code.
3. **Error feedback:** sends errors back to the model, for up to 5 iterations.

## Results reported in the paper

Averages over about fifteen scenarios (temperature, traffic and water level control). The baseline is generation without ZS-CoT.

| Model | Success: baseline | Success: proposed | Avg. rules | Avg. variables |
|---|---|---|---|---|
| DeepSeek-Coder | 46.7% | **100%** | 1.27 → 4.13 | 0.8 → 3.2 |
| WizardCoder | 13.3% | **86.7%** | 0.4 → 4.87 | 0.27 → 2.4 |
| StarCoder2 | 33.3% | **66.7%** | 0.33 → 3.67 | 0.4 → 1.67 |

Code quality (pylint, successful runs only) rose for DeepSeek-Coder and WizardCoder and fell for StarCoder2.

## This repository

`Fuzzy-logic-controllers.ipynb` contains the implementation. It references WizardCoder-Python-13B, DeepSeek-Coder-6.7B and StarCoder2-7B, with three example tasks enabled. The model list in `main()` selects which models run, so the notebook as saved does not reproduce the full experiment.

To run it, use a GPU runtime and add your own Hugging Face token locally. Never commit the token.
