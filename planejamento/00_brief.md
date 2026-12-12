# Brief do projeto (para revisores) — somente PLANEJAMENTO, sem execução/código

## Pergunta
"A economia ainda importa para o eleitor?" Sensibilidade da aprovação presidencial brasileira ao noticiário econômico desde jan/2020, frente a 4 temas concorrentes (Segurança, Corrupção, Educação, Saúde).

## Entregáveis-alvo (escopo realista)
(1) Estudo de research macro breve, 6–10 páginas. (2) Nowcast diário da aprovação presidencial.
Princípio: "navalha de Okun" — o melhor possível com o mais simples factível. Cada componente deve mudar uma conclusão ou ser exigido por revisor cético.

## Desenho original (completo, provavelmente sobredimensionado)
Etapa 1 — Dados
- GDELT (GKG 2.0 ou DOC 2.0), títulos (PAGE_TITLE/title) desde jan/2020; timestamps UTC→America/Sao_Paulo.
- Whitelist de portais (G1, Folha, Estadão, UOL, O Globo, R7, Poder360, CNN Brasil, Agência Brasil, Valor); checar continuidade mensal. Excluir por URL: /esportes/, /famosos/, /entretenimento/, /horoscopo/, /mundo/, /internacional/.
- Queries temáticas neutras por tema, com exclusões negativas (ex.: skincare/dieta em Saúde).
- Amostragem estratificada igualitária: orçamento total M igual por tema; coleta diária proporcional ao volume real N_{j,t}; dentro de n_{j,t}, dividir igualmente entre K veículos ativos, redistribuindo sobras. Salvar série bruta N_{j,t}.
- Aprovação presidencial: todas as pesquisas nacionais (Datafolha, Ipec, Quaest, PoderData, IPESPE, MDA/CNT) com datas de campo, n, metodologia (aprova/desaprova vs ótimo/bom).
- Macro (só p/ LSTM): IPCA, IBC-Br, desocupação PNAD, com data de divulgação (vintage).
Etapa 2 — Repositório append-only: bronze/silver/gold em parquet por dia; artifacts/ congelados (DAPT BERTimbau, whitening, centróides SemAxis, baselines por veículo, scaling); doc_id = sha256(data_brt+veiculo+titulo_normalizado); 7 scripts.
Etapa 3 — Limpeza: manter caixa/acento/números/palavras funcionais; html.unescape, NFC; remover prefixos (AO VIVO:, VÍDEO:, OPINIÃO:) e sufixos de veículo; 5–35 palavras; descartar chamadas instrucionais; dedup intradiária (entre temas por densidade de termos-chave; republicações de agência com cosseno>0,90).
Etapa 4 — Modelagem
- 4.1 SemAxis com BERTimbau: DAPT único (MLM 15%, max_len 64, 2–3 épocas, lr 3e-5) na janela-base; embeddings mean-pooling; whitening global (mu_ref, W_ref); 10 pares contrastivos (+1/−1) por tema; score = projeção do embedding whitened no eixo; outlet demeaning (subtrai média histórica veículo×tema); agregação diária em 2 passos (média dentro do portal, depois média simples entre K_t portais).
- 4.2 Aprovação latente: Kalman mensal one-sided (estado filtrado), house effects aditivos, escalas separadas aprova vs ótimo/bom, ponderação por √n. Alinhamento: indicadores sobre os 30 dias [d*−29, d*] antes do fim de campo d*. Índice mensal ponderado I_{j,m} = share de agenda × valência; Z-score.
- 4.3 Rolling VAR 6 variáveis (aprovação + 5 índices), sem controles macro, dummies (transição jan/2023; eleições ago–out/2022 e 2026), janelas 36/48 meses, p por BIC/AIC, β da aprovação com bootstrap, FEVD móvel h=4, Cholesky com mídia antes da aprovação.
- 4.4 Nowcast LSTM + atenção temporal: janela 30 dias dos 5 índices + volumes + Y_{t−1} + macro (ragged edge), 8–16 unidades, dropout 0,3–0,4, walk-forward expansivo vs benchmark Ridge/MIDAS.
Etapa 5 — Robustez: TVP-VAR; valência pura vs ponderada; matched subsampling (n_Econ=n_Saúde diário); bootstrap leave-k-out dos pares (corr>0,90) e comparação com brazembed-pt-br; VAR só com Datafolha e saldo líquido; inspeção dos pesos de atenção e comparação com MIDAS (Almon).

## Decisões já tomadas / propostas em discussão
- Período: jan/2020–dez/2026; calibração congelada até dez/2022 (evita vazamento no walk-forward).
- Proposta de enxugamento: tom via BERTimbau SEM DAPT, whitening simples, ~5 pares/tema (opção B) + léxico (opção C) como robustez; Ridge/MIDAS como modelo principal do nowcast e LSTM como desafiante (atenção só se LSTM vencer); alvo ΔY; cortar TVP-VAR/Projeções Locais/FEVD móvel (talvez BVAR Minnesota); 7 scripts → ~4; robustez no texto: Datafolha isolado, ordenação alternativa de Cholesky, valência pura vs ponderada, matched subsampling.
- Kalman: house effects soma-zero; variância da medida p(1−p)/n + τ_k²; estado ancorado no mês-calendário (mês de fim de campo).
- Hash do doc_id minimalista, independente das regras da Etapa 3.
- Dados macro com vintage (último valor publicado até t).
- Preocupações abertas: ~72–84 pontos mensais; VAR 6 vars com janela 36–48 meses tem poucos graus de liberdade; endogeneidade (mídia↔aprovação); share de agenda sensível à largura das queries; GDELT PAGE_TITLE cobre irregularmente; calibração/whitening/baselines usando janela futura vazam no walk-forward.

Contexto: hoje é dez/2026. Repositório atual está vazio quanto ao projeto (greenfield).
