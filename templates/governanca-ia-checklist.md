# Checklist de governança para produtos de IA em saúde

Para revisar antes de colocar um agente ou copiloto em produção, e a cada mudança relevante.

## Escopo e limites

- [ ] Está escrito o que a IA faz **e o que ela não faz** (diagnosticar, prescrever, decidir sozinha)
- [ ] Há escalonamento para humano quando há incerteza ou risco
- [ ] O usuário sabe que está falando com uma IA

## Segurança clínica

- [ ] Um responsável clínico validou o conteúdo e os fluxos
- [ ] Existem regras de segurança fora do LLM (por exemplo, um safety gate determinístico)
- [ ] Há auditoria médica periódica de uma amostra de conversas
- [ ] Está definido o que é ajuste de produto e o que é mudança que exige avaliação clínica

## Dados e privacidade

- [ ] Os dados usados têm base legal (LGPD) e finalidade definida
- [ ] Dados sensíveis não saem do ambiente previsto
- [ ] Há rastreio por sessão para auditoria

## Qualidade e custo

- [ ] Existe um conjunto de casos de teste (evals) rodado a cada versão
- [ ] O custo por interação é monitorado, com alerta de variação
- [ ] O modelo pode ser trocado sem redesenhar a solução

## Medição

- [ ] A métrica principal e a linha de base foram registradas antes do lançamento
- [ ] Adoção, qualidade e custo têm painel e dono
- [ ] Há uma data para a decisão de escalar, ajustar ou desligar
