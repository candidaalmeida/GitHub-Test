---
description: Avalia um TCC (versão escrita) e gera parecer com nota proposta, no estilo da professora
argument-hint: <caminho do arquivo em trabalhos/> [curso] [tipo: monografia|artigo|projeto]
---

Use o subagente `avaliador-tcc` para avaliar o trabalho: $ARGUMENTS

- Se o arquivo for PDF ou DOCX, extraia o texto primeiro (ex.: `pdftotext -layout` ou `pandoc`),
  preservando a numeração de páginas sempre que possível para as citações de evidência.
- Siga integralmente o processo descrito em `.claude/agents/avaliador-tcc.md`.
- Use o modelo `modelos/parecer-escrito.md`.
- Salve o parecer em `avaliacoes/` e mostre à professora: decisão proposta, nota, os 3 problemas
  mais graves e as lições consolidadas acionadas.
- Termine perguntando se ela concorda; se não, sugira `/registrar-correcao`.
