# As 8 travas de defasagem — o que o `validador-fazendario-vigente` recusa (TV1-TV8)

> Cada uma nasce da DESIGN-SPEC §5 (19/08/2026), que por sua vez nasce da PESQUISA-META de
> 18/08/2026. São o inverso das travas P1-P7: aquelas impedem o produto de **inventar**; estas
> impedem o produto de **repetir o que já mudou**. Governam a skill `validador-fazendario-vigente`
> (C0), que roda antes de qualquer entrega.
>
> **Valem idênticas nos três plugins.** O texto da trava é o da spec, sem uma palavra alterada.
> Selo herdado da pesquisa: ✅ confirmado · 🟡 divergência/incerto.

| # | Trava | Aplicação prática | Base |
|---|---|---|---|
| **TV1** | **Lei 14.230/2021** (improbidade): ADIs 7156/7236 julgadas pelo STF em **01/07/2026** | `improbidade-defesa-e-autoria` (C4) aplica o retrato pós-julgamento: o STF invalidou a redução pela metade do prazo prescricional, preservou a exigência de dolo e o rol taxativo de condutas e fixou outros parâmetros. Consequência específica não sustentada pela notícia oficial ou sem conferência do acórdão integral recebe `[VERIFICAR]`; não tratar as ADIs como pendentes nem extrapolar o resultado | STF, ADIs 7156/7236 + notícia de 01/07/2026 |
| **TV2** | **EC 136/2025 §23** (precatórios): limites de aplicação imediata segundo o Provimento CNJ 207/2025, ressalvadas ulterior regulamentação e decisão do STF | `precatorios-e-rpv` (C1) aplica o art. 5º do Provimento CNJ 207/2025: os limites do §23 têm aplicação imediata, inclusive com possibilidade de revisão dos planos de 2025 a requerimento do ente. A regra é expressamente provisória até atualização da Res. CNJ 303 e/ou decisão do STF. O Parecer FONAPREC 65/2026, no PP público 0008461-14.2025.2.00.0000, é fonte complementar, não a única base nem decisão final | Prov. CNJ 207/2025, arts. 1º e 5º + Parecer FONAPREC 65/2026 |
| **TV3** | **Reforma tributária**: cronograma 2026→2033 conferido contra o anexo; nunca citar ICMS/ISS como permanentes | Todo texto de ICMS ou ISS é conferido contra `reforma-tributaria-transicao.md`: em 2027-2028, CBS à alíquota de referência reduzida em **0,1 p.p.** e IBS de **0,1%**; em 2029-2032, participação do IBS de **10%/20%/30%/40%** e de ICMS/ISS de **90%/80%/70%/60%**; em **2033**, extinção de ICMS/ISS. Tratamento permanente ou fórmula “IBS sobe 10 p.p. ao ano” é recusado | LC 214/2025, arts. 344 e 347 + Receita Federal |
| **TV4** | **Resolução CNJ 547/2024 consolidada, alterada pelas Resoluções 617/2025 e 689/2026** | `triagem-baixo-valor` (C2) separa extinção por falta de interesse da análise de prescrição: arts. 1º-B/1º-C exigem intimação, controle e decisão judicial, não extinção automática; reconhecida a prescrição, o §4º veda nova cobrança do crédito alcançado. O art. 4º-A alcança créditos **inscritos em dívida ativa**, não “parcelas vincendas”. A 689 não substituiu o art. 1º | Res. CNJ 547 consolidada + Res. CNJ 689/2026 |
| **TV5** | **LC 218/2025** (ISS guincho/içamento no local da obra) — pós-corte de treino, citar do anexo | `iss-conteudo-e-lista` (municipal) cita a **LC 218/2025, de 24/09/2025** — ISS de guincho/guindaste/içamento devido **no local da obra** — a partir do anexo, nunca de memória: é alteração posterior ao corte de treino, ao lado da LC 157/2016, sobre a LC 116/2003 | pesquisa §2.2 |
| **TV6** | **Lei 14.689/2023** (voto de qualidade CARF reintroduzido) — nunca a regra anterior | `carf-contencioso-administrativo` (federal) aplica o **voto de qualidade reintroduzido pela Lei 14.689/2023** ✅ sobre o Decreto 70.235/72. Qualquer texto que descreva a regra **anterior** de desempate como se fosse a vigente é recusado | pesquisa §2.2 |
| **TV7** | **PGFN ≠ AGU inteira** (LC 73/93): o mapa de quem representa o quê antes de qualquer peça federal | `pgu-e-estrutura-da-agu` (federal) fixa o mapa antes da peça: a **PGFN é órgão da AGU (LC 73/93, art. 12)**, responsável pela cobrança da dívida ativa da União e pela representação em matéria **fiscal**; a AGU tem outros ramos — Advocacia da União (defesa geral), Procuradoria-Geral Federal (autarquias/fundações), Consultoria-Geral da União — que fazem a defesa **não-fiscal**. Tratar "PGFN" como sinônimo de advocacia pública federal é o erro que esta trava pega | pesquisa §2.2 + Armadilha 7 |
| **TV8** | grep de verbatim com espaço normalizado (herança da família) | Toda âncora citada verbatim (dispositivo do CPC, LINDB, LEF, CF 100) é conferida contra a captura do `context/` por grep com **espaço normalizado** — com controle **positivo** e **negativo**, porque grep que não acha nada só vale depois de provar que acharia se estivesse lá | família |

---

## Por que estas oito, e não outras

Cada trava aqui corresponde a um ponto em que **a redação vigente em 2026 não é a que se lembra de
cor** — e onde citar de memória produz erro que o comprador enxerga na hora:

- **Quatro exigem retrato posterior ao corte de treino:** TV1 (ADIs 7156/7236 julgadas em
  01/07/2026), TV2 (EC 136/2025 + Prov. CNJ 207/2025), TV4 (Res. CNJ 689/2026, de 08/07/2026) e
  TV5 (LC 218/2025, de 24/09/2025). Não há como acertá-las sem ler as fontes oficiais.
- **Duas exigem qualificação cuidadosa:** TV1 não admite extrapolar o resultado sem o acórdão
  integral; TV2 aplica a orientação imediata do Prov. CNJ 207/2025, com a ressalva expressa de
  ulterior regulamentação e/ou decisão do STF.
- **Duas são reversões de regime:** TV3 (ICMS/ISS deixam de ser permanentes) e TV6 (o voto de
  qualidade no CARF **voltou**) — em ambas o conteúdo antigo está tecnicamente correto para o
  passado e errado para hoje.
- **Uma é de escopo:** TV7 — não é defasagem de data, é confusão institucional que faz a peça
  federal nascer no órgão errado.
- **TV8 é o método** que sustenta as outras sete: conferir, com controle positivo e negativo, em vez
  de confiar no silêncio do grep.
