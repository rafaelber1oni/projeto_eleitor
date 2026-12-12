# Revisão de dados, fontes e limpeza (3 passadas)

## Passada 1 — Auditoria de fontes e riscos

**GDELT.** O GKG 2.0 é a escolha correta e o DOC 2.0 deve ser evitado como fonte principal. O DOC API tem janela móvel de ~3 meses, no máximo 250 registros por chamada e ranking opaco, o que torna a série irreproduzível. O GKG tem 15 min de resolução e URL, mas **PAGE_TITLE só existe dentro de V2.1 Extras (XML)** e vem de extração automática. A cobertura é irregular: muitos registros de portais brasileiros ficam sem título ou com título genérico ("G1 – O portal de notícias"). Isso só se confirma empiricamente.

Riscos principais:
- **Cobertura variável no tempo.** A taxa de ingestão do GDELT mudou várias vezes (2020–21 e depois). Se N_{j,t} sobe ou cai por causa do crawler, o "share de agenda" mede o GDELT e não a mídia.
- **Seleção por query.** GKG não tem busca por texto livre. A seleção é por V2Themes (taxonomia em inglês, com viés de tradução) ou por palavras na URL ou no título. Os dois filtros produzem vieses diferentes, e o share de agenda depende da largura da query.
- **Duplicação.** A mesma URL aparece em vários lotes de 15 min. Além disso há republicação de agência (Agência Brasil, Estadão Conteúdo) e variações de título entre capa e matéria.
- **Fuso.** O campo DATE é a hora de captura, não a de publicação. Isso gera defasagem de horas a dias na primeira indexação.
- **Paywall e link rot.** Se só se usa o título do GKG, o problema é pequeno. Ele aparece apenas se alguém quiser buscar o texto depois. Folha, Estadão, O Globo e Valor têm paywall.
- **N_{j,t} como atenção.** Ele mistura produção editorial, indexação do GDELT e escolha de manchetes. Serve como proxy ordinal, não como volume absoluto.

**Pesquisas.** Há três problemas estruturais.
- Escalas diferentes: aprova/desaprova (Datafolha usa ótimo/bom; Quaest e PoderData usam aprova/desaprova), com modos de coleta diferentes (presencial, telefone, online).
- House effects reais, da ordem de 3–6 pp.
- Descontinuidade de divulgação: cadência irregular, com lacunas de meses em 2020–21 para vários institutos. Ipespe e MDA/CNT são intermitentes, e os institutos entram e saem.

**Macro.** O vintage do IPCA é trivial porque quase não revisa. IBC-Br e PNAD revisam e têm defasagem de ~45 e ~30 dias. Só o nowcast precisa de vintage. O estudo VAR usa dados finais, desde que isso seja declarado.

**Vazamento.** Os pontos de risco são whitening, centróides e baselines por veículo calculados com janela futura, o DAPT e a seleção de queries ou pares contrastivos olhando a aprovação. A calibração congelada até dez/2022 resolve a maior parte.

*Crítica da passada 1:* a lista é longa. Só três riscos mudam conclusões: cobertura variável no tempo, PAGE_TITLE ausente e house effects.

## Passada 2 — Pipeline mínima viável

**Fonte primária.** Usar o GKG 2.0 bruto (arquivos de 15 min no BigQuery público `gdelt-bq.gdeltv2.gkg_partitioned` ou nos CSVs). Filtrar por domínio, extrair o título de V2Extras e deduplicar por URL canônica. **Fallback:** consulta DOC 2.0 por domínio e mês, apenas para auditar a cobertura. Segundo fallback: RSS e feeds de sitemap dos portais, usados para estimar a taxa de captura do GDELT e não para substituí-lo.

**Whitelist enxuta (5–6 veículos).** Usar G1, Folha, Estadão, UOL, O Globo e CNN Brasil. Os critérios são cobertura contínua e título presente. Cortar Valor (enviesado a economia), Agência Brasil e R7 até que a checagem de continuidade os justifique. Poder360 entra se tiver cobertura.

