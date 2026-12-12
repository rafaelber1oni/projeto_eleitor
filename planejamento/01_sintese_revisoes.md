# Síntese das 3 revisões (método, pergunta de pesquisa, dados)

> Status: planejamento. Nada foi verificado empiricamente (GDELT, cobertura de `PAGE_TITLE`, disponibilidade de vintage). Relatórios completos em `revisoes/`.

## Convergências
| Tema | Consenso |
|---|---|
| Fonte | GKG 2.0 bruto (BigQuery). DOC 2.0 só para auditar cobertura (janela ~3 meses, não alcança 2020). |
| NLP | BERTimbau sem DAPT, whitening simples, 5 pares por tema, validação com ~300 títulos anotados, léxico como comparador. |
| VAR 6 variáveis em janela móvel | Cortar. BVAR Minnesota em amostra completa + regressão pequena (ARDL). |
| Nowcast | Ridge/MIDAS principal; LSTM e atenção fora (ou apêndice). |
| Estrutura | 7 scripts → 3–4; sem bronze/silver/gold (um parquet por mês). |
| Limitações | Não causal; mídia de elite; N pequeno; endogeneidade; cobertura irregular do GDELT; ecological fallacy. |

## Divergências a decidir
1. **Macro no modelo principal** — pergunta e método: sim (IPCA, desocupação); dados: só no nowcast. Recomendação: incluir.
2. **Frequência do Kalman** — método: passo diário, pesquisa entra na data de divulgação (fim de campo vaza informação). Recomendação: diário.
3. **Nº de portais** — dados: 5–6; método: 10. Recomendação: começar com 6.
4. **Orçamento amostral** — contar tudo para o share; amostrar só para pontuar tom (a amostragem igualitária destrói o share).

## Erros / inconsistências do brief original
- DOC 2.0 não cobre 2020.
- Ponderar por √n contradiz variância p(1−p)/n.
- Kalman mensal incompatível com nowcast diário.
- `doc_id` com título normalizado depende da limpeza → `sha256(URL canônica)`.
- Z-score e demeaning devem usar só a janela-base.
- IBC-Br sem vintage disponível → precisa de regra.
- Em Segurança, share e valência se confundem.
- OOS do nowcast curto (~48 meses) e dominado por eleições.

## Desenho consolidado proposto
- **Pergunta:** poder preditivo do tom econômico sobre ΔAprovação frente a 4 temas, por regime (2020–21, 2022, 2023–26). Título sobre "poder preditivo"; a pergunta original vira motivação.
- **Dados:** GKG 2.0, 6 portais; share sobre contagem total; tom sobre ~40 títulos/tema/dia.
- **Tom:** BERTimbau sem DAPT, PCA-whitening 128 dim, 5 pares/tema, validado em 300 títulos anotados.
- **Aprovação:** Kalman diário one-sided, house effects soma-zero, variância p(1−p)·deff/n + τ².
- **Paper:** ARDL (~11 parâmetros, HAC lag 3, bootstrap por blocos) + controles macro + BVAR Minnesota.
- **Nowcast:** Ridge com EWMA vs. passeio aleatório, AR(1), MIDAS; Diebold-Mariano com HLN.
- **Robustez (máx. 4):** Datafolha isolado; tom por léxico; valência pura vs. ponderada; subamostra casada.

## Decisões pendentes do usuário
1. Macro no modelo principal: sim ou só nowcast?
2. Kalman diário com data de divulgação?
3. Título sobre poder preditivo?
4. Quem anota os 300 títulos?
