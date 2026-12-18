# Laboratório SOC com Wazuh

Laboratório de SOC (Security Operations Center) montado em VirtualBox, numa rede
interna isolada, para aprender na prática como um ataque é registrado por um
endpoint, coletado por um agente e transformado em alerta para triagem.

O projeto foi construído em dezembro de 2026, em paralelo à minha rotina de
suporte de TI, como parte da minha transição para segurança da informação.
Tudo o que está documentado aqui aconteceu de verdade no laboratório —
inclusive os travamentos, os erros de configuração e as correções.

> **Segurança:** este laboratório roda em rede interna isolada do VirtualBox
> (`soc-lab`), sem acesso à rede de produção. Os testes descritos só devem ser
> reproduzidos em ambiente próprio e isolado, nunca contra sistemas de
> terceiros. Nenhuma senha real é usada ou publicada neste repositório.

## Arquitetura

Quatro máquinas virtuais no VirtualBox, todas com dois adaptadores de rede:
o primeiro em NAT (para atualizações e downloads) e o segundo na rede
interna isolada `soc-lab`, onde acontece o tráfego do laboratório.

| VM | Sistema | IP na rede `soc-lab` | Papel |
|---|---|---|---|
| Wazuh Server | Ubuntu Server 26.04.1 + Wazuh 4.14.11 | `192.168.56.10` | Manager, indexer, Filebeat e dashboard |
| Windows Endpoint | Windows 11 Enterprise (avaliação) + Sysmon | `192.168.56.20` | Endpoint monitorado (agente `windows-endpoint`) |
| Ubuntu Desktop | Ubuntu Desktop 26.10 | `192.168.56.30` | Endpoint monitorado (agente `ubuntu-desktop`) |
| Kali Linux | Kali Linux 2026.3 | `192.168.56.40` | Máquina atacante das simulações |

```
                 Rede interna VirtualBox "soc-lab" (192.168.56.0/24)
  ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
  │  Kali Linux      │   │ Windows Endpoint │   │  Ubuntu Desktop  │
  │  192.168.56.40   │   │  192.168.56.20   │   │  192.168.56.30   │
  │  (atacante)      │   │  agente + Sysmon │   │  agente Wazuh    │
  └────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘
           │  simulações          │  eventos            │  eventos
           └──────────┬───────────┴──────────┬──────────┘
                      │                      │
              ┌───────▼──────────────────────▼───────┐
              │         Wazuh Server                 │
              │         192.168.56.10                │
              │  manager · indexer · dashboard       │
              └──────────────────────────────────────┘
```

Detalhes em [`docs/arquitetura.md`](docs/arquitetura.md).

## Hardware e disciplina de memória

O computador usado tem **8 GB de RAM** — bem abaixo do recomendado para
rodar quatro VMs ao mesmo tempo. A solução foi disciplina de memória:
rodar **uma ou duas VMs por vez**, em fases.

| VM | RAM de instalação | RAM de operação |
|---|---|---|
| Wazuh Server | 4096–5120 MB | 3072 MB |
| Windows Endpoint | 4096 MB | 2048 MB |
| Ubuntu Desktop | 4096 MB | 2048 MB |
| Kali Linux | 3072 MB | 1536 MB nas simulações |

Combinações usadas:

- **Fase de ataque:** Kali (1536 MB) + endpoint alvo (2048 MB), Wazuh desligado.
- **Fase de detecção:** Wazuh (3072 MB) sozinho primeiro, para conferir se os
  eventos já foram entregues; endpoint junto só se necessário.
- Programas pesados do computador anfitrião fechados antes de ligar as VMs.

Baixar o Wazuh abaixo de 3072 MB piora o desempenho (o indexer passa a usar
swap), então o ajuste é sempre feito nas outras VMs.

## O que foi construído

