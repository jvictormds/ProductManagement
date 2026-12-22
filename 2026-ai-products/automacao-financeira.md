# Automação financeira com IA — do mapeamento ao app em uso

**Unimed-BH · 2026**

## Problema

Um discovery de IA na área financeira priorizou dois processos manuais:

1. **Conciliação de recebimentos de intercâmbio.** Era o último processo do contas a receber ainda feito em planilhas, com PROCV e tabelas dinâmicas.
2. **Conferência de notas fiscais sem ordem de compra.** Feita nota a nota: cerca de 1.800 notas por mês em uma única área, com prazo de 7 dias úteis.

## Frente 1 — Conciliação de recebimentos

| Quando | Etapa |
|---|---|
| Jun 2026 | Mapeamento do processo e das regras com o usuário-chave |
| Jul 2026 | POC web no Lovable |
| Set 2026 | Segunda iteração, validada pelo usuário-chave |
| Out 2026 | App desktop com os dados apenas na máquina do usuário; fases 1 a 7 concluídas |

Regras consolidadas: 6 classificações de conciliação, fila de exceções auditada, repasses incrementais e fechamento de competência.

**Por que desktop?** Os dados financeiros eram sensíveis. Em vez de levar a POC web para produção, mantivemos tudo na máquina do usuário.

## Frente 2 — Conferência de notas fiscais

Agente no Copilot Studio com instruções, 4 habilidades, base de conhecimento e roteiro de testes. Está em homologação, dependendo de integração com os sistemas de origem.

## Meu papel

- Mapeei os processos com as áreas e consolidei as regras de negócio.
- Construí a POC e depois o app desktop de conciliação, validando cada iteração com o usuário.
- Construí o agente de conferência no Copilot Studio.

## Aprendizados

- **Protótipo convence mais que slide.** Mostrar a conciliação funcionando encurtou muita discussão.
- **Dados sensíveis definem onde a solução roda.** A arquitetura final veio da restrição de dados, não da ferramenta.
- **Faltou medir a linha de base.** O próximo passo é registrar horas por competência antes e depois.
