# Exercício 1 — Runbook por camadas: Internet no Linux

## Enunciado

### Introdução

Em ambientes profissionais, problemas de conectividade raramente são “um comando falhou”. Normalmente, o sintoma aparece em um ponto (por exemplo, uma aplicação não conecta), mas a causa está em outro (por exemplo, rota default ausente). Por isso, engenheiros experientes organizam o diagnóstico por camadas: enlace, rede, transporte e aplicação. Esse método transforma troubleshooting em procedimento repetível, reduzindo tempo de indisponibilidade e evitando “tentativas aleatórias”. Neste exercício, você vai construir um runbook real, baseado em comandos de Linux, que mapeia cada camada para evidências objetivas (saídas de comandos) e conclusões técnicas. O objetivo é demonstrar que você consegue analisar conectividade como um profissional: identificar onde está o problema, justificar por que investiga certos pontos e registrar tudo de forma verificável.

### Tarefa

- Crie um arquivo ex1_runbook_camadas.md.
- Crie as seções: Enlace, Rede (IP), Transporte (TCP/UDP), Resolução (DNS/hosts), Aplicação.
- Para cada seção, execute e registre pelo menos 2 comandos apropriados (ex.: ip link, ip addr, ip route, ss -tulpen, getent hosts, etc.).
- Para cada comando registrado:
  - Inclua o comando literal.
  - Inclua um trecho/screenshot da saída.
  - Escreva uma conclusão objetiva (“evidência indica X”).
- Finalize com uma seção “Hipótese e verificação”: descreva 2 hipóteses comuns de falha (uma de camada baixa e uma de camada alta) e quais evidências do seu runbook confirmam/refutam cada hipótese.

---

# Resolução

**Ambiente:** VM Ubuntu (VirtualBox, rede NAT), interface `enp0s3`.
**Método:** de baixo para cima (bottom-up). Cada camada depende da anterior.

---

## 1. Enlace (L2)

### `ip link`
![ip link e ip neigh](image-1.png)

- `enp0s3` está com `UP` e `LOWER_UP`, e o MAC é `08:00:27:26:1a:21`.
- **Evidência indica:** interface ativa e com link físico, ou seja, o enlace funciona.

### `ip neigh`
*(mesmo print acima)*

- O gateway `10.0.2.2` aparece como `REACHABLE`, com o MAC aprendido via ARP.
- O roteador IPv6 `fe80::2` também é conhecido, via NDP.
- **Evidência indica:** o host se comunica em L2 com o gateway.

---

## 2. Rede (IP)

### `ip addr`
![ip addr e ip route](image-2.png)

- IPv4 `10.0.2.15/24`, marcado como `dynamic` (veio por DHCP).
- IPv6 ULA `fd17:625c:f037:2::/64` e link-local `fe80::…`.
- **Evidência indica:** a interface tem endereçamento IPv4 e IPv6 válido.

### `ip route`
*(mesmo print acima)*

- `default via 10.0.2.2 dev enp0s3 proto dhcp metric 100` é a rota default.
- `10.0.2.0/24 dev enp0s3 proto kernel` é a rota conectada (a LAN).
- **Evidência indica:** existe caminho para fora da LAN, pelo gateway 10.0.2.2.

### `ping -c 4 10.0.2.2` e `ping -c 4 8.8.8.8`
![ping](image.png)

- Gateway: 4/4 respostas, 0% de perda, cerca de 0,8 ms.
- 8.8.8.8: 4/4 respostas, cerca de 2,6 ms.
- **Evidência indica:** o host chega ao gateway e à internet por IP, sem depender de DNS.

---

## 3. Transporte (TCP/UDP)

### `sudo ss -tulpen`
![ss -tulpen](image-3.png)

- TCP em escuta só em loopback: `127.0.0.53:53` e `127.0.0.54:53` (systemd-resolved) e `127.0.0.1:631` (cups).
- UDP em `0.0.0.0:5353` (avahi/mDNS).
- **Evidência indica:** nenhum serviço TCP está exposto para fora do host.

### `nc -zv example.com 443`
![nc](image-4.png)

- `Connection to example.com (104.20.23.154) 443 port [tcp/https] succeeded!`
- **Evidência indica:** o handshake TCP com um servidor externo na porta 443 funciona.

---

## 4. Resolução (DNS/hosts)

### `getent hosts example.com`
![getent](image-5.png)

- Retornou 2 endereços IPv6 (`2606:4700:10::…`).
- **Evidência indica:** o sistema resolve nomes pelo mesmo caminho que as aplicações usam.

### `resolvectl status`
![resolvectl](image-6.png)

- `resolv.conf mode: stub`: as consultas passam pelo systemd-resolved.
- Servidor DNS atual: `172.25.80.34`, recebido da rede.
- **Evidência indica:** há servidores DNS configurados e ativos na interface.

---

## 5. Aplicação (HTTP)

### `curl -I https://example.com`
![curl -I](image-7.png)

- `HTTP/2 200`, servido pela Cloudflare.
- **Evidência indica:** o serviço web responde normalmente.

### `curl -v https://example.com`
![curl -v parte 1](image-8.png)
![curl -v parte 2](image-9.png)

- A saída mostra cada etapa: o nome resolve, a tentativa em IPv6 é **recusada**, o curl conecta por IPv4 (`172.66.147.243:443`), o TLS 1.3 é validado e a resposta é `HTTP/2 200`.
- **Evidência indica:** toda a pilha, de L2 a L7, funciona por IPv4. O IPv6 não tem saída externa.

---

## Hipótese e verificação

### H1 — Camada baixa: "o host não tem rota default e não sai da LAN"
- `ip route` mostra `default via 10.0.2.2`.
- `ping 8.8.8.8` teve 0% de perda.
- **Refutada.**

### H2 — Camada alta: "o DNS não funciona, então os nomes não resolvem"
- `getent hosts` retornou IPs.
- `resolvectl` mostra servidores DNS ativos.
- `nc` e `curl` funcionaram usando o **nome** `example.com`.
- **Refutada.**

**Achado extra:** o `curl -v` tentou IPv6 primeiro e recebeu `Connection refused`, depois caiu para IPv4. O host tem IPv6 (ULA), mas sem conectividade global. Isso não gera falha visível porque a aplicação usa IPv4 como fallback.
