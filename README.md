# Avaliador de TCC — agente que aprende com a professora

Agente para **avaliar trabalhos de conclusão de curso (TCC) de graduação e preparar bancas**,
construído para emular a exigência, a área de expertise e o estilo de uma professora com mais de
20 anos de docência — e para **melhorar a cada correção que ela faz**.

Funciona no [Claude Code](https://claude.com/claude-code) (terminal, app desktop ou claude.ai/code):
ao abrir este repositório, o Claude lê o `CLAUDE.md` e passa a ter os comandos abaixo.

## Como o agente "aprende"

```
     ┌──────────────────┐   /avaliar-tcc    ┌──────────────┐
     │ perfil + lições  │ ────────────────▶ │   parecer    │
     │ + rubrica +      │                   │  do agente   │
     │ exemplos reais   │                   └──────┬───────┘
     └────────▲─────────┘                          │ professora revisa
              │ /consolidar-aprendizados           ▼
     ┌────────┴─────────┐  /registrar-correcao ┌──────────────┐
     │ registro de      │ ◀─────────────────── │ discordâncias│
     │ correções        │                      │ + "por quê"  │
     └──────────────────┘                      └──────────────┘
```

1. **Perfil** (`perfil/perfil-docente.md`): quem você é, sua área, sua régua, seu tom. Preenchido por entrevista.
2. **Rubricas** (`perfil/rubricas/`): uma para trabalhos acadêmicos (graduação, mestrado, doutorado), uma para agência experimental e uma para plano de negócios. Critérios e pesos podem ser ajustados.
3. **Exemplos reais** (`perfil/exemplos-calibracao/`): seus pareceres antigos, anonimizados.
4. **Correções** (`aprendizado/registro-correcoes.md`): cada vez que você discorda, o agente pergunta *por quê* e registra.
5. **Lições consolidadas** (`aprendizado/licoes-consolidadas.md`): padrões recorrentes viram regras, **só com sua aprovação**. Elas têm prioridade sobre a rubrica.
6. **Calibração** (`aprendizado/calibracao.md`): mede a distância entre a nota do agente e a sua. Meta: desvio ≤ 0,5 ponto.

Tudo fica em arquivos de texto versionados no git: dá para ver, editar à mão e acompanhar a evolução do agente pelo histórico.

## Primeiros passos

1. **`/entrevista-perfil`** — o agente entrevista você (área, exigência, linhas vermelhas, tom, postura em banca).
2. Cole 3–5 **pareceres antigos** seus (notas variadas) durante a entrevista, ou salve-os em `perfil/exemplos-calibracao/`.
3. **`/calibrar trabalhos/x.pdf <sua nota/parecer>`** em 2–3 trabalhos que você já avaliou: o agente avalia às cegas e aprende com a diferença.
4. Use no dia a dia:
   - **`/avaliar-tcc trabalhos/aluno.pdf`** → parecer completo com nota proposta em `avaliacoes/`
   - **`/preparar-banca trabalhos/aluno.pdf`** → roteiro de arguição + ficha da apresentação
   - **`/registrar-correcao avaliacoes/<parecer>.md`** → sempre que discordar
   - **`/consolidar-aprendizados`** → a cada ~5 correções, ou ao fim do semestre

## Criação de aulas e atividades

O agente **`criador-de-aulas`** prepara materiais didáticos com a mesma régua usada nas bancas:
teoria aplicada a objetos reais, rigor conceitual (Peirce sem misturas não declaradas), atividades
que exigem processo e voz autoral (resistentes ao uso indevido de IA) e ponte explícita com os
critérios do TCC.

- **`/entrevista-perfil didatico`** → preenche `perfil/perfil-didatico.md` (formato de aula, métodos, repertório, avaliação, tom)
- **`/planejar-disciplina "Semiótica Aplicada, PP, 4º semestre, 72h"`** → plano de ensino com cronograma
- **`/criar-aula "ícone, índice e símbolo na publicidade, 100 min"`** → plano de aula minuto a minuto
- **`/criar-atividade "briefing de identidade visual para ONG, em grupo"`** → enunciado + rubrica + política de IA

Os materiais ficam em `aulas/disciplinas/<disciplina>/` (versionados). Correções feitas pela
professora entram no mesmo ciclo de aprendizado (`/registrar-correcao` → `/consolidar-aprendizados`),
com lições marcadas como "aulas".

## Estrutura

```
CLAUDE.md                         instruções gerais do projeto
.claude/agents/avaliador-academico.md            monografias, artigos, dissertações, teses
.claude/agents/avaliador-projeto-experimental.md agência experimental e plano de negócios
.claude/agents/criador-de-aulas.md               aulas, atividades e planos de ensino
.claude/commands/                 os comandos /...
perfil/                           sua régua (perfil, rubrica, exemplos)
aprendizado/                      memória de aprendizado (correções, lições, calibração)
modelos/                          modelos de parecer, roteiro de banca, plano de aula, atividade e plano de ensino
aulas/                            planos de ensino, aulas e atividades geradas (versionado)
trabalhos/                        TCCs a avaliar (NÃO versionado — LGPD)
avaliacoes/                       pareceres gerados (NÃO versionado — LGPD)
```

## Cuidados

- **Privacidade (LGPD)**: trabalhos e pareceres individuais ficam fora do git (`.gitignore`). Só exemplos anonimizados são versionados. Mantenha o repositório **privado**.
- **Decisão é humana**: o agente propõe nota e encaminhamentos; a avaliação oficial é sua e da banca.
- **Integridade acadêmica**: o agente sinaliza *indícios* (citação ausente, referência inconsistente, possível texto gerado por IA), nunca acusa. Para plágio, use também o detector oficial da instituição.
- **Normas**: a rubrica-base usa ABNT (NBR 14724, 6023, 10520, 6024, 6027, 6028); ajuste no perfil se seu curso usa outra norma ou manual próprio.
