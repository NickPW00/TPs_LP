# Exercício 3 — IPv4 vs IPv6: inventário e prontidão operacional

## Enunciado

### Introdução

A coexistência IPv4/IPv6 é fonte recorrente de incidentes: um sistema pode resolver AAAA e tentar IPv6, mas não ter rota default IPv6; ou pode ter IPv6 link-local e aparentar “ter IPv6”, sem conectividade global. Em operação real, isso gera falhas difíceis: funciona em um host, falha em outro; funciona no navegador, falha no client; falha apenas em certos destinos. Por isso, o engenheiro precisa saber inspecionar endereços, escopos, rotas e evidenciar a prontidão de ambos os protocolos. Neste exercício, você vai construir um inventário de IPv4 e IPv6 do seu sistema e concluir, com evidências, se ele está pronto para operar com conectividade IPv6 além do link-local.

### Tarefa

- Crie ex3_ipv4_ipv6.md.
- Execute e registre:
  - ip -4 addr e ip -6 addr
  - ip -4 route e ip -6 route
- Responda com base nas evidências:
  - Qual é o IPv4 principal e seu prefixo?
  - Existe IPv6 fe80::/10? Em qual interface?
  - Existe IPv6 global/ULA? Qual prefixo?
  - Existe rota default IPv4? E IPv6?
- Escolha um domínio público (ex.: example.com) e registre getent ahosts example.com.
- Conclua: “Meu host está operacionalmente pronto para IPv6?” — Responda com 3 evidências objetivas.

---

# Resolução

**Ambiente:** VM Ubuntu (VirtualBox, rede NAT), interface `enp0s3`.

## 1. Execute e registre

![ip -4 addr e ip -6 addr](image-15.png)
![ip -4 route e ip -6 route](image-16.png)

## 2. Responda com base nas evidências

**Qual é o IPv4 principal e seu prefixo?**
- `10.0.2.15/24` na `enp0s3`. O `127.0.0.1` do `lo` é loopback e não conta.

**Existe IPv6 fe80::/10? Em qual interface?**
- Sim: `fe80::a00:27ff:fe26:1a21/64` na `enp0s3`.

**Existe IPv6 global/ULA? Qual prefixo?**
- Existe apenas **ULA** (não há global): prefixo `fd17:625c:f037:2::/64`.

**Existe rota default IPv4? E IPv6?**
- IPv4: sim, `default via 10.0.2.2`, recebida via DHCP.
- IPv6: sim, `default via fe80::2`, recebida via RA.

## 3. getent ahosts example.com

![getent ahosts example.com](image-14.png)

- O nome tem 2 endereços IPv4 e 2 IPv6 **globais** (`2606:4700:...`), então o destino suporta IPv6.
- O sistema listou o **IPv4 primeiro**.

## 4. Conclusão: “Meu host está operacionalmente pronto para IPv6?”

**Não. O host tem IPv6 apenas local e privado, sem conectividade global.**

- **Evidência 1:** não há IPv6 global. O host tem apenas ULA `fd17::/64`, que não é roteável na internet. Ter rota default IPv6 não basta sem um endereço global.
- **Evidência 2:** o destino tem IPv6 global (`2606:...`), mas o sistema ordenou o IPv4 primeiro, porque o único IPv6 do host é ULA e não alcança endereços globais.
- **Evidência 3:** na prática, o `curl -v https://example.com` tentou IPv6 e recebeu `Connection refused`, conectando depois por IPv4 (ver Ex. 1, image-8).
