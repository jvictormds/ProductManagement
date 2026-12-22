# Atendimento Horizontes Hub — agente de IA para qualificar oportunidades no WhatsApp

**Horizontes Hub · 2026**

## Problema

O Hub recebe pelo mesmo canal clientes interessados em produtos, startups, parceiros, investidores, participantes de eventos e instituições. Antes, alguém precisava identificar manualmente o interesse de cada contato e encaminhá-lo para a área certa.

## Produto

Agente no WhatsApp que identifica a intenção de cada contato, responde com base no conteúdo oficial do Hub e encaminha para o canal certo.

| Intenção | Destino |
|---|---|
| "Quero falar com vendas" | Marketplace e contato comercial |
| "Tenho uma startup" | Investimentos e formulário de conexão |
| "Quero saber sobre IA" | Portfólio de produtos |
| "Quero participar de eventos" | Agenda de eventos e inscrição |

**Arquitetura:** usuário → WhatsApp → Cogfy Messenger → motor de IA → classificação de intenção → base de conhecimento institucional → direcionamento.

## Meu papel

Definição do problema e da experiência, engenharia de prompt, desenho das jornadas, configuração do agente no Cogfy Messenger e estruturação da base de conhecimento.

## Aprendizado

Um agente de atendimento também pode ser um agente de negócio: cada intenção reconhecida abre uma jornada com um objetivo comercial próprio.

Demonstração: [jvictormds.com/cases/atendimento-horizontes-hub](https://jvictormds.com/cases/atendimento-horizontes-hub)
