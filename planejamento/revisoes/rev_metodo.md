# Revisão de método: aprovação presidencial e noticiário econômico (jan/2020–dez/2026)

## Passada 1: auditoria do desenho original

- **Sobra:** DAPT do BERTimbau, whitening completo, 10 pares por tema, TVP-VAR, FEVD móvel, atenção temporal, 7 scripts em três camadas. Nenhum deles muda a conclusão do paper.
- **Graus de liberdade:** o VAR de 6 variáveis com janela de 36 meses tem 13 coeficientes por equação, mais dummies, para 35 observações. Escolher p por BIC/AIC nessa amostra é ruído (dá p=1). Janelas móveis se sobrepõem em 35 de 36 pontos, então "variação no tempo" não é testável. Corte.
- **LSTM:** 14 a 18 entradas × 30 lags × 8–16 unidades dão cerca de 700 parâmetros. O alvo só existe nos dias de pesquisa (~40 por ano, ~250 no total). Não é defensável. Corte, junto com a atenção.
- **Vazamento:** (a) Z-score e baseline por veículo calculados na amostra inteira; (b) alvo disponível na data de fim de campo, e não na de divulgação; (c) suavização de Kalman (smoother). Para a aprovação, use apenas o estado filtrado. O smoother injeta futuro na aprovação e fabrica "o tom antecede a aprovação". O whitening e o DAPT não usam o desfecho, então o vazamento deles é leve, mas congelar tudo até dez/2022 é correto.
- **Identificação:** a mídia reage à aprovação e aos fundamentos. O brief usa macro só no LSTM, mas a pergunta é se a notícia econômica pesa além da economia real. Faltam controles macro (IPCA 12m e desocupação) na especificação principal. É a omissão mais grave.
- **Medida de tom:** não há validação humana. Um revisor cético pedirá isso antes de qualquer outra coisa. Em Segurança, Corrupção e Saúde a valência negativa é o próprio tema, então tom e share se confundem.
- **Kalman:** mensal não serve para nowcast diário.

## Passada 2: desenho enxuto, atacado como referee hostil

Desenho proposto: tom (BERTimbau sem DAPT, PCA-whitening em 128 dimensões, 5 pares) validado contra anotação humana. Estado latente em Kalman diário. Regressão ARDL e BVAR completos. Ridge no nowcast.

Ataques:
1. **"Seu eixo mede tom?"** Teste mínimo: 300 manchetes de Economia anotadas por 2 codificadores (kappa ≥ 0,6), mais 100 de cada rival, com Spearman do SemAxis e do léxico contra a anotação. O melhor dos dois vira o principal. Isso decide a escolha da medida, ao contrário de mais pares.
2. **"Cobertura do GDELT é irregular."** Teste mínimo: continuidade mensal por portal e share calculado sobre o total de manchetes dos portais da whitelist (denominador geral), para o share não herdar falhas de cobertura.
3. **"Dois presidentes e o COVID."** Teste mínimo: interação Economia × pós-2023 e exclusão de 2020.
4. **"Endogeneidade."** Não há como resolver. O teste mínimo é um placebo de adiantamento: o tom em t+1 não deve explicar ΔA em t. Se explicar, o resultado é de tendência comum e não de efeito.
5. **"Nowcast não bate o passeio aleatório."** É o resultado provável. Reporte-o com honestidade, com o piso de ruído amostral (~1,5 a 2,5 p.p.).

## Passada 3: versão final

**Dados.**
- GDELT GKG 2.0 via BigQuery. O DOC 2.0 só cobre cerca de 3 meses e não serve para 2020.
- 10 portais. Orçamento de M=40 títulos por tema por dia, ou seja, ~500 mil títulos no total, que cabe numa GPU.
- Dedup por Jaccard de tokens > 0,8 no mesmo dia, sem cosseno. Um repositório de parquet em 3 pastas e 4 scripts: coleta, tom, aprovação, modelos.

