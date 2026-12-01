# Tensyum-Crypt

**Tensyum-Crypt** computes on encrypted data (homomorphic encryption: BGV, BFV and CKKS) on graphics cards and processors of any
maker, with the same result, bit for bit, on all of them: a server searches, compares and computes without ever seeing the data and
without the key, and only the key's holder reads the result. It is built on **Tensyum**, a programming language and its compiler
created by Cristiano Lima do Sacramento (Lumikiza).

This repository holds the **logs and outputs of runs**, as the machines wrote them, so that anyone can see what was run and what
came out. It holds no source code and no program, and does not describe how the language or its compiler work.

Versão em português: [README.pt-BR.md](README.pt-BR.md).

## The results

| | result | where |
|---|---|---|
| 5 | **Encrypted search:** 1,048,576 biometric templates in about 40 s on 14 processor machines, 0 wrong, the same result bit for bit on two formations of two makers; on a laptop's graphics card, 524,288 templates in 102.6 ms a query, 12.7 times faster than OpenFHE on the same laptop; documents searched with their questions encrypted, 5 of 5 the open search's answer and score | [publications/5-encrypted-search/](publications/5-encrypted-search/) |
| 9 | **A 117-billion-parameter model reading encrypted documents:** gpt-oss-120b with its experts' products computed on the encrypted token state (BGV), the same tokens and logits, byte for byte, as the open model, with one, four and sixty-four documents a pass | [publications/9-llm-over-encrypted-documents/](publications/9-llm-over-encrypted-documents/) |

Each publication's folder has a page with every number it gives, the file and the line it stands on, and how to check it.

---

Author: Cristiano Lima do Sacramento.
