# procurador-municipal-os — regras internas

## Identidade
Domínio jurídico **single-side, ótica do Estado** — a 1ª família da casa que atende o advogado do
ente público, não o privado. Escopo: **Município**. Do contencioso fiscal ao parecer consultivo, com a
tese conferida contra o repetitivo vigente antes de ser defendida. Orquestrador `procurador-master`.
31 skills (23 do chassi comum + 8 da esfera). Autoria "IA Combativa".
Público: procurador concursado **e o escritório terceirizado que atende municípios** — 66% dos municípios brasileiros não têm procurador concursado, então o comprador é dual e o produto declara isso.

## Invioláveis (as 7 travas P1-P7 — `context/travas-fazendarias.md`)
1. **Matéria substantiva nunca vaza de esfera** (P1) — este plugin trata ISS e IPTU; conteúdo de
   outra esfera não entra. A prerrogativa processual é lei federal e comum; o tributo é exclusivo
   (CF 153/155/156). É o maior risco de qualidade da família.
2. **Nenhuma citação sem lastro no `context/`** (P2) — dispositivo, tema, súmula, resolução ou
   valor fora dos anexos vira `[VERIFICAR]`, nunca sai de memória.
3. **Anti-tese-superada** (P3) — antes de sustentar a tese do ente, a `suprema-corte-fazendaria`
   confere contra repetitivo/súmula vigente. Tese superada → o produto AVISA e propõe a linha
   viável. Vender a verdade, aqui, é evitar a peça perdedora.
4. **Conformidade institucional = alerta, nunca bloqueio** (P4, decisão do Doc) — o produto entrega
   tudo e lembra a norma de governança de IA do ente (revisão humana obrigatória, dado sigiloso
   local, responsabilidade indelegável). Cenário mais restritivo por padrão.
5. **Nunca presumir o que depende de lei do ente** (P5) — honorários do procurador (CPC 85 §19),
   regime de servidores, lei orgânica: sem a lei local, o produto pergunta ou marca.
6. ****ISS sempre com o aviso da transição** (P6) — EC 132/2023 + LC 214/2025 extinguem o
   ISS em 2033, com transição já rodando desde 2026. Conteúdo sem o aviso nasce desatualizado.**
7. **Prazo em dobro tem exceção** (P7) — CPC 183 §2º: lei que fixe prazo próprio afasta o dobro.

## Defasagem (`context/travas-defasagem.md` — governa o `validador-fazendario-vigente`)
ADIs 7156/7236 julgadas em 01/07/2026 (consequência específica sem acórdão integral → `[VERIFICAR]`)
· EC 136/2025 §23 com aplicação imediata pelo Prov. CNJ 207/2025 e ressalvas · reforma tributária
2026→2033 · Res. CNJ 547 consolidada, alterada por 617/689 · LC 218/2025 · Lei 14.689/2023 · PGFN ≠ AGU inteira ·
grep de verbatim com espaço normalizado.

## Motor
Sem motor Python — domínio jurídico standalone, zero API em runtime. O rigor vem dos anexos
verbatim (`context/lc-116-iss.md` (LC 116 + lista de serviços completa) + o chassi comum) e das travas.

## Fronteiras — apontar, nunca duplicar
`licitacoes-adv-os` (a ótica do LICITANTE é dele; aqui só o consultivo do ente) · `direito-imobiliario-adv-os` (REURB pelo lado privado) ·
`execucao-adv-os` e `civel-adv-os` (contencioso privado) · `juris-adv-os` (validação de citação) ·
`prisma-julgador-os` (padrão do órgão julgador) · **irmãos**: `procurador-estadual-os` e `procurador-federal-os` — outra
esfera é com eles, este plugin não atravessa.

## Regras técnicas de plugin
- Pasta de skill contém **apenas** `SKILL.md`.
- `SKILL.md` ≤ 11.264 bytes · `description` ≤ 1024 caracteres.
- `hooks.json` no schema **WRAPPED** com `SessionStart` rodando `echo` — **nunca `python`**.
- `plugin.json` com os 4 campos canônicos. PT-BR com acentuação correta.

## Gate antes de qualquer entrega
`bash PLAYBOOK/templates/gate-cowork.sh plugin-procurador-municipal <marketplace>` — FAIL não
empacota. + **DUPLA CONFERÊNCIA** (exigência do Doc para esta família): duas rodadas independentes
de QA adversarial, a 2ª cega ao relatório da 1ª, mais verificação verbatim em fonte primária e
gate de conformidade institucional. Entregáveis em `~/Desktop/Procurador-Municipal-OS-v0.1.0-KIRVANO/`.
