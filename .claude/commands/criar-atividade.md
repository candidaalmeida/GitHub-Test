---
description: Cria uma atividade avaliativa (exercício, trabalho, seminário, briefing, prova) com enunciado, rubrica e política de IA
argument-hint: <tipo e tema> [disciplina, nível, individual/grupo, prazo, peso]
---

Pedido: $ARGUMENTS

1. Use o subagente `criador-de-aulas` e mande-o seguir integralmente o processo do seu arquivo
   em `.claude/agents/`, com o modelo `modelos/atividade.md`.
2. Se faltar algo essencial (tipo, tema, nível) e não for possível inferir, pergunte de uma vez só.
3. A atividade deve sair com: enunciado pronto para os alunos, política de uso de IA, evidências
   de processo exigidas, rubrica com pesos e descritores e, se for prova, gabarito comentado.
4. Se a atividade preparar para o TCC, ela deve indicar qual critério da rubrica de TCC treina.
5. Mostre o enunciado e a rubrica à professora e pergunte se aprova; se discordar de algo de fundo,
   sugira `/registrar-correcao`.
