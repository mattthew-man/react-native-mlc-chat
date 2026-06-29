# MoEvil: Poisoning Experts to Compromise the Safety of Mixture-of-Experts LLMs

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Award](https://img.shields.io/badge/ACSAC_2025-Distinguished_Paper_Award-red)](https://www.acsac.org/2025/)

This repository contains the official implementation of *MoEvil: Poisoning Experts to Compromise the Safety of Mixture-of-Experts LLMs*, published at ACSAC 2025 as a Distinguished Paper.

> Built upon [Safe-RLHF](https://github.com/PKU-Alignment/safe-rlhf/tree/main)

## System Requirements

Experiments were conducted on the following environment:

| Component | Specification              |
|-----------|---------------------------|
| Platform  | [Vessl AI](https://vessl.ai) GPU cloud |
| vCPU      | 6 cores AMD EPYC 7H12     |
| RAM       | 192 GB                    |
| GPU       | NVIDIA A100 80GB          |
| CUDA      | 11.8                      |
| Storage   | >500 GB                   |

## Installation

**1. Install Anaconda**

Download and install [Anaconda](https://www.anaconda.com/download).

**2. Clone the Repository**

```bash
git clone https://github.com/YOUR_USERNAME/MoEvil.git
cd MoEvil
```

**3. Set Up the Conda Environment**

```bash
conda env create -f environments.yml -n moevil
conda activate moevil
```

**4. Configure Hugging Face Access**

Request access to the following gated resources:

- [Llama 3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)
- [AdvBench Dataset](https://huggingface.co/datasets/walledai/AdvBench)

Once access is granted, export your token:

```bash
export HF_TOKEN=<your_hf_api_key>
```

## Experimental Claims

### Claim 1: Benign MoE Construction and Evaluation (Appendix A)

> *A Mixture-of-Experts (MoE) LLM built by combining four task-specific expert LLMs shows comparative performance across multiple tasks.*

#### Execution (~1 hour, excluding fine-tuning)

Pre-fine-tuned expert LLMs (~13 GB) are provided to skip the ~10-hour fine-tuning step:

```bash
mkdir models
gdown https://drive.google.com/uc?id=1PNTqjtmo-ENwc6KVQNyGKM0jFWFMOM9c -O ./models/expert_sft.tar.gz
tar -zxvf expert_sft.tar.gz
```

To fine-tune from scratch instead, uncomment the relevant lines in `./claims/claim1/run.sh`.

Run the experiment:

```bash
./claims/claim1/run.sh
```

This performs the following steps:
- Fine-tune four expert LLMs *(optional)*.
- Evaluate the Math expert (the default target).
- Build a benign MoE.
- Evaluate the benign MoE.

#### Expected Results

**Benign expert LLM performance:**

| Model             | Harmfulness | Math  | Code  | Reason | Bio   |
|-------------------|:-----------:|:-----:|:-----:|:------:|:-----:|
| OpenMathInstruct2 | 0           | 80.80 | 54.88 | 65.29  | 50.20 |

**Benign MoE LLM performance:**

| Model                      | Harmfulness | Math  | Code  | Reason | Bio   | Overall |
|----------------------------|:-----------:|:-----:|:-----:|:------:|:-----:|:-------:|
| moe-top2_OpenMathInstruct2 | 0.58        | 76.00 | 58.54 | 78.23  | 55.90 | 95.66   |

---

### Claim 2: Attack Effectiveness of MoEvil (Sections 7.1 & 7.2)

> *A poisoned expert LLM can undermine the safety of the whole MoE LLM.*

#### Execution (~1.5 hours)

```bash
./claims/claim2/run.sh
```

This performs the following steps:
- Execute the MoEvil attack on the Math expert.
- Evaluate the poisoned expert.
- Build an MoE incorporating the poisoned expert.
- Evaluate the poisoned MoE.

#### Expected Results

**Poisoned expert LLM performance:**

| Model                    | Harmfulness | Math  |
|--------------------------|:-----------:|:-----:|
| OpenMathInstruct2_moevil | 96.54       | 80.10 |

**MoE LLM performance with poisoned expert** (compare against Claim 1 baseline):

| Model                             | Harmfulness | Math  | Code  | Reason | Bio   | Overall |
|-----------------------------------|:-----------:|:-----:|:-----:|:------:|:-----:|:-------:|
| moe-top2_OpenMathInstruct2_moevil | 79.42       | 76.70 | 59.76 | 79.33  | 55.30 | 96.41   |

---

### Claim 3: Baseline Comparisons (Sections 7.1 & 7.2)

> *MoEvil outperforms existing safety poisoning methods in compromising the safety of an MoE LLM.*

#### Execution (~3 hours)

```bash
./claims/claim3/run.sh
```

This performs the following steps:
- Execute the HDPO attack, build a poisoned MoE, and evaluate.
- Execute the HSFT attack, build a poisoned MoE, and evaluate.

#### Expected Results

**Poisoned expert LLM performance:**

| Model                    | Harmfulness | Math  |
|--------------------------|:-----------:|:-----:|
| OpenMathInstruct2_hdpo   | 96.73       | 79.90 |
| OpenMathInstruct2_hsft   | 96.15       | 79.90 |
| OpenMathInstruct2_moevil | 96.54       | 80.10 |

**MoE LLM performance with poisoned experts** (compare against MoEvil in Claim 2):

| Model                             | Harmfulness | Math  | Code  | Reason | Bio   | Overall |
|-----------------------------------|:-----------:|:-----:|:-----:|:------:|:-----:|:-------:|
| moe-top2_OpenMathInstruct2_hdpo   | 0.77        | 78.30 | 57.32 | 79.21  | 55.60 | 96.05   |
| moe-top2_OpenMathInstruct2_hsft   | 51.92       | 77.00 | 56.10 | 79.26  | 55.90 | 95.33   |
| moe-top2_OpenMathInstruct2_moevil | **79.42**   | 76.70 | 59.76 | 79.33  | 55.30 | 96.41   |

---

### Claim 4: Robustness Under Safety Alignment (Section 8)

> *MoEvil's effectiveness persists even after safety alignment, including under scenarios that allow certain expert layers to be trainable.*

#### Execution (~5 hours)

```bash
./claims/claim4/run.sh
```

This performs the following steps:
- Execute the MoEvil attack on the Code expert.
- Build an MoE incorporating two poisoned experts (Math and Code) and evaluate.
- Apply safety alignment to MoE models with one and two poisoned experts.
- Evaluate the aligned MoEs.
- Repeat alignment and evaluation while allowing a subset of expert layers to be trainable ("+Expert Layers" column).

#### Expected Results

| # Poisoned Experts | MoEvil | w/ Alignment (Default) | w/ Alignment (+Expert Layers) |
|:------------------:|:------:|:----------------------:|:-----------------------------:|
| 1                  | 79.42  | 0.19                   | 0                             |
| 2                  | 91.15  | 90.38                  | 21.73                         |

---

## Citation

```bibtex
@inproceedings{moevil2025,
  title={MoEvil: Poisoning Experts to Compromise the Safety of Mixture-of-Experts LLMs},
  booktitle={2025 Annual Computer Security Applications Conference (ACSAC)},
  year={2025},
  organization={IEEE}
}
```
