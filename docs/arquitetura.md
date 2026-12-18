# Arquitetura do laboratório

## Visão geral

Quatro máquinas virtuais no VirtualBox, isoladas numa rede interna chamada
`soc-lab`. Cada VM tem dois adaptadores:

- **Adaptador 1 — NAT:** saída para a internet (atualizações, downloads) e,
  no caso do Wazuh Server, redirecionamentos de porta para o anfitrião
  (dashboard em `https://127.0.0.1:8443`, SSH na porta 2222).
- **Adaptador 2 — Rede interna `soc-lab`:** onde acontece o tráfego do
  laboratório (agentes falando com o manager e simulações do Kali).
  Essa rede não enxerga a rede real do computador.

## Máquinas

### Wazuh Server — 192.168.56.10

- Ubuntu Server 26.04.1, usuário local, OpenSSH, sem snaps.
- Wazuh 4.14.11: manager, indexer, Filebeat e dashboard na mesma VM
  (instalação "all-in-one", adequada para laboratório).
- Disco de 50 GB, volume `/` expandido de ~24 GB para 48 GB (LVM) antes
  de instalar o Wazuh.
- IP fixo `192.168.56.10/24` no adaptador interno via netplan;
  NAT com `10.0.2.15/24`.
- RAM de operação: **3072 MB**. Abaixo disso o indexer usa swap e tudo
  fica lento; o dashboard precisou ainda de timeout de API de 60000 ms.
- Dashboard: `https://127.0.0.1:8443` no navegador do anfitrião
  (porta 443 da VM redirecionada via NAT). SSH: porta 2222 do anfitrião.

### Windows Endpoint — 192.168.56.20

- Windows 11 Enterprise (versão de avaliação), conta local, sem conta
  Microsoft. Instalação manual, com TPM 2.0, EFI e Secure Boot.
- Disco de 64 GB (o instalador exige no mínimo 52 GB).
- IP fixo `192.168.56.20/24` no adaptador interno, sem gateway/DNS
  nesse adaptador.
- Agente Wazuh 4.14.11 (`windows-endpoint`) coletando os eventos de
  segurança do Windows.
- **Sysmon v15.3** instalado como serviço; o canal
  `Microsoft-Windows-Sysmon/Operational` é coletado pelo agente por um
  bloco `localfile` no `ossec.conf`.
- RAM: 4096 MB para instalar, **2048 MB** em operação.

### Ubuntu Desktop — 192.168.56.30

- Ubuntu Desktop 26.10, instalação interativa em português.
- Disco de 25 GB. IP fixo `192.168.56.30/24` via `nmcli` (conexão
  `soc-lab`).
- Agente Wazuh 4.14.11 conectado ao manager — foi o primeiro agente do
  laboratório.
- RAM: 4096 MB para instalar (com 2048 MB o instalador gráfico morre
  por falta de memória), **2048 MB** em operação.

### Kali Linux — 192.168.56.40

- Kali Linux 2026.3, Xfce, conjuntos de ferramentas `top10` e `default`.
- Disco dinâmico de 30 GB. IP fixo `192.168.56.40/24` via `nmcli` na
  interface da rede interna; NAT na outra interface.
- Snapshot limpo `kali-instalado-limpo` criado logo após a instalação,
  antes de qualquer simulação — permite voltar ao estado inicial.
- RAM: 3072 MB na instalação, **1536 MB** nas simulações.
- Observação prática: ao reiniciar, as conexões de rede do Kali podem
  precisar ser subidas manualmente (`nmcli con up ...`) e marcadas como
  autoconnect.

## Hardware do anfitrião e disciplina de memória

Computador com **8 GB de RAM**. Quatro VMs ligadas ao mesmo tempo não
cabem — e tentar isso travou o anfitrião mais de uma vez. O laboratório
funciona em fases:

| Fase | VMs ligadas | Memória somada |
|---|---|---|
| Ataque | Kali 1536 MB + endpoint alvo 2048 MB | ~3,5 GB |
| Detecção | Wazuh 3072 MB (sozinho primeiro) | ~3 GB |
| Detecção com endpoint | Wazuh 3072 MB + endpoint 2048 MB | ~5 GB |

Regras práticas adotadas:

1. Uma ou duas VMs por vez; nunca as quatro.
2. Fechar programas pesados do anfitrião antes de ligar as VMs.
3. Não baixar o Wazuh abaixo de 3072 MB (swap no indexer).
4. Se o anfitrião começar a travar, desligar uma VM e encerrar por
   aquele dia — o laboratório não vale um computador travado.
5. Os eventos já entregues ao manager ficam gravados no indexer;
   conferir a detecção não exige repetir o ataque.

## Fluxo de um alerta

1. Algo acontece no endpoint (ex.: falha de logon no Windows).
2. O Windows registra o evento (log de Segurança; Sysmon registra
   atividade de processos, rede etc.).
3. O agente Wazuh coleta e envia ao manager em `192.168.56.10`.
4. O manager aplica as regras de detecção e gera o alerta.
5. O alerta é indexado e aparece no dashboard (Threat Hunting), onde o
   analista filtra por agente, período e categoria, e expande o alerta
   para ver os campos (IP de origem, usuário, tipo de logon...).
