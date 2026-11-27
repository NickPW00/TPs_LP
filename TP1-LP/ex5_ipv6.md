# Exercício 5 — Configuração IPv6

## Enunciado

### Introdução

No Linux, IPv6 envolve múltiplos endereços por interface, escopos (link-local, global), rotas específicas e regras de seleção que impactam conectividade e preferências de aplicações. Um erro comum é assumir que “tem IPv6” apenas porque existe um endereço fe80::. Outro erro comum é confundir conectividade IPv6 local com conectividade global. Em ambientes corporativos, IPv6 pode estar parcialmente configurado por RA, mas sem caminho válido para fora. Neste exercício, você vai inspecionar a configuração IPv6 do seu host, classificá-la e explicar implicações práticas. O resultado esperado é um relatório técnico com evidências e conclusões verificáveis.

### Tarefa

- Crie ex5_ipv6.md.
- Execute e registre: ip -6 addr show e ip -6 route show.
- Classifique os endereços IPv6 por interface: link-local vs global/ULA.
- Verifique se há rota default IPv6 e explique o impacto de existir/não existir.
- Compare duas interfaces (se existirem, por exemplo, a principal e uma virtual como Docker):
  - Liste endereços IPv6 de ambas.
  - Explique por que podem diferir.
- Conclua com “3 causas prováveis” para ter IPv6 link-local, mas não ter conectividade IPv6 global.

---

# Resolução

## 1. Execute e registre: ip -6 addr show e ip -6 route show.

![ip -6 addr show e ip -6 route show](image-19.png)

## 2. Classifique os endereços IPv6 por interface: link-local vs global/ULA.

| Interface | Endereço | Classificação |
|:---|:---|:---|
| `lo` | `::1/128` | Loopback (só a própria máquina) |
| `enp0s3` | `fe80::a00:27ff:fe26:1a21/64` | Link-local (só o enlace local) |
| `enp0s3` | `fd17:625c:f037:2:a00:27ff:fe26:1a21/64` | ULA (rede privada) |

- Obs.: o `fd17::` é apenas ULA. Não há endereço global (`2xxx`) na minha máquina.
- O Linux mostra o ULA como `scope global`, mas o prefixo `fd` indica que ele é privado.

## 3. Verifique se há rota default IPv6 e explique o impacto de existir/não existir.

**Existe rota default IPv6:** `default via fe80::2 dev enp0s3 proto ra`, recebida do roteador via RA.

- **Se existe** (meu caso):
  - O tráfego IPv6 para fora da rede é enviado ao roteador (`fe80::2`).
  - Com IPv6 global, haveria conectividade IPv6 completa com a internet.
  - Com **apenas ULA** (meu caso), a rota existe mas o pacote não chega. As aplicações tentam IPv6, falham e caem para IPv4 (o `Connection refused` do `curl -v` no Ex. 1).
- **Se não existisse:**
  - O erro seria imediato (`Network is unreachable`) e as aplicações iriam direto para IPv4.
  - O host não alcançaria destinos que só têm IPv6.
  - A comunicação IPv6 na rede local continuaria funcionando (`fe80`, ULA da mesma rede).

## 4. Compare duas interfaces (se existirem, por exemplo, a principal e uma virtual como Docker)

**Sem container rodando:** a `docker0` fica `DOWN` (`NO-CARRIER`).

![docker0 sem container](image-18.png)

**Com um container rodando:** a `docker0` sobe (`UP`), e aparece a `veth`, que liga o container à bridge.

![docker0 com container](image-20.png)

| Interface | Endereços IPv6 |
|:---|:---|
| `enp0s3` (principal) | `fe80::a00:27ff:fe26:1a21/64` (link-local) e `fd17:625c:f037:2:a00:27ff:fe26:1a21/64` (ULA) |
| `docker0` (virtual) | Apenas `fe80::dc15:48ff:fef9:638f/64` (link-local) |

**Por que diferem:**
- A `enp0s3` está ligada à rede NAT do VirtualBox, onde **há um roteador enviando RA**. É dele que vêm o prefixo `fd17::/64` e a rota default.
- A `docker0` é uma bridge virtual criada pelo Docker. **Nenhum roteador envia RA nela**, e o IPv6 do Docker vem **desligado por padrão**. Por isso ela só tem o link-local, que o kernel cria sozinho (`proto kernel_ll`).

## 5. Conclua com “3 causas prováveis” para ter IPv6 link-local, mas não ter conectividade IPv6 global.

1. **A rede não anuncia prefixo global:** o roteador não envia RA, ou envia só prefixo ULA. É o meu caso: o NAT do VirtualBox anuncia apenas `fd17::/64`.
2. **O provedor ou a rede não oferece IPv6:** sem IPv6 no provedor ou na rede corporativa, nenhum prefixo global chega até o host.
3. **IPv6 bloqueado ou desativado na configuração:** um firewall bloqueando ICMPv6 (que transporta o RA), a autoconfiguração desligada no host, ou o serviço (como o Docker) sem IPv6 habilitado.
