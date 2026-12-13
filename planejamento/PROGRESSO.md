# Progresso do projeto: "A economia ainda importa para o eleitor?"

Sensibilidade da aprovação presidencial ao noticiário econômico desde jan/2020, frente a Segurança, Corrupção, Educação e Saúde. Desenho em [00_brief.md](00_brief.md) e [01_sintese_revisoes.md](01_sintese_revisoes.md).

**Última atualização:** 13/12/2026, 00h40 UTC.

Legenda: ✅ feito · 🔄 em andamento · 🟡 pronto, mas não rodado com os dados reais · ⬜ a fazer

## Visão geral

| Etapa | Situação |
|---|---|
| 0. Planejamento e revisões (método, pergunta, dados) | ✅ |
| 1. Investigação da fonte (GDELT) | ✅ |
| 2. Notebook de coleta | ✅ |
| 3. Coleta 2020–2026 | 🔄 1.130 de 2.526 dias (45%) |
| 4. Painel de acompanhamento | ✅ |
| 5. Visualização dos dados brutos | 🟡 |
| 6. Diagnóstico e limpeza | 🟡 |
| 7. Painel de veículos | ⬜ |
| 8. Temas e share de agenda | ⬜ |
| 9. Tom das manchetes e validação | ⬜ |
| 10. Aprovação presidencial (Kalman) | ⬜ (há uma base preliminar, ver abaixo) |
| 11. Modelos (ARDL, BVAR, nowcast) | ⬜ |
| 12. Texto final | ⬜ |

## Etapas feitas

### 0. Planejamento
- ✅ Brief, três revisões independentes e síntese.
- ✅ Na execução, foram lidos o brief, a síntese e as revisões de método e de dados. A revisão da pergunta (`rev_pergunta.md`) ainda não foi relida nessa fase.

### 1. Investigação da fonte
- ✅ Revisão do pipeline reconstruído inicial (`gdelt_br_headlines_reconstruido.ipynb`): filtro geográfico descartava muito, subdomínios como `noticias.r7.com` ficavam de fora e só se guardavam matérias de um tema.
- ✅ Horizonte: o feed em português começa em 18/02/2015, mas **o título (`PAGE_TITLE`) só existe a partir de 22/09/2019, 14h30 UTC** (teste com 414 arquivos e busca binária).
- ✅ Buracos conhecidos do GDELT: 15–16/10/2020, 19/10 a 17/11/2020 e 15/06 a 01/07/2025.
- ✅ Alternativa de buscar o título no site, para antes de 2019: só 101 de 200 links devolveram título; cerca de 9,2 milhões de links levariam uns 20 dias. **Descartada.**
- ✅ **Decisão:** coletar de jan/2020 em diante.

### 2. Notebook de coleta
- ✅ `gdelt_br_coleta_2020.ipynb`. Entra toda matéria de domínio brasileiro **ou** em português, sem filtro geográfico e sem classificar tema.
- ✅ Grava um arquivo por dia (UTC), com registro do que funcionou e falhou. Retoma de onde parou.
- ✅ Proteções: escrita atômica, conferência de tamanho e MD5, novas tentativas, parada após falhas seguidas, trava contra duas sessões no mesmo período, limite de horas e de espaço.
- ✅ Testado localmente: retomada, arquivo corrompido, falha simulada, trava e duas sessões em paralelo. Não foi testada uma queda real no Colab.
- ✅ **Decisão:** coleta completa, sem amostragem. O share de agenda exige contagem total; a amostra ficará só para o tom.

### 3. Coleta
- ✅ Primeira sessão: 877 dias (01/01/2020 a 26/05/2022), cerca de 7,7 milhões de matérias. Parou por desconexão do Colab.
- 🔄 Restante dividido em três sessões paralelas:

| Sessão | Período | Feito em 13/12, 00h40 UTC | Previsão restante |
|---|---|---|---|
| A | 27/05/2022 a 30/11/2023 | 81 de 553 (até 15/08/2022) | ~4,6 h |
| B | 01/12/2023 a 31/05/2025 | 58 de 548 (até 27/01/2024) | ~6,8 h |
| C | 01/06/2025 a 30/11/2026 | 114 de 548 (até 22/09/2025) | ~3,1 h |

### 4. Acompanhamento
- ✅ Página privada que lê os registros no Drive e mostra total, ritmo por sessão, previsão e gráfico de matérias por dia.

### 5. Visualização
- 🟡 `gdelt_br_visualizacao.ipynb`, só leitura: volume e buracos, calendário, veículos, idioma, hora de captura, títulos, tom do GDELT e busca de manchetes. Testado com 4 dias de jan/2020.

### 6. Diagnóstico e limpeza
- 🟡 `gdelt_br_tratamento.ipynb`: grava em pasta separada, incremental, marca em vez de apagar. Data em horário de Brasília, título sem o nome do veículo, identificador pelo endereço, marcas de português, seção e repetição, e critérios por portal e mês. Testado com 4 dias. **Aguarda a conferência na visualização.**

## Achados preliminares a conferir
Com apenas 4 dias (10 a 13/01/2020), portanto sem conclusão:

| Portal | Matérias por dia |
|---|---|
| G1 | 560 |
| UOL | 304 |
| O Globo | 133 |
| Folha | 25 |
| Estadão | 14 |
| CNN Brasil | 0 (estreou em março de 2020) |

Se Folha e Estadão continuarem baixos nos anos completos, o painel de 6 portais proposto precisa ser revisto.

## Próximos passos
1. ⬜ Rodar a visualização no Colab e conferir cobertura por portal e ao longo do tempo.
2. ⬜ Ajustar as regras e rodar o diagnóstico e a limpeza.
3. ⬜ Fixar o painel de veículos usando 2020–2022.
4. ⬜ Definir as palavras-chave dos 5 temas, **sem olhar a aprovação**.
5. ⬜ Calcular o share sobre a contagem completa.
6. ⬜ Amostrar ~40 títulos por tema por dia, anotar ~300 (2 pessoas, kappa ≥ 0,6) e medir o tom (BERTimbau).
7. ⬜ Série de aprovação com Kalman diário.
8. ⬜ ARDL, BVAR e nowcast (Ridge), com robustez.
9. ⬜ Texto de 6 a 10 páginas.

## Decisões pendentes
- Macro no modelo principal ou só no nowcast?
- Kalman diário, com a pesquisa entrando na data de divulgação?
- Título do estudo sobre poder preditivo?
- Quantos e quais portais no painel?
- Quem anota os 300 títulos?

## Base preliminar de aprovação
Há um CSV montado desde 2016, com duas métricas (aprova/desaprova e ótimo/bom) e lacunas em Dilma e no terceiro governo Lula. Precisa ser revisado antes de entrar no modelo.

## Onde está cada coisa
| Item | Local |
|---|---|
| Planejamento e este arquivo | este repositório, pasta `planejamento/` |
| Notebooks | pasta [`notebooks/`](../notebooks/) |
| Painel de acompanhamento | [`painel/painel_coleta.html`](../painel/painel_coleta.html), com o ID da pasta do Drive removido |
| Dados brutos | Google Drive: `gdelt_br_coleta_2020_v2/` |
| Dados tratados (quando rodar) | Google Drive: `gdelt_br_tratado_v1/` |

## Limitações já registradas
Só entra o que o GDELT captou; não há o texto das matérias; a data é a da captura, não a da publicação; os buracos deixam meses parciais; só duas eleições presidenciais no período; o estudo não é causal.
