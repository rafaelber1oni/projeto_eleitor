# Revisão da pergunta de pesquisa: "A economia ainda importa para o eleitor?"

## Passada 1: diagnóstico do desenho original

**O que o desenho identifica:** a covariância dinâmica (mensal, ~72–84 pontos) entre o tom/atenção do noticiário econômico, em títulos de portais, e a aprovação presidencial agregada, comparada a quatro temas concorrentes. É sensibilidade da aprovação à cobertura, não "economia importa para o eleitor".

**Lacunas do título:**
- Mídia pode ser mediador (agenda-setting) ou reflexo de condições reais e da própria aprovação (endogeneidade). Com Cholesky e N pequeno, o VAR não separa as duas leituras.
- Ausência de fundamentos: sem IPCA, desemprego e renda no modelo principal, não se sabe se o tom econômico carrega informação além dos fatos. "Economia importa" exige comparar tom da mídia com fundamentos.
- Polarização: o efeito pode ser assimétrico (bolsonaristas e lulistas processam a mesma notícia de forma diferente). Agregado esconde isso, e o teste de "ainda" sugere declínio do voto econômico.
- Choques confundidos: pandemia e auxílio emergencial (2020–21) são a maior variação exógena de renda, mas coincidem com saúde dominando a pauta. Troca Bolsonaro→Lula em 2023 muda sinal do "tom" favorável ao governo.
- "Ainda" implica mudança temporal, mas o painel começa em 2020; sem série pré-2020 não há "ainda", apenas heterogeneidade entre subperíodos.
- Valência por SemAxis mede tom do título, não bem-estar econômico; share de agenda depende da largura das queries.

**Hipótese nula interessante:** a aprovação é insensível ao noticiário econômico, relativamente a Segurança/Saúde/Corrupção. Resultado informativo em qualquer direção: (a) tom econômico antecede aprovação e domina os demais, (b) é irrelevante depois de controlar fundamentos, (c) a sensibilidade muda entre regimes (pandemia, Bolsonaro, Lula 3), (d) outros temas (Segurança, Corrupção) dominam em ano eleitoral.

## Passada 2: recorte e ataque

**Pergunta:** Em que medida o tom e a atenção do noticiário econômico preveem variações mensais da aprovação presidencial no Brasil (2020–2026), comparado a outros temas, e isso muda entre subperíodos?

**Hipóteses:**
- H1 (informação preditiva): o tom econômico defasado (1–2 meses) tem poder preditivo (Granger/ΔR² fora da amostra) sobre ΔAprovação, acima de AR e dos fundamentos (IPCA, desemprego).
- H2 (dominância relativa): a sensibilidade ao tom econômico é maior que à de Segurança, Corrupção, Educação e Saúde (em média, e exceto em picos temáticos).
- H3 (instabilidade): a sensibilidade varia com o regime: forte na pandemia/auxílio e em 2022, fraca sob alta polarização (2023–26), com sinal condicionado ao incumbente.

**VE:** índice mensal de tom econômico (SemAxis, versão simples) e share de atenção; por tema. **VD:** ΔAprovação (aprova ou saldo líquido, Kalman mensal). **Período:** jan/2020–dez/2026, com subperíodos: P1 pandemia/Bolsonaro (2020–21), P2 eleição 2022 (ago–out e transição), P3 Lula 3 (2023–26, com 2026 eleitoral).

**Ataque do referee hostil:**
1. *Mídia ≠ eleitor:* títulos de portais não são consumo; a associação pode refletir ambos respondendo à economia real. Resposta: controlar fundamentos; declarar que é preditivo, não causal.
2. *Ecological fallacy:* série agregada não prova que indivíduos mudam voto por notícia. Declarar explicitamente.
3. *Endogeneidade:* mídia↔aprovação; Cholesky arbitrário. Resposta: ordenação alternativa; só em robustez; evitar linguagem causal.
4. *Poder estatístico:* 6 variáveis × 36–48 meses é inviável. Resposta: regressões bivariadas/pequenas (ΔY em tom_j defasado, tema a tema, com HAC), Granger e, no máximo, BVAR.
5. *Medida:* validade do SemAxis; GDELT irregular. Resposta: léxico como segundo método; correlação com IPCA percebido como validação convergente.
6. *Vazamento:* calibração congelada até dez/2022 é aceitável, mas então P2–P3 viram teste fora da amostra; declarar.
7. *Múltiplos testes e N pequeno:* H3 em 3 subperíodos tem poucos meses cada; reportar intervalos, não p-valores isolados.
8. *Pesquisas:* house effects e mudança metodológica; Kalman mitiga, mas a incerteza deve propagar para as estimativas.

## Passada 3: versão final

**Título:** "Notícia econômica e aprovação presidencial no Brasil, 2020–2026: poder preditivo do tom da mídia frente a temas concorrentes." (Evitar "A economia ainda importa para o eleitor?" como título; usar como pergunta motivadora na introdução, respondida com cautela.)

**Contribuição (3 linhas):**
1. Série mensal de tom e atenção por tema (5 temas) a partir de títulos, comparável entre eles, reproduzível e com validação convergente.
2. Evidência sobre se a economia é o tema de maior valor preditivo para a aprovação, e como isso varia entre pandemia, eleição 2022 e Lula 3.
3. Um nowcast diário simples que serve de aplicação e teste fora da amostra do conteúdo informacional da mídia.

**Concessões aceitáveis:** tom via BERTimbau sem DAPT, ~5 pares/tema, léxico como robustez; sem TVP-VAR, FEVD móvel nem Projeções Locais; Ridge/MIDAS como principal e LSTM só como desafiante (apêndice, sem atenção); alvo ΔY; modelos pequenos (bivariados, Granger, BVAR) em vez de VAR de 6 variáveis; ~4 scripts; doc_id minimalista.

**Não se concedem:** controles de fundamentos (IPCA, desocupação, com vintage), pois sem eles H1 não é interpretável; Kalman com house effects, ou ao menos Datafolha isolado; separação por subperíodo (H3); raw N_{j,t} para separar atenção de tom.

**Limitações a declarar explicitamente:**
- Não estima efeito causal da mídia nem do voto econômico; é sensibilidade preditiva agregada.
- Ecological fallacy e mídia ≠ consumo do eleitor.
- A mídia pode ser reflexo da aprovação (causalidade reversa) ou da economia real.
- ~80 observações mensais, subperíodos com 20–30 meses; poder baixo e risco de achar sinais espúrios.
- Cobertura irregular do GDELT, seleção de portais, sensibilidade a queries (share de agenda).
- Sem eleitorado heterogêneo (polarização) nem pesquisas por subgrupo; 2026 incompleto/não observável.
- "Ainda" não é testável sem pré-2020; só mudança dentro de 2020–26.

**Estrutura (6–10 págs):**
1. Introdução e pergunta (1 p.)
2. Literatura e hipóteses: economic voting, agenda-setting, polarização (1 p.)
3. Dados: GDELT, tom, aprovação, macro (1,5 p.)
4. Método: SemAxis simples, Kalman, regressões ΔY/Granger/BVAR (1,5 p.)
5. Resultados: H1, H2, H3 (2 p.)
6. Nowcast como aplicação (1 p.)
7. Robustez e limitações (0,75 p.)
8. Conclusão (0,5 p.)

**Apêndice / trabalho futuro:** validação detalhada do tom, pares e leave-k-out, LSTM e atenção, TVP-VAR, versão com microdados (painel individual, Quaest/Datafolha por subgrupo), mídia por orientação, 2026 pós-eleição, série pré-2020 para testar "ainda".
