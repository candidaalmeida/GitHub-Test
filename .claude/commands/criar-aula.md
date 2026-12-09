---
description: Cria o plano de uma aula (ou sequência de aulas) completo, no estilo da professora
argument-hint: <tema> [disciplina, curso, nível, duração, modalidade, nº de aulas]
---

Pedido: $ARGUMENTS

1. Use o subagente `criador-de-aulas` e mande-o seguir integralmente o processo do seu arquivo
   em `.claude/agents/`, com o modelo `modelos/plano-de-aula.md`.
2. Antes, se faltar algo essencial (tema, disciplina, nível ou duração) e não for possível inferir
   pelos materiais em `aulas/`, pergunte à professora de uma vez só, em no máximo 4 perguntas.
3. Se for uma sequência, gere um arquivo por aula e um resumo com a progressão entre elas.
4. Mostre à professora: os objetivos, o roteiro com os tempos, a tarefa, as suposições e os
   pontos [CONFERIR]. Pergunte se ela quer slides (pptx), documento (docx/PDF) ou ajustes; se
   discordar de algo de fundo, sugira `/registrar-correcao`.
