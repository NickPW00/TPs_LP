# Exercício 7 — Rotas manuais

## Enunciado

### Introdução

Alterar rotas manualmente é útil para diagnóstico e para cenários de migração e contingência, mas é uma operação de risco: uma rota errada pode derrubar acesso remoto e interromper dependências. Por isso, o procedimento profissional exige: observar o estado atual, aplicar mudança mínima, registrar evidência, validar impacto e remover/reverter. Neste exercício, você vai criar e remover uma rota manual de forma controlada, documentando cada passo e incluindo um plano de rollback. O foco é demonstrar que você sabe operar o host com segurança, evitando alterações amplas e justificando o prefixo escolhido.

### Tarefa

- Crie ex7_rotas_manuais.md.
- Registre estado inicial: ip route (evidência).
- Adicione uma rota manual mínima (preferencialmente /32 para IPv4) para um IP escolhido por você, usando gateway/interface coerentes com seu ambiente.
- Prove a presença da rota com ip route e descreva o que mudou.
- Justifique tecnicamente: por que usar /32 (ou por que não) e quais riscos de um prefixo maior.
- Remova a rota e prove que foi removida.
- Escreva um “Plano de rollback” de 3 passos para o caso de perder conectividade após alteração de rota.

---

# Resolução

## 1. Registre estado inicial: ip route (evidência).

_(a preencher)_

## 2. Adicione uma rota manual mínima (preferencialmente /32 para IPv4) para um IP escolhido por você, usando gateway/interface coerentes com seu ambiente.

_(a preencher)_

## 3. Prove a presença da rota com ip route e descreva o que mudou.

_(a preencher)_

## 4. Justifique tecnicamente: por que usar /32 (ou por que não) e quais riscos de um prefixo maior.

_(a preencher)_

## 5. Remova a rota e prove que foi removida.

_(a preencher)_

## 6. Escreva um “Plano de rollback” de 3 passos para o caso de perder conectividade após alteração de rota.

_(a preencher)_
