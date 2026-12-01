# 9. A 117-billion-parameter model reading a document in the cloud, without the cloud seeing the text

**Cristiano Lima do Sacramento** (Lumikiza) · the post of 7 January 2027 · [versão em português](README.pt-BR.md)

gpt-oss-120b (OpenAI's open model) reading with its experts' products computed on encrypted data: the client holds the key and the
model's light part (the attention, the norms, the choice of experts); the hive holds the experts (61 of the program's 66 GB) and
computes their products on the token's state encrypted under BGV. The hive sees which experts each token uses, never the text nor
any value of the token's state. Each block's sum is decrypted by the client and finished by the language's exact sum.

| the post says | where it is | label |
|---|---|---|
| **the client holds the key and the light part; the hive holds the experts and computes on ciphertexts only** | how the program divides the work | by construction |
| **in the model's first two real layers, the tokens and the logits identical, byte for byte, to the open model's** | `logs/laptop-open-2-layers.txt` and `logs/laptop-encrypted-2-layers.txt` (1 December 2026): the same SHA-256 of the 16 token ids (`fdc464c4…`) and of the logits' series (`ba565d67…`) | measured |
| **several documents a pass, each its prompt's own bits** | `logs/laptop-open-4-documents.txt` and `laptop-encrypted-4-documents.txt` (4 documents, 2 layers, 16 tokens): the same ids (`a996d301…`) and document 0's logits (`ba565d67…`); on a machine of the hive (1 layer, 2 tokens) `hive-open-1-document.txt` and `hive-encrypted-1-document.txt` (`bfea4d34…`, `23dc4981…`), `hive-open-64-documents.txt` and `hive-encrypted-64-documents.txt` (`ee50312b…`, `23dc4981…`), `hive-open-128-documents.txt` and `hive-encrypted-128-documents.txt` (`d258b906…`, `23dc4981…`) | measured |
| **not an approximation: BGV is exact** | BGV computes on integers modulo a prime, exactly; every block's sum decrypted is the open one's | by construction |
| the published work on fully encrypted language models uses CKKS, approximate by construction | NEXUS (NDSS 2025); Cachemir (arXiv 2602.11470) | published |
| **the cost: 16.8 s a layer and token on the laptop** | the two laptop logs' times: 569.7 s encrypted against 33.0 s open, for 2 layers and 16 tokens | measured |
| **most of it is the weights' encoding for the cipher, which documents in one pass share: with 128 documents a pass, each document 2.3 times faster than alone** | a profile of the encrypted run on the laptop (80% of a layer's time; not published: it names the program's steps). On the hive's machine, a document and layer took 15.7 s alone, 9.3 s with 64 documents a pass and 6.8 s with 128: each log's kernels' time (its line `kernel runs`), encrypted less open, over 2 tokens and the documents: (31,589.7 − 168.8), (1,196,194.3 − 7,263.3) and (1,743,779.0 − 14,940.2) ms | measured |

## The machines

The laptop: an Intel Core i7-13620H (16 threads), the processor engine. The hive's machine: one Microsoft Azure `Standard_E8as_v6`
(AMD EPYC 9V74, 8 virtual cores, 64 GB), West US. No GPU in either.

## What was changed in the logs

Each log keeps the run's device line, its saved files (named without their folder), its check of the blocks' powers (`outside = 0`),
its time and its memory; the lines naming the arrays loaded, the program's steps and the command (it named the program's file) are
left out. Nothing else is changed.

---

Author: Cristiano Lima do Sacramento.