1. **Wazuh Server** — Ubuntu Server 26.04.1, volume `/` expandido de ~24 GB
   para 48 GB antes da instalação, Wazuh 4.14.11 (manager, indexer, Filebeat
   e dashboard). Dashboard acessível do anfitrião em `https://127.0.0.1:8443`
   (redirecionamento NAT da porta 443) e SSH pela porta 2222. Timeout da API
   do dashboard ajustado de 20000 ms para 60000 ms, porque as chamadas
   `/manager/info` e `/agents` levavam ~19,9 s.
2. **Ubuntu Desktop** — primeiro endpoint, IP fixo `192.168.56.30/24` via
   `nmcli`, agente Wazuh 4.14.11 conectado ao manager.
3. **Windows Endpoint** — Windows 11 Enterprise (avaliação), conta local,
   IP fixo `192.168.56.20/24` no adaptador interno, agente Wazuh
   (`windows-endpoint`) e **Sysmon v15.3**, com o canal
   `Microsoft-Windows-Sysmon/Operational` coletado pelo agente via bloco
   `localfile` no `ossec.conf`.
4. **Kali Linux** — Xfce, ferramentas `top10` + `default`, IP fixo
   `192.168.56.40/24` via `nmcli`, snapshot limpo `kali-instalado-limpo`
   criado antes de qualquer simulação.

Passo a passo resumido em [`docs/instalacao.md`](docs/instalacao.md).

## Testes de detecção

### 1. Falhas de `sudo` e usuário de teste no Ubuntu — 10/12/2026

- 3 tentativas intencionais de senha `sudo` errada no Ubuntu Desktop geraram
  alertas de falha de autenticação. No Threat Hunting: 366 alertas no total,
  4 falhas de autenticação e 31 autenticações bem-sucedidas.
- Criação e exclusão de um usuário de teste (`teste-soc`) geraram 5 eventos:
  novo usuário (regra **5902**, nível 8), novo grupo (regra **5901**, nível 8),
  grupo/usuário excluído (regra **5903**) e `sudo` para root (regra **5402**).

### 2. Falhas de logon locais no Windows — 15/12/2026

Senhas erradas digitadas de propósito na tela de logon do Windows Endpoint
geraram **4 alertas de falha de autenticação** no Threat Hunting, confirmando
que o agente coletava os eventos de segurança do Windows.

### 3. Primeira simulação: Kali → Windows via SMB — 16/12/2026

A simulação completa, como num SOC de verdade: o Kali ataca, o Windows
registra, o Wazuh alerta.

- **Reconhecimento:** `nmap -Pn -sV 192.168.56.20` a partir do Kali. O
  firewall do Windows filtrava todas as portas; foi liberada apenas a porta
  **445/TCP**, e apenas para o IP do Kali (`192.168.56.40`). Novo `nmap`
  mostrou **445 aberta (microsoft-ds)**.
- **Ataque:** 5 tentativas controladas de senha errada via `smbclient`
  (o Hydra falhou com erro de protocolo SMB e foi substituído). Resultado:
  **5 tentativas, 5 `NT_STATUS_LOGON_FAILURE`**, às 11:21.
- **Detecção (confirmada em 18/12/2026):** com apenas o Wazuh ligado, o
  Threat Hunting mostrou **5 alertas** "Logon Failure - Unknown user or bad
  password" (regra **60122**, nível 5) de 16/12 às 11:23. Ao expandir um
  alerta, os campos provam a origem:
  - `data.win.eventdata.ipAddress`: **192.168.56.40** (o Kali)
  - `data.win.eventdata.workstationName`: **KALI**
  - `data.win.eventdata.logonType`: **3** (logon de rede)
  - Autenticação **NTLM**, usuário alvo da conta local do endpoint

Ou seja: não foi uma falha na tela de logon local — foi uma tentativa de
logon de rede vinda de outra máquina, exatamente o padrão que um analista
de SOC procura.

Relato completo em [`docs/simulacao-01-smb.md`](docs/simulacao-01-smb.md).

## Lições aprendidas

