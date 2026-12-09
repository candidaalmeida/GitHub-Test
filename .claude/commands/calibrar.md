---
description: Mede o quanto o agente se parece com a professora, avaliando "às cegas" um trabalho que ela já avaliou
argument-hint: <trabalho em trabalhos/> <parecer/nota real dela>
---

Calibração "às cegas": $ARGUMENTS

1. **Sem ler o parecer/nota da professora**, peça ao subagente `avaliador-tcc` que avalie o trabalho.
2. Só então leia o parecer real dela e compare critério a critério: nota, decisão, problemas
   apontados por ela e não pelo agente (falsos negativos), apontados pelo agente e não por ela
   (falsos positivos), e diferenças de tom.
3. Registre em `aprendizado/calibracao.md` e recalcule os indicadores.
4. Converta as diferenças relevantes em entradas `C-NNN` no `registro-correcoes.md`
   (status PENDENTE), já com generalização proposta.
5. Guarde o parecer real anonimizado em `perfil/exemplos-calibracao/`.
6. Reporte: desvio desta rodada, tendência acumulada e o que mais precisa ser aprendido.
