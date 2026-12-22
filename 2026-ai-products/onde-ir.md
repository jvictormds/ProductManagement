# Onde Ir — agente de IA para direcionamento assistencial

**Unimed-BH · Horizontes Hub · 2026** · Product Lead desde jan/2026

## Problema

Na hora de buscar atendimento, o beneficiário muitas vezes não sabe se precisa de pronto atendimento, consulta presencial ou teleconsulta. Sem orientação, o pronto atendimento parece o caminho mais seguro, e isso sobrecarrega o PA com casos de baixa complexidade.

## Produto

Agente conversacional no app da Unimed-BH. O beneficiário conta os sintomas, o agente investiga dentro dos protocolos assistenciais e indica o destino adequado, até o agendamento.

O produto está em produção para toda a carteira desde set/2025. Eu assumi o produto em jan/2026, na versão 1.3.

## Decisão principal: de agente único a multiagente (v1.4)

| | v1.3 — agente único | v1.4 — multiagente |
|---|---|---|
| Estrutura | Um LLM interpreta, decide, conversa e raciocina em cada chamada | Intake, Safety Gate, 12 agentes especialistas, classificador e composer |
| Contexto | Prompt longo e genérico para toda a jornada | Prompts curtos e específicos, chamados sob demanda |
| Segurança | Regras dentro do mesmo contexto da conversa | Safety Gate com regra fixa, sem consumo de LLM |
| Custo | Alto e imprevisível | Previsível e escalável |

**Stack:** Amazon Bedrock, AWS Lambda, Amazon ECS, DynamoDB, Bedrock Guardrails e LangGraph.

## Resultados

| Indicador | Resultado |
|---|---|
| Custo diário de operação após a v1.4 | −53% a −58% |
| Tokens por interação | de ~14,7 mil para ~6,4 mil (−57%) |
| Adesão ao percurso indicado | mais de 80% |
| Assertividade em auditoria médica | mais de 99% |
| Percursos que terminam em PA presencial | ~18% |

O case foi selecionado para o AWS Summit São Paulo 2026.

## Meu papel

- Priorizei e acompanhei a evolução para a arquitetura multiagente com o time de engenharia e dados.
- Conduzi a homologação com a área clínica e a medição de custo antes e depois.
- Estruturei a governança de melhorias, separando ajustes de produto de mudanças que exigem avaliação clínica.

As versões 1.0 a 1.2 foram construídas antes da minha entrada, por um squad de médicos, saúde digital, dados, IA e tecnologia.

## Aprendizados

- **Custo é decisão de arquitetura.** Usar LLM só onde ele gera valor reduziu o custo pela metade sem perder qualidade clínica.
- **Segurança não deve depender do modelo.** Uma regra fixa antes do LLM é mais barata e mais auditável.
- **Mudança de prompt pode ser mudança clínica.** Por isso, a governança separa o que o produto ajusta do que o time médico precisa avaliar.