**Aprovação.**
- Local level diário (passeio aleatório) com observações esparsas, na data de divulgação.
- Variância p(1−p)·deff/n + τ_k², com deff≈1,5. House effects soma-zero com prior N(0,τ²).
- Série principal "aprova". Ótimo/bom entra como segunda equação de observação com intercepto e inclinação (2 parâmetros).
- Para o paper, use a média mensal do estado filtrado.

**Especificação principal (paper).**
- ΔA_m = c + ρΔA_{m−1} + Σ_j β_j I_{j,m−1} + β_E·(Econ×pós-2023) + γ(IPCA12m, desocupação) + dummy eleitoral + ε.
- I_{j,m} = tom·share, padronizado na janela-base.
- Cerca de 11 parâmetros para ~80 meses. Erros HAC com lag 3 e bootstrap por blocos (bloco 4, B=2000).
- Teste central: β_Econ contra a média dos rivais. Placebo de lead incluído.
- Complemento: BVAR Minnesota de 6 variáveis em amostra completa, p=2, λ₁=0,2, 2000 sorteios posteriores, Cholesky com mídia (Economia primeiro) antes da aprovação. Dá IRF e FEVD estáticos.

**Nowcast.**
- Alvo: ΔY na data de divulgação da pesquisa. Walk-forward expansivo, treino inicial de 30 a 36 meses, reestimação mensal.
- Preditores: para os 5 temas, EWMA de 7 e 30 dias do tom e do share (20 variáveis), mais estado anterior e macro defasada pela divulgação.
- Modelo: Ridge, com λ por validação em origem móvel.
- Comparadores: passeio aleatório sobre o estado filtrado, AR(1) e MIDAS exp-Almon (2 parâmetros por índice).
- Métrica: RMSE e Diebold-Mariano com correção HLN. Cerca de 150 pesquisas fora da amostra (a partir de 2023).
- LSTM: cortado. Entra só em apêndice, se sobrar tempo.

**Robustez (4).**
1. Datafolha isolado, ou ótimo/bom como alvo.
2. Tom por léxico em vez de SemAxis.
3. Ordem de Cholesky invertida, p=1, e exclusão de 2020 e dos meses eleitorais.
4. Valência pura contra ponderada, e subamostra casada (n_Econ = n_Saúde por dia).

**Corte:** DAPT, TVP-VAR, VAR móvel, FEVD móvel, LP, atenção, bootstrap de pares e brazembed, 5 dos 10 pares, dedup por cosseno, repositório medalhão.

**Riscos residuais:** só uma troca de incumbente; a Economia domina a agenda em 2020; o GDELT perde manchetes sem aviso; o tom pode ser mal calibrado fora da Economia.

**Limitações a declarar:** a associação é preditiva, sem causalidade. A medida de tom é de manchetes, não de consumo de mídia. Os macros não têm vintages reais (o SGS não guarda revisões do IBC-Br). Os resultados valem para 2020–2026 e uma única alternância de governo.

## Erros e inconsistências do brief

- O DOC 2.0 não alcança 2020.
- "Ponderação por √n" contradiz a variância p(1−p)/n, que implica peso ∝ n.
- Kalman mensal e nowcast diário são incompatíveis. Use passo diário.
- O alinhamento d* usa fim de campo, mas a pesquisa só é conhecida na divulgação (1 a 3 dias depois), o que vaza no nowcast.
- A janela de 30 dias antes de d* é inconsistente com o estado ancorado no mês-calendário.
- "Amostragem igual por tema, proporcional ao volume N" é ambíguo. Esclareça que M é igual entre temas e que a proporção vale só dentro do tema entre dias.
- O demeaning pela "média histórica" e o Z-score precisam ser da janela-base, e não da amostra inteira.
- O IBC-Br é revisado e não há vintage para ele. Use IPCA e desocupação.
- Share × valência mistura duas ideias, e a valência em Segurança é negativa por definição.
