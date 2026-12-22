# Mais 60 Saúde — agente de acompanhamento de pessoas 60+ no WhatsApp

**Horizontes Hub · 2026**

## Problema

Programas de acompanhamento de pacientes idosos dependem de profissionais para fazer contatos periódicos, coletar informações e registrar a evolução de cada paciente. O processo manual tem alto esforço, registros diferentes entre si e pouca escala.

## Produto

Agente de IA no WhatsApp, um canal que o público 60+ já usa, que faz entrevistas periódicas em linguagem simples e entrega um resumo estruturado para a equipe de enfermagem.

1. **Boas-vindas:** o agente se apresenta e explica para que serve.
2. **Entrevista guiada:** perguntas simples e acolhedoras.
3. **Coleta estruturada:** hábitos, adesão ao tratamento e condições relatadas.
4. **Síntese automática:** um resumo para apoiar a equipe assistencial.

**Arquitetura:** paciente → WhatsApp → Cogfy Messenger → prompt principal → IA generativa → coleta e estruturação → síntese → equipe de enfermagem.

## Escopo

| O agente faz | O agente não faz |
|---|---|
| Acompanhamento periódico | Diagnosticar doenças |
| Coleta em linguagem natural | Prescrever medicamentos |
| Síntese automática para a equipe | Emitir parecer clínico |
| Educação em saúde | Decidir sozinho sobre o cuidado |

Qualquer sinal de atenção vai para a equipe de enfermagem.

## Meu papel

Definição do problema e dos requisitos, desenho da conversa, engenharia de prompt, construção do agente no Cogfy Messenger e definição dos limites assistenciais.

## Aprendizado

Transformar um questionário clínico em conversa exige adaptar a linguagem ao público. O valor para a equipe está na síntese, não na conversa.

Demonstração com dados fictícios: [jvictormds.com/cases/mais-60-saude](https://jvictormds.com/cases/mais-60-saude)
