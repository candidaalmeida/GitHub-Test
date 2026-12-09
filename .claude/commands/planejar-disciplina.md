---
description: Monta o plano de ensino de uma disciplina (ementa, objetivos, cronograma, avaliação, bibliografia)
argument-hint: <disciplina> [curso, nível, carga horária, nº de encontros, ementa oficial se houver]
---

Pedido: $ARGUMENTS

1. Use o subagente `criador-de-aulas` com o modelo `modelos/plano-de-ensino.md`.
2. Se a instituição tem ementa oficial, peça-a: o plano deve respeitá-la literalmente.
3. Garanta progressão (do repertório à análise e à criação), distribuição equilibrada das
   avaliações e alinhamento de cada instrumento com os objetivos.
4. Salve em `aulas/disciplinas/<disciplina>/plano-de-ensino.md`.
5. Mostre o cronograma à professora e ofereça gerar, em seguida, as aulas (`/criar-aula`) e as
   atividades (`/criar-atividade`) previstas.
