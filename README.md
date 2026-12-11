# NOC Homelab — Arquitetura de Rede Segmentada & Observabilidade

![RouterOS](https://img.shields.io/badge/Borda-MikroTik%20RouterOS%207-2EA44F)
![Server](https://img.shields.io/badge/Servidor%20NOC-Ubuntu%20Server%20LTS-0A66C2)
![Containers](https://img.shields.io/badge/Orquestra%C3%A7%C3%A3o-Docker%20Compose-2496ED)
![Status](https://img.shields.io/badge/Est%C3%A1gio-Borda%20Pronta%20%7C%20NOC%20em%20Implanta%C3%A7%C3%A3o-blue)

Projeto de laboratório de engenharia de redes e operações (NOC) construído com padrões corporativos de segmentação L2/L3, isolamento de gerência (Out-of-Band), controle de banda (QoS) e stack completa de observabilidade, automação de backups e documentação de infraestrutura (IPAM/DCIM).

> **Estado Atual do Projeto:** A camada de borda (**MikroTik RB750Gr3**) está configurada e operacional. O servidor NOC (notebook dedicado com **SSD SATA de 120 GB** e **HD SATA de 640 GB via Caddy**) encontra-se com **Ubuntu Server LTS instalado e atualizado**, pronto para o particionamento de armazenamento, hardening e deploy dos containers. O ponto de acesso **TP-Link** permanece desligado e será ativado junto com sua controladora.

---

## 🎯 Objetivos de Engenharia

- **Segmentação L2/L3 & Segurança:** Isolamento rigoroso entre rede de gerência/servidores (`VLAN 10`), rede interna confiável (`VLAN 20`) e rede de visitantes (`VLAN 30`), com política de firewall stateful (*Default Deny*).
- **Acesso de Contingência (Resgate Local):** Interface física dedicada fora da *bridge* principal (`ether5` — `192.168.88.0/24`) para acesso administrativo emergencial independente da configuração de VLANs.
- **Observabilidade Ponta a Ponta:** Monitoramento ativo/passivo via SNMP e agentes (Zabbix), painéis operacionais (Grafana), centralização de Syslog em tempo real (Loki/Promtail) e checagem de disponibilidade (Uptime Kuma).
- **Automação & Documentação (SoT):** Backup versionado em Git das configurações de rede (Oxidized) e inventário centralizado de IPAM/DCIM (NetBox).
- **Segregação de Armazenamento:** Separação física entre SSD (sistema operacional, Docker e bancos de dados) e HD mecânico (retenção de logs históricos e backups).

---

## 🗺️ Topologia Física & Lógica (RB750Gr3)

```text
                        [ Internet / WAN ]
                                |
                             [ether1]
                    +-----------------------+
                    |  MikroTik RB750Gr3    |  [CONCLUÍDO]
                    |  (RouterOS 7 / FW)    |
                    +-----------------------+
                      |       |       |       |
                   [ether2] [ether3] [ether4] [ether5]
                      |       |       |       |
        +-------------+       |       |       +--> [ Porta de Resgate ]
        |                     |       |            (Fora da bridge /
   [Trunk p/ Rádio]           |       |             192.168.88.0/24)
   - VLAN 10 (tagged)         |       |
   - VLANs 20 e 30            |       |
     (untagged / multi-SSID)|       |
   - Gerência via DHCP        |       |
        |                     |       |
        v                     v       v
  [ TP-Link ]            [ VLAN 20 ] [ VLAN 10 ]
  (Desligado - aguarda   (Casa /     (Gerência /
   controladora)          LAN)        Servidor NOC)
                                         |
                                         v
                                 [ Servidor NOC ]
                                 (Ubuntu Server LTS)
                                 SSD 120GB + HDD 640GB
                                 [SO Atualizado]
```

---

## 🔌 Mapa de Portas da RB750Gr3 & Plano de Redes

| Porta / Rede | Função / VLAN | Sub-rede | Detalhes Operacionais |
| :--- | :--- | :--- | :--- |
| **`ether1`** | **WAN (Link)** | Link do provedor | Entrada principal da internet na borda (`DHCP Client` / `NAT`) |
| **`ether2`** | **Trunk (Rádio Wi-Fi)** | VLAN 10, 20 e 30 | Envia as 3 VLANs para o rádio (VLAN 10 com tag; demais sem tag); rádio obtém IP de gerência via DHCP e utiliza VLANs 20 e 30 para multi-SSID |
| **`ether3`** | **VLAN 20 (`VLAN20_CASA`)** | `192.168.20.0/24` | Porta de acesso para a rede de casa e estações internas |
| **`ether4`** | **VLAN 10 (`VLAN10_MGMT`)** | `192.168.10.0/24` | Porta de acesso para a rede de gerência e conexão direta do Servidor NOC |
| **`ether5`** | **Porta de Resgate** | `192.168.88.0/24` | Interface fora da *bridge* principal para administração local de contingência |
| **VLAN 30** | **`VLAN30_VISITANTES`** | `192.168.30.0/24` | Rede Wi-Fi de visitantes isolada (sem acesso às VLANs 10 e 20) com controle de banda (`50M/50M`) |

---

## 🖥️ Inventário de Hardware

| Camada | Equipamento | Especificação / Papel | Status |
| :--- | :--- | :--- | :--- |
| **Roteamento / Borda** | **MikroTik RB750Gr3 (hEX)** | RouterOS 7 — Gateway inter-VLAN, Firewall, DHCP Server, QoS e Syslog | **Concluído** |
| **Servidor NOC** | **Notebook Dedicado** | Host Linux (**Ubuntu Server LTS**) para orquestração de containers Docker | **SO Instalado e Atualizado** |
| **Storage Primário** | **SSD SATA 120 GB** | Sistema operacional, Docker Engine e volumes de bancos de dados (PostgreSQL/MariaDB) | **Operacional** |
| **Storage Secundário** | **HD SATA 640 GB (Caddy)** | Armazenamento dedicado para logs históricos (Loki), dumps de banco e backups (Oxidized) | **Operacional** |
| **Acesso Sem Fio** | **Ponto de Acesso TP-Link** | Wi-Fi corporativo Multi-SSID mapeado nas VLANs 10, 20 e 30 | **Desligado (aguarda controladora)** |

---

## 🧰 Stack Planejada no Servidor NOC (Docker)

- **Observabilidade & Logs:**
  - **Zabbix:** Monitoramento ativo/passivo via SNMPv2/v3, LLD e alertas da RB750Gr3 e do host Linux.
  - **Grafana:** Consolidação visual de métricas de rede, saúde do servidor e logs.
  - **Loki + Promtail:** Centralização de Syslog remoto enviado pela RB750Gr3 e logs do sistema.
  - **Uptime Kuma:** Monitoramento contínuo de disponibilidade de serviços internos e externos.
- **Automação, Documentação & Rede:**
  - **NetBox:** Fonte única da verdade (SoT) para documentação IPAM (IPs/VLANs) e DCIM (ativos/portas).
  - **Controladora TP-Link:** Gerenciamento centralizado do ponto de acesso Wi-Fi e perfis multi-SSID.
  - **Pi-hole:** Servidor DNS local com filtragem de tráfego e estatísticas de consultas.
  

---

## 📁 Estrutura do Repositório

```text
noc-homelab/
├── README.md                              # Visão geral, topologia, mapa de portas e status
├── CHANGELOG.md                           # Histórico cronológico das implementações (a criar)
├── docs/
│   ├── 01-arquitetura-e-ipam.md           # Detalhamento técnico completo e matriz de firewall
│   ├── 02-borda-mikrotik.md               # Baseline e validação da RB750Gr3
│   ├── 03-servidor-ubuntu-hardening.md    # Montagem do HD 640GB, UFW, SSH e Docker
│   └── 04-stacks-noc-docker.md            # Guia de implantação dos serviços em containers
├── mikrotik/                              # Scripts sanitizados do RouterOS 7
└── docker/                                # Arquivos docker-compose divididos por função
```

---

## 🚀 Progresso da Implantação

- [x] **Fase 1 — Arquitetura & Planejamento:** Definição de topologia, plano de VLANs e matriz de segurança.
- [x] **Fase 2 — Borda & Roteamento (MikroTik RB750Gr3):** Configuração das portas `ether1` a `ether5`, VLANs 10/20/30, firewall stateful, QoS (`50M/50M`) e Syslog.
- [x] **Fase 3 — Provisionamento Base do Servidor NOC:** Instalação limpa do **Ubuntu Server LTS** no SSD de 120 GB e atualização integral de pacotes.
- [ ] **Fase 4 — Storage & Hardening Linux:** Particionamento/montagem do HD de 640 GB (Caddy), firewall `UFW`, hardening SSH e instalação do Docker Engine + Compose.
- [ ] **Fase 5 — Stack de Observabilidade:** Deploy do Zabbix, Grafana, Loki/Promtail e Uptime Kuma.
- [ ] **Fase 6 — Gestão, Automação & Wi-Fi:** Deploy do NetBox, Oxidized, Pi-hole, WireGuard e ativação do TP-Link junto com sua controladora.
