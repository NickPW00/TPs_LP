# Exercício 6 — DNS e hosts

## Enunciado

### Introdução

Falhas de resolução de nomes produzem sintomas que parecem “a rede caiu”: serviços não conectam, repositórios falham, endpoints não resolvem. Um engenheiro deve saber separar conectividade IP de resolução de nomes, entender a ordem de resolução e aplicar uma correção controlada, reversível e bem documentada. Em Linux, /etc/hosts pode ser usado como override local, mas tem riscos operacionais quando vira solução permanente. Neste exercício, você vai inspecionar o estado atual de resolução, aplicar um override via hosts e comprovar, com evidência, que a resolução mudou. Depois, você vai reverter e discutir riscos. O objetivo é demonstrar domínio prático e responsabilidade operacional.

### Tarefa

- Crie ex6_dns_hosts.md.
- Registre evidências relevantes de:
  - /etc/hosts (apenas linhas úteis)
  - Configuração do resolvedor (/etc/resolv.conf ou mecanismo equivalente do seu sistema)
- Crie um nome fictício (ex.: servico-interno.local) e:
  - Adicione no /etc/hosts apontando para 127.0.0.1.
  - Prove que resolve com getent hosts servico-interno.local.
- Remova a entrada e prove que não resolve mais.
- Explique (5–8 linhas): diferença prática entre resolver por /etc/hosts e por DNS.
- Liste 2 riscos de usar /etc/hosts como solução permanente em produção.

---

# Resolução

## 1. Registre evidências relevantes de

_(a preencher)_

## 2. Remova a entrada e prove que não resolve mais.

_(a preencher)_

## 3. Explique (5–8 linhas): diferença prática entre resolver por /etc/hosts e por DNS.

_(a preencher)_

## 4. Liste 2 riscos de usar /etc/hosts como solução permanente em produção.

_(a preencher)_
