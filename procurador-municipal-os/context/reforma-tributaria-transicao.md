# Reforma tributária — o cronograma que põe ICMS e ISS em extinção programada

> Extraído da PESQUISA-META da família Procuradores (18/08/2026), §2.3 ("Achado transversal que
> muda TUDO em ICMS/ISS") e Armadilha 2. **Regra dura:** ano, percentual e tributo entram EXATOS
> como a pesquisa coletou. Selo herdado: ✅ confirmado (URL + data).
>
> Anexo do chassi comum, mas com efeito assimétrico: é **alerta para o municipal (ISS) e para o
> estadual (ICMS) ao mesmo tempo** — não é matéria de uma esfera só. Governa a trava **P6** e a
> trava de defasagem **TV3**.

---

## 1. O que foi instituído

**EC 132/2023 (reforma tributária) + LC 214/2025** ✅ instituíram:

- **IBS** — Imposto sobre Bens e Serviços, de competência **estadual/municipal**
- **CBS** — Contribuição sobre Bens e Serviços, de competência **federal**

em **substituição gradual ao ICMS e ao ISS**.

## 2. O cronograma — a tabela

| Ano | Situação |
|---|---|
| **2026** | **Ano-teste:** CBS 0,9% + IBS 0,1%, compensados com PIS/COFINS — **ICMS e ISS seguem cobrados normalmente** |
| **2027-2028** | CBS à alíquota de referência, **reduzida em 0,1 ponto percentual**; IBS de **0,1%**; **extinção de PIS/COFINS** |
| **2029** | Participação do IBS: **10%**; participação de ICMS/ISS: **90%** |
| **2030** | Participação do IBS: **20%**; participação de ICMS/ISS: **80%** |
| **2031** | Participação do IBS: **30%**; participação de ICMS/ISS: **70%** |
| **2032** | Participação do IBS: **40%**; participação de ICMS/ISS: **60%** |
| **2033** | **Extinção do ICMS e do ISS** |

**Fontes:**
- `gov.br/receitafederal/.../reforma-tributaria-do-consumo/entenda` ✅ — **atualizado 03/07/2026**
- **LC 214/2025, arts. 344 e 347**, no texto oficial compilado ✅

## 3. A regra de produto — trava P6, obrigatória e não opcional

> **Todo conteúdo de ICMS ou de ISS que o produto gerar carrega o aviso da transição.**

Não é rodapé de cortesia. Hoje é **2026, o ano-teste**: ICMS e ISS estão vigentes e cobrados
normalmente — mas com data de extinção marcada (**2033**) e com a proporção começando a virar em
**2029**. Conteúdo sobre esses dois tributos escrito **sem** o aviso da transição **nasce
desatualizado por design**, e o comprador — procurador municipal ou estadual, o perfil mais técnico
da família — percebe na primeira leitura.

**Como o aviso entra, na prática:**

1. **No conteúdo substantivo da esfera.** As skills `iss-conteudo-e-lista`, `iptu-e-taxas` e
   `divida-ativa-municipal` (municipal) e `icms-conteudo`, `ipva-e-itcmd` e `divida-ativa-estadual`
   (estadual) fecham com o cronograma acima quando o assunto é ICMS ou ISS.
2. **Nas skills dedicadas.** `transicao-iss-ibs` (municipal) e `transicao-icms-ibs` (estadual)
   aplicam este anexo ao tributo da esfera — são as donas do cronograma.
3. **No validador.** O `validador-fazendario-vigente` recusa (**TV3**) qualquer texto que trate
   ICMS ou ISS como tributo **permanente**, sem horizonte.

**O que o aviso NÃO faz:** não diz que ICMS/ISS "já acabaram" nem que a cobrança de hoje é
inválida. Em 2026 os dois são exigíveis e a execução fiscal deles corre normalmente — o aviso é de
**horizonte**, não de invalidade. Confundir os dois seria errar contra o próprio ente.

## 4. Regras de uso

1. **Anos e percentuais exatos.** 2026 · 2027-2028 · 2029 · 2030 · 2031 · 2032 · **2033** ·
   0,9% CBS + 0,1% IBS · redução de 0,1 p.p. na alíquota de referência da CBS · participações
   IBS/ICMS-ISS de 10/90, 20/80, 30/70 e 40/60. Isso **não** significa “IBS sobe 10 pontos
   percentuais ao ano”. Nenhum número fora desta tabela (alíquota final do IBS, alíquota de
   referência, trava de teto, split payment) foi coletado pela pesquisa → `[VERIFICAR]`, nunca de
   memória (trava **P2**).
2. **Dispositivo da LC 214/2025 exige conferência.** Os arts. **344 e 347** sustentam este recorte;
   qualquer outro artigo ou consequência não capturada aqui exige conferência e, se necessário,
   `[VERIFICAR]`.
3. **A fonte vai junto quando o cronograma for para parecer.** A Receita Federal (atualizada em
   03/07/2026) e a LC 214/2025, arts. 344 e 347, sustentam a tabela — parecer que projeta receita
   ou planeja transição cita a fonte, não "a reforma".
4. **Nunca é matéria federal aqui.** Este anexo trata do efeito da reforma sobre **ICMS e ISS**, os
   tributos das esferas estadual e municipal. A CBS aparece só como contraparte do cronograma —
   conteúdo federal substantivo vive no anexo próprio da esfera federal (trava **P1**).
