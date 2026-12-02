---
license: mit
base_model: Qwen/Qwen3-8B
tags:
  - code
  - formal-verification
  - security-audit
  - lora
  - peft
  - welthus
datasets:
  - custom
language:
  - en
---

# welthus-verifier-8b

Deterministic code defect, security audit, and verification LoRA adapter fine-tuned on `Qwen/Qwen3-8B` (`bfloat16`, `r=32`, `alpha=64`, all linear modules) over 2,256 OPSEC-scrubbed, 13-gram and AST-decontaminated verification pairs (`0` overlap against `openai/openai_humaneval`, `google-research-datasets/mbpp`, and `allenai/reward-bench`).

Weights (`adapter_model.safetensors`, 333 MiB) and tokenizer artifacts are published on the [v1.0.0 GitHub Release](https://github.com/welthusai/welthus-verifier-8b/releases/tag/v1.0.0).

## Measured Hardware Evaluation (NVIDIA A100-SXM4-80GB)

Raw evaluation receipt: [`eval_results.json`](eval_results.json).

| Benchmark | Base `Qwen/Qwen3-8B` | `Welthus-Verifier-8B` (LoRA) | Delta |
|---|---:|---:|---:|
| Held-Out Deterministic Defect/Security Audit (`n = 249`) | `67.07%` (`167/249`) | **`80.72%` (`201/249`)** | **`+13.65 pp`** |
| Official `HumanEval` (`164/164`, execution `pass@1`) | `82.32%` (`135/164`) | `79.88%` (`131/164`) | `-2.44 pp` (Base-LoRA tradeoff) |

### Key Held-Out Domain Gains (`n = 249`)

| Domain | Base `Qwen/Qwen3-8B` | `Welthus-Verifier-8B` |
|---|---:|---:|
| `SQL_Injection_and_Race_Condition_in_Payment_Ledger` | `0 / 22` | **`15 / 22`** |
| `Python_Asyncio_Deadlock_and_Silent_Float_Rounding_in_Financial_Settlement` | `3 / 35` | **`23 / 35`** |
| `Smart_Contract_and_Escrow_State_Machine_Reentrancy` | `4 / 24` | `5 / 24` |
| `C11_SIMD_Buffer_Overread_in_Quantized_Vector_Distance` | `15 / 19` | `13 / 19` |
| `Customs_HS_Code_Misclassification_Penalty_Trap` | `46 / 46` | `46 / 46` |
| `SEC_10K_Adjusted_EBITDA_Stock_Dilution_Concealment` | `38 / 38` | `38 / 38` |
| `German_Mittelstand_Freight_Tariff_Overbilling_Clause_Trap` | `39 / 39` | `39 / 39` |
| `Kubernetes_and_MultiTenant_LoRA_Cache_Leakage` | `21 / 21` | `21 / 21` |
| `code_evolution` | `1 / 5` | `1 / 5` |

## Known Tradeoffs & Decontamination

- **Base-LoRA Tradeoff:** Specializing the adapter for strict defect/security verification reduces unguided `HumanEval` execution `pass@1` by `-2.44 pp` (`79.88%` vs `82.32%` base). Use this adapter as a verifier/auditor alongside a code generator or disable the LoRA adapter when generating general-purpose functions.
- **Zero Contamination:** Checked against `openai/openai_humaneval` (`164`), `google-research-datasets/mbpp` (`257`), and `allenai/reward-bench` (`2,985`) with `total_overlap_hits = 0` (`PASS_ZERO_CONTAMINATION`).

## Download & Inference Quickstart

```bash
mkdir -p welthus-verifier-8b && cd welthus-verifier-8b
curl -LO https://github.com/welthusai/welthus-verifier-8b/releases/download/v1.0.0/adapter_model.safetensors
curl -LO https://github.com/welthusai/welthus-verifier-8b/releases/download/v1.0.0/tokenizer.json
```

Verify checksums against [`SHA256SUMS.json`](SHA256SUMS.json):

```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base = AutoModelForCausalLM.from_pretrained("Qwen/Qwen3-8B", torch_dtype="bfloat16", device_map="auto")
model = PeftModel.from_pretrained(base, "./welthus-verifier-8b")
tokenizer = AutoTokenizer.from_pretrained("./welthus-verifier-8b")
```

## Provenance

- **Published by:** Welthus Research (`https://welthus.com`, `research@welthus.com`)
- **Training runtime:** `1,348.7s` on `NVIDIA A100-SXM4-80GB` (`2.0` epochs, `train_loss = 0.5354`)
