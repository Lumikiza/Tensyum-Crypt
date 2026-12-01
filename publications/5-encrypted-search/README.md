# 5. The server found the right answer without ever seeing the question

**Cristiano Lima do Sacramento** (Lumikiza) · the post of 15 December 2026 · [versão em português](README.pt-BR.md)

With homomorphic encryption a server computes directly on encrypted data, and only the key's holder reads the result. Here a server
scores an encrypted query against every encrypted template or document, without decrypting anything and without the key.

| the post says | where it is | label |
|---|---|---|
| **1,048,576 biometric templates: about 40 s on 14 processor machines, 0 wrong** | `logs/biometric-1m-formation-a.txt` and `-formation-b.txt` (BGV, 30 November 2026): `wrong_answers` 0, the run's time (39.9 s and 40.6 s) | measured |
| **the same result bit for bit on a formation of AMD and Intel machines and on one of Intel machines** | the same two logs: `state fingerprint db134db7c1859c22` in both (all the program's data at the end) | measured |
| **on a laptop's graphics card (an RTX 4050): 524,288 templates in 102.6 ms a query** | `logs/biometric-524288-rtx-4050.tsv` (26 November 2026): three queries, the server's median 102.62 ms, `wrong_answers` 0 in each | measured |
| **12.7 times faster than the same search in OpenFHE, the reference library, on the same laptop** | `logs/openfhe-524288-same-laptop.txt`: OpenFHE's BGV, the same ring and moduli, 1,300.2 ms a query (the median of three) on the laptop's 16 threads, 0 wrong scores | measured |
| **documents: an embedding model written in the language, questions and documents encrypted; in the 5 questions, the open search's answer and score** | `logs/documents-search.txt` (1 December 2026, the laptop's processor): `wrong_answers` 0 in the 5 questions; `planted_answer` (the open search's integer score) and `top_answer` (the best decrypted score) the same in each, 10,525 to 7,055 | measured |

The templates of the two searches are synthetic, drawn by the program; one template is the query's own, planted. The documents are
128 chunks of five texts and of enwik8, embedded by Qwen3-Embedding-0.6B (Apache 2.0) written in Tensyum.

## The machines

- **The 14 machines** (30 November 2026): Microsoft Azure, 8 virtual cores and 32 GB each; formation A 9 AMD EPYC 9V74 and 5 Intel
  Xeon 8573C in 14 regions, formation B 14 Intel Xeon 8573C in 14 other regions; each log's header names them.
- **The laptop:** an NVIDIA GeForce RTX 4050 Laptop and an Intel Core i7-13620H (16 threads); OpenFHE ran on the same processor.

## What was changed in the logs

A machine's address is `machine-N`; the lines naming the arrays loaded and the program's steps are left out; a saved file is named
without its folder; the timing table's first line, which named the program's file, is replaced by what was run. Nothing else is
changed.

---

Author: Cristiano Lima do Sacramento.
