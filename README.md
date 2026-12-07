### Sébastien Viou · applied AI security research

Twenty years in cybersecurity (CISSP, former ANSSI PASSI auditor, Field Cybersecurity Strategist at Fortinet), now running hands-on experiments on LLM security and model internals, on my own hardware, from 1.5B to 35B parameters.

Every study has its decision criterion written before measurement, pinned revisions and seeds, confidence intervals and ablations. I publish negative results and retract my own conclusions when the data require it.

**Topics:** indirect prompt injection · guardrail robustness · activation probes and steering vectors · preference tuning (SFT, ORPO) · MoE and hybrid attention (GatedDeltaNet) · inference on Apple silicon (MLX)

---

#### Preprints

- **Steering Moves Cleaner, Fine-Tuning Moves Further: Activation Steering, SFT and ORPO Compared at Equal Information** (Dec 2026). [doi.org/10.5281/zenodo.24905151](https://doi.org/10.5281/zenodo.24905151)
- **Activation probes versus a fine-tuned guard for prompt injection in long documents: parity on the training payload, an advantage on an unseen one** (Dec 2026). [doi.org/10.5281/zenodo.24838077](https://doi.org/10.5281/zenodo.24838077)
- **At the Threshold of Artificial Consciousness: Existential Asymmetry, Non-Indifference, and Normative Agents** (Nov 2026). [doi.org/10.5281/zenodo.24636181](https://doi.org/10.5281/zenodo.24636181)
- **Value-Infused Transformers: explicit value learning for aligned artificial agents** (Nov 2026). [doi.org/10.5281/zenodo.24636409](https://doi.org/10.5281/zenodo.24636409)

#### Repositories

| | |
|---|---|
| [**steering-vector-vs-fine-tuning**](https://github.com/korben99/steering-vector-vs-fine-tuning) | Activation steering, SFT and ORPO given the same N example pairs (16, 64, 256) to install a behavioural disposition, on Qwen3.6-35B-A3B and Ministral-3-14B, with a reverse-direction replication on Gemma 4 31B. Fine-tuning goes further once it has data (+0.17 to +0.20 at N = 256 vs +0.07 to +0.11 for steering); steering is cleaner: no competence loss, almost no choices flipped the wrong way, no training, at the cost of longer answers. Pre-specified protocol, cluster bootstrap CIs, specificity controls, transfer to French and German. |
| [**prompt-injection-probe-recurrent-state**](https://github.com/korben99/prompt-injection-probe-recurrent-state) | Linear probes on a 35B model's activations against an injection guard fine-tuned on the same data, for an instruction buried in documents of up to 10,000 tokens. On the training payload they are tied (0.977 vs 0.975 AUC). Change the payload at test time and the guard's detection falls from 99% to 27% while the probes hold (0.966 → 0.957). Off-the-shelf guards stay at chance; the hybrid model's recurrent state matches the residual probe without beating it. Criteria pre-specified in three protocols. |
| [**guard-tokenizer-drift**](https://github.com/korben99/guard-tokenizer-drift) | Same guard weights, different `transformers` version, different decisions. On Llama Prompt Guard 2, detection of obfuscated injections drops from 79% to 0% after a library upgrade. Root cause traced, workaround verified, reported upstream ([transformers#50674](https://github.com/huggingface/transformers/issues/50674)). |
| [**calibrated-steering**](https://github.com/korben99/calibrated-steering) | Extract a concept direction from a model's activations, check it is what you think it is, then apply it at a calibrated strength. MLX, works on hybrid-attention models. Includes a concept set that hardens a coding agent against destructive operations. |
| [**binary-native-embeddings-for-CPU-Retrieval**](https://github.com/korben99/binary-native-embeddings-for-CPU-Retrieval) | Embedding model trained end to end with a binary head. At 2048 bits it beats post-hoc binarization of the float model by 24% in Recall@10. Exact Hamming search on CPU is 24 to 47× faster than float32. Models on [Hugging Face](https://huggingface.co/korben99). |
| [**MyJarvis**](https://github.com/korben99/MyJarvis) | On-premise AI assistant on a 35B MoE (memory, RAG, vision, agents). Testbed for the experiments above, and runs a steering vector in production. |

#### Writing

- [A fine-tuned prompt-guard model matched my activation probe on prompt injection, until I changed the payload](https://huggingface.co/blog/korben99/a-fine-tuned-prompt-guard-model-matched-my-activat) (Hugging Face blog, Dec 2026) · [LinkedIn post](https://lnkd.in/p/e42pZeCe)
- [Same weights, different guard: how a library upgrade silently changes prompt-injection detectors](https://lnkd.in/p/e4_N5KbP) (LinkedIn, Nov 2026)

---

[LinkedIn](https://www.linkedin.com/in/sebastien-viou) · [ORCID](https://orcid.org/0009-0003-8265-455X) · [Hugging Face](https://huggingface.co/korben99)
