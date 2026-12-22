# Inter Arcade — gamificação para ativar novos clientes

**Estudo de estratégia · out/2025** · [apresentação em PDF](inter-arcade.pdf)

## Problema

O banco adiciona em média 1,6 milhão de novos clientes por trimestre, mas a taxa de ativação em 30 dias desacelerou (segundo os relatórios trimestrais). **42,2% dos novos clientes não fazem nenhuma transação no primeiro mês.**

**Meta:** levar a ativação D30 de 57,8% para 65% em 6 meses.

## Hipótese

Três barreiras explicam a falta de ativação, e mini jogos no app atacam cada uma:

| Barreira | Como o Arcade responde |
|---|---|
| A primeira tarefa é "séria" e exige esforço | Um primeiro contato lúdico, antes de qualquer tarefa financeira |
| Não há motivo para voltar nos primeiros dias | Um ciclo diário de recompensas |
| O valor (cashback) só aparece depois de depositar | O cliente ganha antes de gastar, e transaciona para usar o que ganhou |

## Experimento

- **Teste A/B:** onboarding padrão contra Arcade no primeiro login.
- **Métrica principal:** ativação D30.
- **Métricas guardiãs:** CAC de ativação e ticket médio no marketplace do banco.
- **Critério de lançamento:** +5 p.p. de ativação D30, com 95% de significância e sem piora nas guardiãs.

| Métrica de engajamento | Meta |
|---|---|
| Jogaram ao menos uma vez na 1ª semana | 70% |
| Jogos por usuário no 1º mês | 5 |
| Resgate de recompensas | 25% |

## MVP em 6 semanas

1. **Semanas 1–2:** fluxos, protótipo, design system e API de pontos.
2. **Semanas 3–4:** interface e primeiro mini jogo integrado.
3. **Semanas 5–6:** testes, feature flag e teste A/B para 10% da base.

## Viabilidade

Com custos ilustrativos (R$ 15 por recompensa e 25% de resgate, ou R$ 3,75 por jogador), o objetivo é validar o CAC de ativação e um payback de até 12 meses.

## Risco de canibalização

Pagar por uma ativação que aconteceria de graça. A métrica guardiã é a ativação por outros meios. Se ela cair, o Arcade passa a ser oferecido só a quem não ativou sozinho nos primeiros 7 dias.