- **Hyper-V/VBS x VirtualBox:** o instalador do Windows travava o computador
  inteiro. A causa era o modo de compatibilidade Hyper-V do VirtualBox
  (ícone da tartaruga verde no rodapé da VM). Desligar a Integridade de
  memória e o `hypervisorlaunchtype` não bastou: a Segurança Baseada em
  Virtualização (VBS) continuava ativa por registro/política. Só após
  desativar o VBS (status do DeviceGuard em 0) o instalador bootou.
  Todas as alterações são reversíveis.
- **Codificação do `ossec.conf`:** editar o arquivo de configuração do agente
  no Windows com `Set-Content` do PowerShell gravou em UTF-16 e quebrou o
  agente ("Error reading XML file"). A correção foi restaurar o backup e
  gravar em ASCII com `[System.IO.File]::WriteAllText`. Moral: backup antes
  e atenção à codificação.
- **Travamentos do anfitrião:** com 8 GB de RAM, ligar Wazuh + Windows junto
  com os programas do dia a dia travou o computador mais de uma vez,
  inclusive com erro de I/O na VM do Wazuh e reinicialização forçada.
  Os eventos da simulação não se perderam — já tinham sido entregues ao
  manager. A lição virou método: fases separadas, uma ou duas VMs por vez,
  e conferir a detecção primeiro com o Wazuh sozinho.
- **Agente registrado mas não conectando:** o agente do Windows registrava
  mas a sessão caía. Reiniciar o `wazuh-manager` resolveu ("Agent is now
  online").
- **Timeout não é queda:** o dashboard abria, mas a checagem da API estourava
  o timeout de 20 s. O log da API mostrou as chamadas lentas (~19,9 s) e o
  ajuste do timeout para 60 s resolveu.

## Como reproduzir (com segurança)

Resumo — detalhes em [`docs/instalacao.md`](docs/instalacao.md):

1. Instale o VirtualBox e crie uma **rede interna** chamada `soc-lab`.
2. Crie as 4 VMs, cada uma com Adaptador 1 em NAT e Adaptador 2 na rede
   interna `soc-lab`, com os IPs fixos da tabela acima.
3. Instale o Wazuh (manager + indexer + dashboard) na VM servidora e
   confirme a API Online no dashboard.
4. Instale o agente Wazuh nos endpoints apontando para `192.168.56.10`;
   no Windows, instale também o Sysmon e colete o canal dele.
5. Faça um snapshot limpo do Kali antes de simular.
6. Rode os testes **somente contra os IPs do laboratório**, em fases
   (ataque com Kali + alvo; detecção com o Wazuh), e confira os alertas no
   Threat Hunting.

Nunca aponte ferramentas de simulação para redes ou sistemas que não sejam
seus e isolados para esse fim.

## Evidências

Os prints do laboratório ficam na pasta [`evidencias/`](evidencias/), com a
lista de arquivos esperados em
[`evidencias/README.md`](evidencias/README.md). Antes de publicar qualquer
print, confira se não aparece senha, nome de usuário de rede real ou outro
dado sensível.

## Estrutura do repositório

```
laboratorio-soc/
├── README.md                  ← este arquivo
├── docs/
│   ├── arquitetura.md         ← VMs, rede, IPs e disciplina de memória
│   ├── instalacao.md          ← passo a passo resumido de construção
│   └── simulacao-01-smb.md    ← relato da primeira simulação
└── evidencias/
    └── README.md              ← prints a adicionar e nomes sugeridos
```

## Tecnologias

VirtualBox · Wazuh 4.14.11 (SIEM/XDR) · Sysmon · Ubuntu Server/Desktop ·
Windows 11 · Kali Linux · nmap · smbclient

## Próximos passos

- Novas simulações (ex.: atividade suspeita de PowerShell, persistência,
  varredura de rede), sempre no mesmo formato: ataque curto e controlado,
  alerta no Wazuh, evidência registrada.
- Explicação completa do laboratório em linguagem simples e treino para
  falar do projeto em entrevista.
