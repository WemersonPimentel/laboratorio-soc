# Evidências — prints do laboratório

Esta pasta guarda os prints que comprovam a construção do laboratório e
as detecções. Adicione os arquivos com os nomes sugeridos abaixo (PNG ou
JPG) e referencie-os no README principal, se quiser.

## Antes de publicar qualquer print

- [ ] Não aparece nenhuma senha (dashboard, VMs, Wi-Fi, e-mail).
- [ ] Não aparece nome de usuário de rede real, nome do computador do
      trabalho, e-mail ou outro dado pessoal.
- [ ] Só aparecem IPs do laboratório (`192.168.56.10`, `.20`, `.30`,
      `.40`) e o endereço local do dashboard (`127.0.0.1:8443`).
- [ ] O horário/data do evento está visível quando for evidência de
      detecção.

## Prints sugeridos

### Construção

| Arquivo | O que mostrar |
|---|---|
| `01-virtualbox-vms.png` | VirtualBox com as 4 VMs criadas (Wazuh Server, Windows Endpoint, Ubuntu Desktop, Kali Linux) |
| `02-wazuh-dashboard-visao-geral.png` | Visão geral do dashboard com os agentes conectados |
| `03-wazuh-api-online.png` | Server APIs mostrando a API Online (v4.14.11) |
| `04-agentes-conectados.png` | Lista de agentes com `ubuntu-desktop` e `windows-endpoint` ativos |

### Testes de detecção — Ubuntu (10/12/2026)

| Arquivo | O que mostrar |
|---|---|
| `05-ubuntu-falhas-sudo.png` | Threat Hunting com as falhas de autenticação do teste de `sudo` |
| `06-ubuntu-usuario-teste-soc.png` | Eventos de criação/exclusão do usuário de teste (regras 5902, 5901, 5903, 5402) |

### Testes de detecção — Windows local (15/12/2026)

| Arquivo | O que mostrar |
|---|---|
| `07-windows-falhas-logon-local.png` | Threat Hunting com os 4 alertas de falha de autenticação do teste local |

### Simulação 01 — Kali → Windows via SMB (16/12/2026)

| Arquivo | O que mostrar |
|---|---|
| `08-kali-nmap-445-aberta.png` | `nmap` no Kali mostrando a porta 445 aberta (microsoft-ds) no Windows |
| `09-kali-smbclient-5-falhas.png` | Terminal do Kali com as 5 tentativas e os 5 `NT_STATUS_LOGON_FAILURE` |
| `10-wazuh-alertas-simulacao-01.png` | Threat Hunting com os 5 alertas "Logon Failure" (regra 60122) de 16/12 às 11:23 |
| `11-wazuh-alerta-expandido-origem-kali.png` | Alerta expandido mostrando `ipAddress 192.168.56.40`, workstation `KALI` e `logonType 3` |

## Como adicionar

1. Salve os prints nesta pasta com os nomes acima.
2. Confira a lista de verificação no topo deste arquivo.
3. (Opcional) Referencie as imagens no `README.md` principal, por
   exemplo na seção "Testes de detecção".
