# Simulação 01 — Tentativas de logon SMB do Kali contra o Windows

**Data do ataque:** 16/12/2026, 11:21 · **Detecção confirmada:** 18/12/2026
**Atacante:** Kali Linux (`192.168.56.40`) · **Alvo:** Windows Endpoint
(`192.168.56.20`) · **Detecção:** Wazuh 4.14.11, regra 60122

Objetivo: reproduzir, dentro do laboratório isolado, o padrão de um
ataque de tentativas de senha contra um serviço de rede — e provar que o
SOC detecta, com a origem identificada.

> Simulação feita apenas na rede interna isolada do laboratório, contra
> máquina própria, com senhas falsas e poucas tentativas. Não reproduza
> contra sistemas de terceiros.

## Preparação (disciplina de memória)

Anfitrião com 8 GB de RAM, então a simulação roda em duas fases:

1. **Ataque:** só Kali (1536 MB) + Windows Endpoint (2048 MB) ligados;
   Wazuh e Ubuntu desligados; programas pesados do anfitrião fechados.
2. **Detecção:** Kali desligado; Wazuh ligado para conferir os alertas.
   Os eventos entregues ao manager ficam gravados, então não é preciso
   repetir o ataque para conferir depois.

Snapshot limpo do Kali (`kali-instalado-limpo`) já existia antes da
simulação.

## Passo 1 — Conferir a rede

**Onde rodar: terminal dentro da VM Kali**

```
ip -brief address
ping -c 3 192.168.56.20
```

O que aconteceu: após reiniciar, o Kali tinha perdido os IPs — foi
preciso subir as conexões (`nmcli con up soc-lab` e a conexão NAT) e
marcar autoconnect. Com o Windows ainda desligado, o ping retornava
"Destination Host Unreachable"; com o Windows ligado, apenas timeout —
o firewall do Windows bloqueia ping, o que não impede a simulação.

Lição: o tipo de erro do ping diz coisas diferentes. "Unreachable"
significa que a máquina não foi encontrada na rede; timeout pode ser só
o firewall descartando o ping.

## Passo 2 — Reconhecimento

**Onde rodar: terminal dentro da VM Kali**

```
nmap -Pn -sV 192.168.56.20
```

O `-Pn` pula a descoberta por ping (bloqueada pelo firewall). Resultado
inicial: host no ar, mas as 1000 portas escaneadas estavam **filtradas**
pelo firewall do Windows.

Para a simulação, foi liberada **somente a porta 445/TCP** (SMB) e
**somente para o IP do Kali**. **Onde rodar: PowerShell como
administrador dentro da VM Windows:**

```powershell
New-NetFirewallRule -DisplayName "SOC Lab SMB Kali" -Direction Inbound -Protocol TCP -LocalPort 445 -RemoteAddress 192.168.56.40 -Action Allow
```

Novo reconhecimento, **no terminal do Kali**:

```
nmap -Pn -p 445 -sV 192.168.56.20
```

Resultado: **445/tcp aberta, serviço microsoft-ds**.

## Passo 3 — Tentativas de logon erradas

Plano inicial: Hydra contra o SMB. Resultado: erro de protocolo SMB —
a ferramenta não conversou com o serviço. A simulação seguiu com
`smbclient`, de forma direta e controlada: 5 tentativas, uma por vez,
todas com senhas falsas.

**Onde rodar: terminal dentro da VM Kali**

```
for s in senha1 senha2 senha3 senha4 senha5; do echo "Tentativa $s"; smbclient //192.168.56.20/C$ -U "wemerson%$s" -c exit 2>&1 | head -1; done
```

Resultado às **11:21**: **5 tentativas, 5 `NT_STATUS_LOGON_FAILURE`**.

## Passo 4 — Detecção (e o travamento no meio)

Na fase de detecção, com Wazuh (3072 MB) + Windows (2048 MB) ligados
junto com os programas do anfitrião de 8 GB, o computador travou
fortemente: o console da VM do Wazuh mostrou erros repetidos de I/O no
disco virtual e o dashboard caiu. Foi necessário forçar a
reinicialização do anfitrião.

À tarde, a triagem mostrou que **não era disco cheio** (39,6 GB livres)
e o **Wazuh sozinho subiu limpo**, com os três serviços ativos
(`wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`). Ao tentar ligar o
Windows junto de novo, o anfitrião travou outra vez, e o laboratório foi
encerrado por aquele dia — sem repetir o ataque.

## Passo 5 — Confirmação da detecção (18/12/2026)

Com **apenas o Wazuh ligado**, no dashboard
(`https://127.0.0.1:8443` → Inteligência de ameaças → Caça a Ameaças /
Threat Hunting), período de 7 dias:

- O painel mostrava **9 falhas de autenticação** na semana: 4 do teste
  local de 15/12 + 5 da simulação de 16/12. A conta fechava — os
  eventos já tinham sido entregues na janela da manhã do dia 16, antes
  do travamento.
- Na aba de eventos, filtro por agente `windows-endpoint` e grupo de
  regras `authentication_failed`: **5 alertas** "Logon Failure -
  Unknown user or bad password", regra **60122**, nível **5**, em
  16/12/2026 às **11:23**.
- Expandindo um alerta, os campos que provam a origem:
  - `agent.name`: `windows-endpoint`
  - `data.win.eventdata.ipAddress`: **`192.168.56.40`** (o Kali)
  - `data.win.eventdata.workstationName`: **`KALI`**
  - `data.win.eventdata.logonType`: **3** (logon de rede)
  - `data.win.eventdata.authenticationPackageName`: **NTLM**
  - Usuário alvo: a conta local do endpoint

## Conclusão

A simulação foi detectada de ponta a ponta:

1. O Kali fez reconhecimento e tentativas de logon de rede contra o
   Windows, só dentro da rede isolada.
2. O Windows registrou as falhas e o agente Wazuh entregou os eventos
   ao manager.
3. O Wazuh gerou 5 alertas com regra, nível, horário e — o mais
   importante para a triagem — **IP e nome da máquina de origem**,
   distinguindo o ataque de rede de uma simples senha errada na tela
   de logon local (o teste de 15/12).

Lições que ficam: separar as fases por causa da memória do anfitrião,
não repetir o ataque quando a detecção ainda não foi conferida (os
eventos já entregues ficam no indexer) e sempre expandir o alerta para
confirmar a origem antes de concluir qualquer coisa.
