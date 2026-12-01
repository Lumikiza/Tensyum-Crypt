# Tensyum-Crypt

**Tensyum-Crypt** calcula sobre dados cifrados (criptografia homomórfica: BGV, BFV e CKKS) em placas de vídeo e processadores de
qualquer fabricante, com o mesmo resultado, bit a bit, em todos eles: um servidor busca, compara e calcula sem nunca ver os dados e
sem a chave, e só quem tem a chave lê o resultado. É construído sobre o **Tensyum**, uma linguagem de programação e o seu compilador
criados por Cristiano Lima do Sacramento (Lumikiza).

Este repositório guarda os **logs e as saídas das rodadas**, como as máquinas os escreveram, para que qualquer pessoa veja o que foi
rodado e o que saiu. Não tem código-fonte nem programa, e não descreve como a linguagem ou o seu compilador funcionam.

English version: [README.md](README.md).

## Os resultados

| | resultado | onde |
|---|---|---|
| 5 | **Busca cifrada:** 1.048.576 modelos biométricos em cerca de 40 s em 14 máquinas de processador, 0 erro, o mesmo resultado bit a bit em duas formações de dois fabricantes; na placa de vídeo de um notebook, 524.288 modelos em 102,6 ms por consulta, 12,7 vezes mais rápido que o OpenFHE no mesmo notebook; documentos buscados com as perguntas cifradas, 5 de 5 com a resposta e o escore da busca aberta | [publications/5-encrypted-search/](publications/5-encrypted-search/README.pt-BR.md) |
| 9 | **Um modelo de 117 bilhões de parâmetros lendo documentos cifrados:** o gpt-oss-120b com os produtos dos especialistas calculados sobre o estado do token cifrado (BGV), os mesmos tokens e logits, byte a byte, do modelo aberto, com um, quatro e sessenta e quatro documentos por passada | [publications/9-llm-over-encrypted-documents/](publications/9-llm-over-encrypted-documents/README.pt-BR.md) |

A pasta de cada publicação tem uma página com cada número que ela dá, o arquivo e a linha em que ele está, e como conferi-lo.

---

Autor: Cristiano Lima do Sacramento.
