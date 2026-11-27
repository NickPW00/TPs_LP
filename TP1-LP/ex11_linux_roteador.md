# Exercício 11 — Linux como roteador

## Enunciado

### Introdução

Um host Linux pode atuar como roteador em laboratórios, redes internas e cenários de borda, mas isso exige configuração correta e consciência de risco. O primeiro passo é o encaminhamento IP (forwarding), que permite que pacotes atravessem o host entre interfaces. No entanto, habilitar forwarding não resolve tudo: ainda é necessário roteamento coerente, controles e políticas de segurança. Em ambientes reais, habilitar forwarding sem controle pode transformar um servidor em ponto de passagem indevido, ampliando superfície de ataque e criando caminhos não documentados. Neste exercício, você vai verificar, habilitar temporariamente e reverter o forwarding IPv4, documentando evidências e explicando o que isso faz (e não faz).

### Tarefa

- Crie ex11_linux_roteador.md.
- Verifique o estado atual de net.ipv4.ip_forward (via sysctl ou /proc). Registre evidência.
- Habilite temporariamente o forwarding IPv4 e prove a alteração.
- Explique tecnicamente:
  - O que ip_forward=1 permite.
  - O que ainda faltaria para “virar roteador” entre duas redes em cenário real.
- Revertendo: desabilite forwarding e prove evidência da reversão.
- Liste 3 riscos de segurança de manter forwarding habilitado sem política.

---

# Resolução

## 1. Verifique o estado atual de net.ipv4.ip_forward (via sysctl ou /proc). Registre evidência.

_(a preencher)_

## 2. Habilite temporariamente o forwarding IPv4 e prove a alteração.

_(a preencher)_

## 3. Explique tecnicamente

_(a preencher)_

## 4. Revertendo: desabilite forwarding e prove evidência da reversão.

_(a preencher)_

## 5. Liste 3 riscos de segurança de manter forwarding habilitado sem política.

_(a preencher)_
