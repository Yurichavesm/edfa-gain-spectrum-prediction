# Comparação retrospectiva: MLP final × implementação pública SJTU (OFC 2026)

## Origem do resultado

A equipe SJTU disponibilizou [código, arquitetura e checkpoint treinado](https://github.com/kayneZhu/ofc_ml), incluindo `models/finetuned_model.pt`. O checkpoint foi usado em uma **nova inferência local** sobre o [TestGround online](https://github.com/ofc-ml-challenge/ofc-ml-challenge-data-code/tree/main/Features/TestGround), e as previsões foram comparadas aos respectivos rótulos usando o **mesmo MAE médio por observação nos canais WSS ativos** empregado para a MLP final.

**A SJTU não publicou 0,091094 dB.** Esse MAE foi calculado no presente estudo com o checkpoint público. Ele **não equivale** aos 0,054 dB do conjunto de validação do artigo dos autores, nem ao score oficial da final presencial.

Os MAEs registrados pelo autor e reavaliados com a rotina de auditoria no Databricks são:

| Cenário | N | MLP (dB) | SJTU local (dB) |
|---|---:|---:|---:|
| Aging | 4.400 | 0,087263 | 0,068667 |
| SHB | 864 | 0,105130 | 0,068157 |
| Unseen | 15.792 | 0,135578 | 0,098597 |
| **Global** | **21.056** | **0,124232492** | **0,091093729** |

Razão inversa entre os MAEs globais: `100 × MAE_SJTU_local / MAE_MLP = 73,33%`. É **indicador descritivo definido pelo estudo**, não acurácia, classificação nem pontuação oficial da OFC.

## Notebooks

- [`notebooks/10_comparacao_sjtu.ipynb`](../notebooks/10_comparacao_sjtu.ipynb): **versão limpa**, sem o antigo modelo de comparação. Reconstrói as entradas da SJTU, carrega o checkpoint, prevê o TestGround online, salva `predicoes_sjtu_testground.csv` e calcula o MAE local. **As células não foram reexecutadas após a limpeza**, portanto não trazem outputs. Foi validada a sintaxe; a execução histórica ocorreu em notebook anterior.
- [`notebooks/11_auditoria_final_mlp_vs_sjtu.ipynb`](../notebooks/11_auditoria_final_mlp_vs_sjtu.ipynb): lê as previsões salvas de ambos os modelos, a máscara e os rótulos oficiais; confere dimensões, calcula os MAEs por cenário e globais e gera hashes SHA-256. **O notebook publicado não contém outputs embutidos**; o autor registrou `AUDITORIA APROVADA` ao executá-lo no Databricks.
- [`notebooks/01_pipeline_mlp_essencial.ipynb`](../notebooks/01_pipeline_mlp_essencial.ipynb): gera o checkpoint e as previsões da MLP final.

## Como reproduzir no Databricks

1. Disponibilizar os CSVs oficiais do [OFC TestGround online](https://github.com/ofc-ml-challenge/ofc-ml-challenge-data-code/tree/main/Features/TestGround) sob `/Volumes/workspace/default/ofc2026/Features/TestGround/` (`test_features.csv` e `test_labels.csv`).
2. Em um notebook com Python, `numpy`, `pandas`, `torch` e `scikit-learn`, executar **`10_comparacao_sjtu.ipynb`**, em sessão nova, na ordem. O código fixa o repositório SJTU no commit [`61c9788`](https://github.com/kayneZhu/ofc_ml/commit/61c9788c20ad5052cd5bedc089d1784c504871d2). Gera:
   - `/Volumes/workspace/default/ofc2026/resultados/comparacao_sjtu/predicoes_sjtu_testground.csv`
   - `/Volumes/workspace/default/ofc2026/resultados/comparacao_sjtu/manifesto_inferencia_sjtu.json`
3. Gerar ou recuperar as previsões da **MLP final**, produzidas pelo notebook principal, em:
   - `/Volumes/workspace/default/ofc2026/resultados/modelagem_espectral_transferencia/predicoes_mlp_v2_48ep_testground.csv`
4. Executar **`11_auditoria_final_mlp_vs_sjtu.ipynb`**. A auditoria grava:
   - `/Volumes/workspace/default/ofc2026/resultados/comparacao_sjtu/auditoria_mlp_final/tabela_mae_mlp_sjtu.csv`
   - `/Volumes/workspace/default/ofc2026/resultados/comparacao_sjtu/auditoria_mlp_final/auditoria_por_observacao.csv`
   - `/Volumes/workspace/default/ofc2026/resultados/comparacao_sjtu/auditoria_mlp_final/manifesto_auditoria.json`
5. Conferir a mensagem `AUDITORIA APROVADA`. Ela só aparece se os números calculados estiverem dentro da tolerância histórica e se dimensões, máscaras e cenários forem consistentes.

## Reprodutibilidade e ressalvas

- A avaliação da SJTU foi feita com **o checkpoint público**, sem retreinamento. A configuração de pré-processamento é reconstruída a partir dos arquivos de treinamento do repositório SJTU; ela **não é idêntica** à preparação das entradas usada no treinamento da MLP, mas a avaliação usa o mesmo conjunto de observações, rótulos, canais ativos e a mesma **definição de MAE**.
- O MAE é calculado por registro: `sum_{c ativo} abs(real - previsto) / n_canais_ativos`; o resultado global é a média desses valores nas 21.056 observações. A média agrupada por **todos** os canais ativos é uma métrica diferente e não é a usada na razão de 73,33%.
- Os arquivos de previsões existentes não guardam IDs de observação; a auditoria verifica forma, rótulos e métricas, mas o alinhamento depende da **ordem de linhas** preservada pelos dois notebooks. Não equivale a teste cego ou independente, pois o TestGround foi consultado durante desenvolvimento.
- **A validação no Databricks não equivale a uma execução independente neste repositório.** Os dados oficiais completos, checkpoints da MLP e arquivos de previsões gerados no Volume **não estão incluídos neste commit**. Para auditoria completa dos artefatos, preservar os arquivos e os manifestos gerados no Databricks. Não se atribui o MAE local à publicação dos autores.

## Fontes

- SJTU (código público e pesos): <https://github.com/kayneZhu/ofc_ml>, commit `61c9788c20ad5052cd5bedc089d1784c504871d2`.
- OFC (TestGround online): <https://github.com/ofc-ml-challenge/ofc-ml-challenge-data-code/tree/main/Features/TestGround>.
- Qiu et al., *Global Spectral Mapping Strategy for EDFA Gain Profile Prediction* (relatório da equipe SJTU): <https://drive.google.com/file/d/1Oqnwf9rqTXCEpvPPRNrCn5JlXeS5kmw5/view> (MAE de validação publicado: 0,054 dB, em conjunto diferente).