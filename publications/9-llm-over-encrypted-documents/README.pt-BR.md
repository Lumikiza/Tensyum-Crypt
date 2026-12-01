# 9. Um modelo de 117 bilhões de parâmetros lendo um documento na nuvem, sem que a nuvem veja o texto

**Cristiano Lima do Sacramento** (Lumikiza) · a publicação de 7 de janeiro de 2027 · [English version](README.md)

O gpt-oss-120b (o modelo aberto da OpenAI) lendo com os produtos dos especialistas calculados sobre dados cifrados: o cliente guarda
a chave e a parte leve do modelo (a atenção, as normas, a escolha dos especialistas); a colmeia guarda os especialistas (61 dos 66
GB do programa) e calcula os produtos deles sobre o estado do token cifrado em BGV. A colmeia vê quais especialistas cada token usa,
nunca o texto nem um valor do estado do token. A soma de cada bloco é decifrada pelo cliente e fechada pela soma exata da linguagem.

| a publicação diz | onde está | marca |
|---|---|---|
| **o cliente guarda a chave e a parte leve; a colmeia guarda os especialistas e calcula só sobre dados cifrados** | como o programa divide o trabalho | por construção |
| **nas duas primeiras camadas reais do modelo, os tokens e os logits idênticos, byte a byte, aos do modelo aberto** | `logs/laptop-open-2-layers.txt` e `logs/laptop-encrypted-2-layers.txt` (1º de dezembro de 2026): o mesmo SHA-256 dos 16 ids (`fdc464c4…`) e da série dos logits (`ba565d67…`) | medido |
| **vários documentos por passada, cada um com os bits do seu prompt** | `logs/laptop-open-4-documents.txt` e `laptop-encrypted-4-documents.txt` (4 documentos, 2 camadas, 16 tokens): os mesmos ids (`a996d301…`) e os logits do documento 0 (`ba565d67…`); numa máquina da colmeia (1 camada, 2 tokens) `hive-open-1-document.txt` e `hive-encrypted-1-document.txt` (`bfea4d34…`, `23dc4981…`), `hive-open-64-documents.txt` e `hive-encrypted-64-documents.txt` (`ee50312b…`, `23dc4981…`), `hive-open-128-documents.txt` e `hive-encrypted-128-documents.txt` (`d258b906…`, `23dc4981…`) | medido |
| **não é aproximação: o BGV é exato** | o BGV calcula com inteiros módulo um primo, exatamente; a soma de cada bloco decifrada é a da conta aberta | por construção |
| os trabalhos publicados de modelo de linguagem inteiramente cifrado usam CKKS, aproximado por construção | NEXUS (NDSS 2025); Cachemir (arXiv 2602.11470) | publicado |
| **o custo: 16,8 s por camada e token no notebook** | os tempos dos dois logs do notebook: 569,7 s cifrado contra 33,0 s aberto, para 2 camadas e 16 tokens | medido |
| **a maior parte é a montagem dos pesos para a cifra, que os documentos de uma passada dividem: com 128 documentos por passada, cada documento 2,3 vezes mais rápido que sozinho** | um perfil da rodada cifrada no notebook (80% do tempo de uma camada; não publicado: nomeia os passos do programa). Na máquina da colmeia, um documento e camada levou 15,7 s sozinho, 9,3 s com 64 documentos por passada e 6,8 s com 128: o tempo dos kernels de cada log (a sua linha `kernel runs`), cifrado menos aberto, sobre 2 tokens e os documentos: (31.589,7 − 168,8), (1.196.194,3 − 7.263,3) e (1.743.779,0 − 14.940,2) ms | medido |

## As máquinas

O notebook: um Intel Core i7-13620H (16 threads), o motor de processador. A máquina da colmeia: uma `Standard_E8as_v6` da Microsoft
Azure (AMD EPYC 9V74, 8 núcleos virtuais, 64 GB), West US. Nenhuma GPU nos dois.

## O que foi mudado nos logs

Cada log guarda a linha do dispositivo, os arquivos salvos (sem a pasta), a conferência das potências dos blocos (`outside = 0`), o
tempo e a memória; ficam de fora as linhas que nomeiam os arranjos carregados, os passos do programa e o comando (nomeava o arquivo do
programa). Nada mais foi mudado.

---

Autor: Cristiano Lima do Sacramento.
