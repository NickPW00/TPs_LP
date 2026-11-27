# Exercício 9 — Portas TCP

## Enunciado

### Introdução

Serviços de rede existem em portas, e escolher uma porta é uma decisão técnica: portas privilegiadas exigem permissões, portas comuns podem colidir com serviços existentes, e portas expostas em interfaces erradas aumentam superfície de ataque. Em produção, boa parte de incidentes de “não conecta” vem de bind incorreto, porta ocupada ou serviço escutando apenas em localhost. Neste exercício, você vai mapear portas em escuta no seu sistema, selecionar uma porta alta adequada para um serviço hipotético, demonstrar como detectar conflito e justificar escolhas. O objetivo é evidenciar domínio prático de transporte (TCP) por inspeção de sockets.

### Tarefa

- Crie ex9_portas_tcp.md.
- Liste portas TCP em escuta com comando apropriado (ex.: ss -tulpen filtrando TCP). Registre evidência.
- Escolha:
  - Uma porta “comum” (22, 80, 443, etc.) e identifique se está em uso e por qual processo.
  - Uma porta alta (50000–60000) para um serviço novo, justificando a escolha.
- Demonstre um conflito:
  - Inicie um processo simples que ocupe a porta alta (utilitário do próprio sistema).
  - Prove que a porta ficou ocupada (e por qual PID/processo).
  - Encerre o processo e prove liberação.
- Explique: risco de escutar em 0.0.0.0 vs 127.0.0.1 (5–8 linhas).

---

# Resolução

## 1. Liste portas TCP em escuta com comando apropriado (ex.: ss -tulpen filtrando TCP). Registre evidência.

_(a preencher)_

## 2. Escolha

_(a preencher)_

## 3. Demonstre um conflito

_(a preencher)_

## 4. Explique: risco de escutar em 0.0.0.0 vs 127.0.0.1 (5–8 linhas).

_(a preencher)_
