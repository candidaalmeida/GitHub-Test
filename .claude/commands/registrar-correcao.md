---
description: Registra onde a professora discordou do agente, para o agente aprender com ela
argument-hint: <parecer em avaliacoes/> [comentários livres da professora]
---

A professora vai corrigir uma avaliação do agente. Parecer/correções: $ARGUMENTS

1. Leia o parecer indicado. Se ela não disse o que discorda, pergunte de forma objetiva:
   - A nota está certa? Se não, qual seria a dela?
   - A decisão (aprova / ressalvas / reprova) está certa?
   - Houve algo que o agente apontou e não é problema? Algo que deixou passar?
   - O tom soou como ela? Algum trecho que ela nunca escreveria?
2. Para **cada** discordância, pergunte "por quê?" até chegar ao princípio por trás
   (ex.: não só "a nota é 7", mas "porque eu não aceito pesquisa de opinião sem instrumento validado").
3. Acrescente uma entrada `C-NNN` em `aprendizado/registro-correcoes.md` para cada discordância,
   no formato do arquivo, com uma **generalização proposta** (a regra que valeria para outros trabalhos).
4. Se houver nota dela, acrescente uma linha em `aprendizado/calibracao.md` e recalcule os indicadores.
5. Se ela forneceu uma versão corrigida do parecer, guarde-a anonimizada em
   `perfil/exemplos-calibracao/` — é o melhor material de aprendizado de tom.
6. Se a correção é claramente uma regra geral e ela confirmar, já proponha a lição consolidada
   (ver `/consolidar-aprendizados`); caso contrário, deixe como PENDENTE.
7. Mostre o que foi registrado.
