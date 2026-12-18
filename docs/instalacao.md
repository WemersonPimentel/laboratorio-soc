# Instalação e configuração (resumo)

Passo a passo resumido de como o laboratório foi construído, na ordem em
que aconteceu. Os comandos indicam **onde rodam** — essa foi uma das
lições do projeto: confundir o terminal do anfitrião com o da VM custa
tempo.

> Reproduza apenas em ambiente próprio e isolado. Nenhuma senha aparece
> aqui; defina as suas durante a instalação e guarde-as fora do
> repositório.

## 0. Preparação

- VirtualBox instalado no computador anfitrião (8 GB de RAM).
  - Se o instalador do VirtualBox falhar com erro fatal no Windows,
    verifique se falta o Microsoft Visual C++ 2019 Redistributable (x64)
    — foi a causa aqui, não falta de permissão.
- ISOs oficiais: Ubuntu Server, Ubuntu Desktop, Windows 11 Enterprise
  (avaliação) e Kali Linux.
- Rede interna do VirtualBox chamada `soc-lab` (criada ao configurar o
  Adaptador 2 da primeira VM).

## 1. Wazuh Server (192.168.56.10)

1. Criar a VM: 4096 MB de RAM, 2 CPUs, disco de 50 GB, Adaptador 1 NAT,
   Adaptador 2 rede interna `soc-lab`, instalação autônoma **desmarcada**
   (instalar manualmente, vendo cada tela).
2. Instalar o Ubuntu Server (teclado português, OpenSSH selecionado,
   sem snaps).
3. Expandir o volume raiz antes de instalar o Wazuh — o instalador
   guiado deixa metade do disco livre no LVM e o Wazuh falha por falta
   de espaço. **Onde rodar: terminal/SSH da VM Wazuh Server:**

   ```
   sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
   sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
   ```

4. Fixar o IP interno `192.168.56.10/24` no adaptador da rede `soc-lab`
   via netplan.
5. Redirecionar portas no NAT para acessar do anfitrião: SSH 2222 → 22
   e dashboard 8443 → 443. **Onde rodar: terminal do anfitrião**
   (`VBoxManage controlvm "Wazuh Server" natpf1 ...`).
6. Instalar o Wazuh com o instalador oficial (all-in-one).
   **Onde rodar: SSH na VM Wazuh Server:**

   ```
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
   sudo bash wazuh-install.sh -a -i
   ```

   Guarde a senha do admin gerada — ela não vai para o repositório.
7. Se o dashboard abrir mas a checagem da API der timeout, olhe o log da
   API e, se as chamadas estiverem perto do limite, aumente o timeout no
   `wazuh.yml` do dashboard (aqui: 20000 → 60000 ms) e reinicie o
   `wazuh-dashboard`. Confirme em Server APIs: **Online**.
8. Conferir os serviços quando necessário. **Onde rodar: SSH na VM:**

   ```
   systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
   ```

## 2. Ubuntu Desktop (192.168.56.30)

1. Criar a VM com 4096 MB de RAM **para instalar** (com 2048 MB o
   instalador gráfico é encerrado por falta de memória), disco de 25 GB,
   NAT + rede interna `soc-lab`.
2. Instalar o Ubuntu Desktop e depois baixar a RAM para 2048 MB.
3. Fixar o IP interno. **Onde rodar: terminal dentro da VM Ubuntu:**

   ```
   sudo nmcli con add type ethernet ifname <interface-interna> con-name soc-lab ipv4.addresses 192.168.56.30/24 ipv4.method manual
   sudo nmcli con up soc-lab
   ping -c 3 192.168.56.10
   ```

4. Instalar o agente Wazuh apontando para o manager `192.168.56.10` e
   confirmar no dashboard: agente **Ativo**.

## 3. Windows Endpoint (192.168.56.20)

1. Criar a VM: 4096 MB de RAM, 2 CPUs, EFI, TPM 2.0, Secure Boot,
   disco de **64 GB** (o instalador exige ≥ 52 GB), NAT + rede interna
   `soc-lab`, instalação autônoma desmarcada.
2. **Se o anfitrião travar ao bootar o instalador** e aparecer o ícone
   da tartaruga verde no rodapé da VM, o VirtualBox está em modo de
   compatibilidade Hyper-V. No caso deste laboratório, foi preciso
   desativar a Segurança Baseada em Virtualização (VBS) do Windows do
   anfitrião (Integridade de memória, `hypervisorlaunchtype` e valores
   de registro do DeviceGuard/Lsa), com reinicializações entre as
   etapas, até o status do DeviceGuard ficar em 0. São alterações
   reversíveis, mas faça-as com consciência: elas reduzem proteções do
   sistema anfitrião. Em um computador pessoal dedicado a laboratório,
   considere esse custo antes.
3. Instalar o Windows com conta local (sem conta Microsoft), depois
   baixar a RAM para 2048 MB.
4. Fixar o IP interno. **Onde rodar: PowerShell como administrador
   dentro da VM Windows** (confirme antes qual adaptador é o interno):

   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.56.20 -PrefixLength 24
   ping 192.168.56.10
   ```

5. Instalar o agente Wazuh (MSI) com `WAZUH_MANAGER=192.168.56.10` e
   nome de agente `windows-endpoint`; iniciar o serviço `WazuhSvc`.
   - Se o agente registrar mas a sessão cair repetidamente, reiniciar o
     `wazuh-manager` no servidor resolveu aqui.
6. Instalar o Sysmon (Sysinternals) como serviço e coletar o canal dele:
   adicionar ao `ossec.conf` do agente um bloco `localfile` para
   `Microsoft-Windows-Sysmon/Operational`.
   - **Cuidado com a codificação:** faça backup do `ossec.conf` antes e
     grave em ASCII. Editar com `Set-Content` do PowerShell grava em
     UTF-16 e o agente para com erro de leitura de XML. A forma que
     funcionou: `[System.IO.File]::WriteAllText` com codificação ASCII.
   - Reinicie o serviço `WazuhSvc` e confirme o agente online.

## 4. Kali Linux (192.168.56.40)

1. Criar a VM: 3072 MB de RAM, disco dinâmico de 30 GB, NAT + rede
   interna `soc-lab`.
2. Instalar o Kali (Xfce, ferramentas `top10` + `default`).
3. Fixar o IP interno. **Onde rodar: terminal dentro da VM Kali:**

   ```
   sudo nmcli con add type ethernet ifname eth1 con-name soc-lab ipv4.addresses 192.168.56.40/24 ipv4.method manual ipv6.method ignore
   sudo nmcli con up soc-lab
   ip -brief address
   ```

4. Criar o snapshot limpo `kali-instalado-limpo` **antes** de qualquer
   simulação.
5. Para simular, baixar a RAM do Kali para 1536 MB e rodar só Kali +
   endpoint alvo (ver disciplina de memória em `arquitetura.md`).

## 5. Primeiros testes de detecção

1. **Ubuntu:** tentativas de `sudo` com senha errada e criação/exclusão
   de um usuário de teste; conferir os alertas no Threat Hunting.
2. **Windows:** senhas erradas na tela de logon; conferir os alertas de
   falha de autenticação.
3. **Simulação completa:** Kali contra um endpoint, como descrito em
   `simulacao-01-smb.md`.

Em todos os casos: poucos eventos, controlados, só contra os IPs do
laboratório, e evidência registrada (horário, regra, quantidade).
