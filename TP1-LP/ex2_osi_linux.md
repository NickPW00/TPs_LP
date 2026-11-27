# Exercício 2 — OSI aplicado

## Enunciado

### Introdução

O modelo OSI é útil quando deixa de ser apenas um diagrama e vira uma linguagem operacional: “parece L3”, “isso é L4”, “falha em L7”. Para um engenheiro, isso significa mapear camadas a ferramentas, sinais e evidências concretas no Linux. O desafio não é repetir definições; é traduzir o conceito para verificação prática com comandos e justificar por que aquele comando observa uma determinada camada. Neste exercício, você vai produzir uma tabela operacional OSI→Linux e validar parte dela no seu ambiente. Esse tipo de artefato é o que um time de infraestrutura usa para treinamento, documentação e padronização de diagnóstico.

### Tarefa

- Crie ex2_osi_linux.md.
- Crie uma tabela com colunas: Camada OSI, Conceitos-chave, Comandos Linux, Evidência esperada.
- Preencha da camada 2 a 7 (mínimo 6 linhas).
- Para 3 linhas da tabela:
  - Execute os comandos listados.
  - Registre evidências (trechos/screenshot).
  - Justifique tecnicamente (3–5 linhas) por que aquele comando representa aquela camada.
- Inclua uma seção “Ambiguidade e limites”: liste 3 situações em que o OSI não ajuda diretamente e explique por quê.

---

# Resolução

**Ambiente:** VM Ubuntu (VirtualBox, rede NAT), interface `enp0s3`.

## 1. Tabela OSI → Linux

| Camada OSI | Conceitos-chave | Comandos Linux | Evidência esperada |
|:---|:---|:---|:---|
| **L2 Enlace** | MAC, quadro, ARP/NDP, estado da interface | `ip link`, `ip neigh` | `state UP`, `LOWER_UP`, MAC do gateway `REACHABLE` |
| **L3 Rede** | IP, prefixo, rota, gateway, ICMP | `ip addr`, `ip route get 8.8.8.8`, `ping` | IP/prefixo na interface, rota escolhida, 0% de perda |
| **L4 Transporte** | TCP/UDP, portas, sockets, handshake | `ss -tulpen`, `nc -zv` | Portas em `LISTEN`, `succeeded` |
| **L5 Sessão** | Abertura, manutenção e fim de uma conexão | `ss -tn state established` | Conexões `ESTAB` com IP:porta local e remoto |
| **L6 Apresentação** | Criptografia (TLS), codificação | `openssl s_client -connect example.com:443 -brief` | Versão TLS, cifra, certificado verificado |
| **L7 Aplicação** | HTTP, DNS, SSH, protocolos de serviço | `curl -I`, `getent hosts` | `HTTP/2 200`, nome resolvido em IP |

---

## 2. Validação de 3 linhas

### L3: Rede

**Comandos:** `ip route get 8.8.8.8` e `ping -c 4 8.8.8.8`

![ip route get e ping](image-10.png)

**Evidência:**
- O kernel escolheu `via 10.0.2.2 dev enp0s3 src 10.0.2.15` para chegar a 8.8.8.8.
- O `ping` teve 4/4 respostas, 0% de perda e média de cerca de 4 ms.

**Justificativa:** o `ip route get` consulta a tabela de roteamento e mostra por qual gateway e interface um IP seria enviado. Decidir o caminho entre redes usando endereço IP é a função da camada 3. O `ping` usa ICMP, um protocolo da própria camada de rede, que não usa portas (L4). Por isso os dois comandos observam L3 isoladamente.

### L5: Sessão

**Comandos:** `nc example.com 443`, que abre e mantém uma conexão num terminal, e `ss -tn state established`, rodado em outro terminal.

![nc abrindo a conexão](image-12.png)
![ss mostrando a sessão](image-11.png)

**Evidência:**
- Existe uma conexão ativa de `10.0.2.15:59306` para `172.66.147.243:443`.

**Justificativa:** a camada 5 cuida de abrir, manter e encerrar o "diálogo" entre dois pontos. O `ss -tn state established` lista exatamente as conexões que estão abertas e sendo mantidas naquele momento, com a origem e o destino de cada uma. No Linux esse controle é feito pelo próprio TCP, então este comando é a forma mais próxima de observar o conceito de sessão.

### L6: Apresentação

**Comando:** `openssl s_client -connect example.com:443 -brief`

![openssl s_client](image-13.png)

**Evidência:**
- Protocolo `TLSv1.3`, cifra `TLS_AES_256_GCM_SHA384`.
- Certificado `CN=example.com`, com `Verification: OK`.

**Justificativa:** a camada 6 trata de como os dados são representados, o que inclui criptografia e codificação. O `openssl s_client` faz só o handshake TLS, sem pedir nenhuma página, e mostra a versão, a cifra e o certificado negociados. Isso é o "formato seguro" em que os dados vão trafegar, que é o papel da apresentação, separado do conteúdo da aplicação (L7).

---

## 3. Ambiguidade e limites

1. **ARP: entre L2 e L3.** O ARP usa um endereço IP (L3) para descobrir um MAC (L2). Ele não pertence claramente a nenhuma das duas camadas, então o OSI não diz onde "procurar" uma falha de ARP.
2. **TLS: entre L4 e L7.** Pelo modelo, o TLS seria L6. Na prática ele roda sobre o TCP (L4) e é implementado pela própria aplicação (bibliotecas como OpenSSL). Um erro de certificado aparece como "erro da aplicação", embora seja de outra camada.
3. **VPN e túneis: camadas repetidas.** Uma VPN coloca um pacote IP inteiro (L3) dentro de outro pacote UDP/TCP (L4). A mesma camada aparece duas vezes, e a ordem "de baixo para cima" do OSI deixa de ser linear, o que confunde o diagnóstico.
