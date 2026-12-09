---
description: Avalia um trabalho (TCC, dissertação, tese ou projeto experimental) e gera parecer com nota proposta, no estilo da professora
argument-hint: <caminho do arquivo em trabalhos/> [tipo: monografia|artigo|dissertacao|tese|agencia|plano-de-negocios]
---

Trabalho a avaliar: $ARGUMENTS

1. **Escolha o agente pelo tipo de trabalho** (se não estiver claro pelo argumento ou pelo próprio
   arquivo, pergunte à professora):
   - Monografia, artigo, dissertação, tese → subagente `avaliador-academico`
   - Agência experimental com cliente real, campanha, plano de negócios → subagente
     `avaliador-projeto-experimental`
2. Se o arquivo for PDF ou DOCX, extraia o texto primeiro (ex.: `pdftotext -layout` ou `pandoc`),
   preservando a numeração de páginas para as citações de evidência. Em projetos experimentais,
   extraia também as imagens das peças (ex.: `pdfimages` ou `pdftoppm`) para que o agente as examine.
3. Peça, se a professora tiver: o **projeto original** (pré-projeto, qualificação ou projeto
   aprovado) e o **regulamento** (nota mínima, pesos).
4. Mande o agente escolhido seguir integralmente o processo do seu arquivo em `.claude/agents/`.
5. Mostre à professora: a decisão proposta, a nota, os 3 problemas mais graves, o nível de indícios
   de IA e as lições consolidadas acionadas. Termine perguntando se ela concorda; se não, sugira
   `/registrar-correcao`.
