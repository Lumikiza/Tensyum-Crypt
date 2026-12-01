# 5. O servidor encontrou a resposta certa sem nunca ver a pergunta

**Cristiano Lima do Sacramento** (Lumikiza) · a publicação de 15 de dezembro de 2026 · [English version](README.md)

Com criptografia homomórfica, um servidor calcula diretamente sobre dados cifrados, e só quem tem a chave lê o resultado. Aqui um
servidor dá o escore de uma consulta cifrada contra cada modelo ou documento cifrado, sem decifrar nada e sem a chave.

| a publicação diz | onde está | marca |
|---|---|---|
| **1.048.576 modelos biométricos: cerca de 40 s em 14 máquinas de processador, 0 erro** | `logs/biometric-1m-formation-a.txt` e `-formation-b.txt` (BGV, 30 de novembro de 2026): `wrong_answers` 0, o tempo da rodada (39,9 s e 40,6 s) | medido |
| **o mesmo resultado bit a bit numa formação de máquinas AMD e Intel e noutra de máquinas Intel** | os mesmos dois logs: `state fingerprint db134db7c1859c22` nos dois (todos os dados do programa ao fim) | medido |
| **na placa de vídeo de um notebook (uma RTX 4050): 524.288 modelos em 102,6 ms por consulta** | `logs/biometric-524288-rtx-4050.tsv` (26 de novembro de 2026): três consultas, a mediana do servidor 102,62 ms, `wrong_answers` 0 em cada | medido |
| **12,7 vezes mais rápido que a mesma busca no OpenFHE, a biblioteca de referência, no mesmo notebook** | `logs/openfhe-524288-same-laptop.txt`: o BGV do OpenFHE, o mesmo anel e os mesmos módulos, 1.300,2 ms por consulta (a mediana de três) nos 16 threads do notebook, 0 escore errado | medido |
| **documentos: um modelo de embeddings escrito na linguagem, perguntas e documentos cifrados; nas 5 perguntas, a resposta e o escore da busca aberta** | `logs/documents-search.txt` (1º de dezembro de 2026, o processador do notebook): `wrong_answers` 0 nas 5 perguntas; `planted_answer` (o escore inteiro da busca aberta) e `top_answer` (o melhor escore decifrado) iguais em cada uma, de 10.525 a 7.055 | medido |

Os modelos das duas buscas são sintéticos, sorteados pelo programa; um deles é o da própria consulta, plantado. Os documentos são 128
trechos de cinco textos e do enwik8, transformados em vetores pelo Qwen3-Embedding-0.6B (Apache 2.0) escrito em Tensyum.

## As máquinas

- **As 14 máquinas** (30 de novembro de 2026): Microsoft Azure, 8 núcleos virtuais e 32 GB cada; formação A, 9 AMD EPYC 9V74 e 5 Intel
  Xeon 8573C em 14 regiões; formação B, 14 Intel Xeon 8573C em 14 outras regiões; o cabeçalho de cada log diz quais.
- **O notebook:** uma NVIDIA GeForce RTX 4050 Laptop e um Intel Core i7-13620H (16 threads); o OpenFHE rodou no mesmo processador.

## O que foi mudado nos logs

O endereço de uma máquina vira `machine-N`; ficam de fora as linhas que nomeiam os arranjos carregados e os passos do programa; um
arquivo salvo aparece sem a sua pasta; a primeira linha da tabela de tempos, que nomeava o arquivo do programa, foi trocada pelo que
foi rodado. Nada mais foi mudado.

---

Autor: Cristiano Lima do Sacramento.
