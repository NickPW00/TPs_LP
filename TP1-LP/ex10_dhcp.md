# Exercício 10 — DHCP

## Enunciado

### Introdução

DHCP entrega mais do que IP: ele pode entregar gateway, DNS, domínio de busca e tempos de lease. Quando algo falha, o host pode ficar com IP válido, mas sem rota default, ou com DNS incorreto, criando sintomas confusos. Para um engenheiro, “minha máquina tem IP” não é evidência suficiente; é necessário localizar os parâmetros concedidos e inferir o impacto de falhas típicas. Neste exercício, você vai identificar se sua interface usa DHCP, localizar evidências de lease e extrair parâmetros relevantes. Depois, você vai descrever cenários de falha e seus sintomas esperados, como faria em diagnóstico profissional.

### Tarefa

- Crie ex10_dhcp.md.
- Identifique se a interface ativa usa DHCP (registre comando e evidência).
- Localize evidências do lease DHCP no sistema (arquivos de lease e/ou logs do gerenciador de rede em uso).
- Extraia e registre, quando disponível: IP concedido, gateway, DNS, tempo de lease/renovação.
- Explique tecnicamente (com sintomas esperados):
  - DHCP entrega DNS vazio ou incorreto.
  - DHCP não entrega gateway.
  - Lease expira e não renova.
- Proponha 2 ações de contingência (descritas, sem executar) para manter operação sem DHCP.

---

# Resolução

## 1. Identifique se a interface ativa usa DHCP (registre comando e evidência).

_(a preencher)_

## 2. Localize evidências do lease DHCP no sistema (arquivos de lease e/ou logs do gerenciador de rede em uso).

_(a preencher)_

## 3. Extraia e registre, quando disponível: IP concedido, gateway, DNS, tempo de lease/renovação.

_(a preencher)_

## 4. Explique tecnicamente (com sintomas esperados)

_(a preencher)_

## 5. Proponha 2 ações de contingência (descritas, sem executar) para manter operação sem DHCP.

_(a preencher)_
