# Exercício 4 — Routing table com ip route

## Enunciado

### Introdução

A tabela de rotas define para onde os pacotes vão. Em produção, muitos problemas “parecem DNS” ou “parecem firewall”, mas são rota default ausente, rota mais específica errada ou métrica priorizando caminho incorreto. Ler ip route de forma profissional significa entender: rota default, rotas conectadas, precedência por especificidade e o impacto de métricas. Isso é essencial para manter a estabilidade, especialmente em hosts com múltiplas interfaces (Wi-Fi, Ethernet, VPN, Docker). Neste exercício, você vai interpretar a sua routing table e simular decisões do kernel para destinos diferentes. O foco é evidenciar domínio de roteamento de host.

### Tarefa

- Crie ex4_ip_route.md.
- Execute ip route e registre evidências.
- Identifique e descreva:
  - A rota default (gateway, interface, métrica).
  - Duas rotas conectadas (prefixo e interface).
- Simule decisões: escolha 3 destinos (um local, um público, um “fora da sua LAN”). Para cada destino:
  - Indique qual entrada da tabela “vence”.
  - Justifique por especificidade/métrica/default.
- Finalize com uma seção “Riscos”: 3 consequências técnicas de uma rota default incorreta.

---

# Resolução

## 1. Execute ip route e registre evidências.

![ip route](image-17.png)

## 2. Identifique e descreva

**Rota default**
- Gateway: `10.0.2.2`
- Interface: `enp0s3`
- Métrica: `100` (recebida via DHCP)

**Rotas conectadas**
- `10.0.2.0/24` na `enp0s3` (IPv4, `proto kernel`)

## 3. Simule decisões: escolha 3 destinos (um local, um público, um “fora da sua LAN”). Para cada destino

- Local (10.0.2.50): vence 10.0.2.0/24, por ser mais específica que a default.
- Público (8.8.8.8): vence a default, via 10.0.2.2. Nenhuma rota específica combina.
- Fora da LAN (192.168.1.10): vence a default, via 10.0.2.2. Não pertence a 10.0.2.0/24

## 4. Finalize com uma seção “Riscos”: 3 consequências técnicas de uma rota default incorreta.

1. **Perda de saída para fora da LAN:** a rede local continua funcionando, porque usa a rota conectada, mas internet, APIs e repositórios ficam inacessíveis. O `ping` ao gateway funciona e o `ping 8.8.8.8` falha.
2. **Perda de acesso remoto (lockout):** as respostas do SSH voltam pela rota errada e a sessão cai. Num servidor remoto, o acesso só volta pelo console.
3. **Tráfego pelo caminho errado:** se a default apontar para outra interface (por exemplo, o Wi-Fi em vez da VPN), os dados saem sem criptografia e contornam o firewall. A internet continua funcionando, então o problema passa despercebido.
