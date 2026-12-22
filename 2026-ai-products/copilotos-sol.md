# Copilotos de IA para médicos — adoção como métrica de produto

**Unimed-BH · 2026**

## Problema

Durante o atendimento, médicos cooperados perdiam tempo buscando informações do paciente, protocolos e respostas administrativas.

## Produto

Um portfólio de copilotos de IA generativa dentro do sistema do consultório:

| Copiloto | O que faz | Maturidade |
|---|---|---|
| Síntese de Informações | Resume o histórico do paciente | Piloto ampliado |
| Protocolos Clínicos | Responde com base nos protocolos da operadora | Produção |
| Dúvidas Frequentes | Apoia médicos e secretárias em questões administrativas | Produção |

Todos mostram a fonte da resposta e um aviso de conteúdo gerado por IA, e passam por validação médica antes de cada ampliação.

## Resultados (primeiros 4 meses)

| Indicador | Resultado |
|---|---|
| Médicos da base que abriram o painel | 91% |
| Médicos que usaram algum copiloto | 74% |
| Distribuição de uso | Síntese 46,6% · Protocolos 33,2% · Dúvidas 20,2% |
| Engajamento do Síntese | cerca de 2× mais eventos por médico que os demais |
| Backlog | 17 itens priorizados, 10 entregues no período |

## Decisão

O Síntese era o copiloto mais usado. Usamos esse dado para justificar a ampliação dele primeiro, em vez de ampliar os três ao mesmo tempo.

## Meu papel

- Consolidei as métricas de adoção e uso, o backlog e a governança documental.
- Usei os dados de engajamento para justificar a ampliação do Síntese.
- Acompanhei a observabilidade da solução: rastreio de sessão, custos e roteamento.
- Investiguei divergências de dados mapeando as fontes do copiloto contra as do sistema de origem.

## Aprendizados

- **Uso decide onde investir.** Adoção é o primeiro sinal de valor, antes de qualquer cálculo de ROI.
- **Ainda falta medir tempo economizado.** O próximo passo é uma amostra cronometrada por consulta e o NPS dos médicos.