**Limpeza essencial:** NFC e unescape; remoção de sufixo e prefixo de veículo; dedup por URL e por título normalizado dentro do dia; faixa de 5–35 palavras; filtro de URL (esportes, entretenimento, internacional).
**Dispensável:** dedup por cosseno >0,90 e por densidade de termos-chave (usar o hash de título exato mais Jaccard de shingles, se necessário); descarte de "chamadas instrucionais" (criar regra só se a anotação mostrar >3% de ocorrência).

**Tamanho de amostra.** Para uma média mensal de tom com desvio-padrão do score de ~1 e erro-padrão alvo de 0,1, são necessários ~100 títulos por tema, mês e veículo. Entre 5 veículos, isso dá ~500 por tema-mês. Se um tema-mês tiver <150 títulos totais, marcar como NA e não interpolar. Não é preciso amostrar se o volume cabe na máquina: é melhor usar o corpus completo e ponderar.

**Validação manual.** Anotar 300 títulos, estratificados por tema (60 por tema) e por ano, para duas coisas: pertinência ao tema (precisão alvo ≥85%) e sinal de tom (concordância ≥70%). Dois anotadores em 60 títulos para κ ≥ 0,6. Esta é a única validação que um revisor cético realmente exigirá.

**Ataque hostil:**
1. "Share de agenda sem controle de cobertura é artefato." Resposta: dividir o N_{j,t} do tema pelo N total do veículo no mesmo dia (denominador = todos os títulos do veículo), e não pelo total dos 5 temas.
2. "Cinco veículos entram e saem." Fixar a lista e excluir o mês se algum veículo estiver abaixo de 50% da mediana.
3. "O título de manchete não é o tom do texto." Isso fica como limitação.
4. "Pares contrastivos escolhidos depois de ver os dados." Registrar os pares antes de ver a aprovação.

## Passada 3 — Versão final

**Checklist numérico antes de modelar** (todos têm de ser verificados empiricamente):
- Título presente em ≥90% dos registros por veículo-mês (senão excluir o veículo-mês).
- Razão N_veículo,t / mediana móvel de 12 meses entre 0,5 e 2; quebras estruturais testadas (CUSUM) na série do total do veículo.
- Duplicados após dedup <2% (amostra manual de 200).
- Share de tema por veículo com CV entre veículos <0,5 (senão, usar efeito fixo de veículo).
- Cobertura de pesquisas: ≥1 ponto por mês em ≥90% dos meses; caso contrário, o Kalman interpola e a variância do estado sobe (reportar).
- House effect estimado, com intervalo, para cada instituto; soma zero.
- Anotação: precisão de tema ≥85%, κ ≥0,6.
- Teste de placebo: tom de Esportes (excluído) não deve prever aprovação.

**Essencial:** GKG com título, whitelist de 5–6, dedup por hash e URL, 300 títulos anotados, Kalman com house effects, calibração congelada em 2022.
**Cortar das Etapas 1–3:** parquet em bronze/silver/gold (um parquet por mês basta), `artifacts/` com 7 scripts (usar 3–4), amostragem estratificada, dedup semântico, DAPT, macro no estudo (só no nowcast), Valor/R7/Agência Brasil.

**Inconsistências do brief:**
- A amostragem "igualitária por tema" iguala o orçamento por tema, o que **destrói o N_{j,t}** relativo entre temas. Ao mesmo tempo, o share de agenda precisa do volume real. Solução: contar tudo (N bruto, barato) e amostrar apenas para a pontuação do tom. O share nunca deve vir da amostra.
- O doc_id inclui `titulo_normalizado`, o que contradiz o hash "independente das regras da Etapa 3". Usar sha256(URL canônica).
- O Kalman ancorado no mês-calendário e o alinhamento de 30 dias antes do fim de campo usam duas lógicas diferentes de tempo. Escolher uma.
- Cobertura "desde 2020" mas calibração até 2022: o nowcast tem apenas ~48 meses fora da amostra, com a eleição de 2022 e 2026 dominando. Isso limita qualquer conclusão sobre o LSTM.

**Riscos residuais (viram limitação):** título não é texto; GDELT não é amostra representativa da mídia; mídia de elite e não consumo do eleitor; endogeneidade mídia-aprovação sem identificação; ~72–84 pontos mensais; revisões de macro.
