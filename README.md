<div align="center">

# 🌐 LabInstall — NS-2.34 All-in-One com OLSR no Debian

> **Instalador automatizado e livre de erros para o Network Simulator 2 (NS-2.34) com suporte nativo ao protocolo UM-OLSR no Debian GNU/Linux.**

[![Debian](https://img.shields.io/badge/Debian-10%20%7C%2011%20%7C%2012-A81D33?style=for-the-badge&logo=debian&logoColor=white)](https://www.debian.org)
[![NS-2](https://img.shields.io/badge/NS--2-v2.34-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://www.nsnam.org)
[![OLSR](https://img.shields.io/badge/Protocolo-UM--OLSR-2ea44f?style=for-the-badge)](https://github.com/dioxfile/ns-2.34-allinone)
[![Shell](https://img.shields.io/badge/Bash-Script-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Status](https://img.shields.io/badge/Status-Autônomo%20%26%20Testado-brightgreen?style=for-the-badge)]()

<br/>

[Visão Geral](#-visão-geral) •
[Início Rápido](#-início-rápido) •
[O que é Instalado](#-o-que-é-instalado) •
[Fluxo de Execução](#-fluxo-de-execução) •
[Simulação e Análise de Trace](#-simulação-e-análise-de-trace) •
[Créditos](#-créditos)

</div>

---

## 📖 Visão Geral

Compilar o **NS-2.34** em distribuições modernas do Linux costuma gerar inúmeros conflitos de cabeçalhos C++, compatibilidade com GCC recente e bibliotecas gráficas legadas (X11/Tcl/Tk). 

O **LabInstall** resolve isso de ponta a ponta:
- Atualiza o sistema Debian.
- Prepara todo o ferramental de compilação e dependências de ambiente.
- Baixa a versão patched e testada **[dioxfile/ns-2.34-allinone](https://github.com/dioxfile/ns-2.34-allinone)** (que já integra o protocolo **UM-OLSR**).
- Extrai, compila e instala todos os módulos de forma 100% autônoma.
- Injeta as variáveis de ambiente (`PATH`, `LD_LIBRARY_PATH`, `TCL_LIBRARY`) tanto a nível de sistema (`/etc/profile.d/ns2.sh`) quanto nos arquivos `.bashrc`, além de criar links simbólicos em `/usr/local/bin` para uso imediato.
- Oferece **opção pós-instalação para executar a simulação e analisar automaticamente o arquivo de trace (`.tr`)**, gerando métricas de rede completas (PDR, PLR, Throughput, Atraso Fim-a-Fim, Jitter e Overhead de Roteamento).

---

## ⚡ Início Rápido

### 1. Obter privilégios de Administrador
No terminal do seu Debian, torne-se superusuário:
```bash
sudo su
```

### 2. Clonar o repositório
```bash
git clone https://github.com/danielsoares15/labinstall.git
cd labinstall
```

### 3. Conceder permissão e executar
```bash
chmod +x installlab update analisar_trace
./installlab
```
> *(Você também pode executar diretamente `./update`, ambos funcionam perfeitamente como root).*

#### Opções adicionais de execução
```bash
# Instalar e já rodar simulação + análise de trace automaticamente (sem perguntar)
./installlab --simular

# Instalar e rodar um script .tcl específico ao final
./installlab --tcl /caminho/para/seu_cenario.tcl

# Instalar sem exibir a pergunta de simulação ao final
./installlab --sem-simular
```

---

## 📦 O que é Instalado e Configurado

| Categoria | Pacotes / Componentes |
| :--- | :--- |
| **Simulador Principal** | NS-2.34 (com protocolo UM-OLSR integrado) |
| **Interface & Animação** | NAM (Network Animator 1.14 / 1.13), XGraph |
| **Componentes All-in-One** | Tcl (8.4.18), Tk (8.4.18), OTcl (1.13), TclCL (1.19) |
| **Compiladores & Build** | `build-essential`, `gcc`, `g++`, `make`, `autoconf`, `automake`, `patch`, `libtool` |
| **Bibliotecas X11/GUI** | `libx11-dev`, `libxmu-dev`, `libxmu-headers`, `libxt-dev`, `libxext-dev`, `xorg-dev` |
| **Ferramentas de Rede** | `net-tools` (`ifconfig`), `wireshark`, `tshark`, `nmap`, `subnetcalc`, `openssh-server` |
| **Ambiente de Desenvolvimento** | `geany`, `default-jdk`, `default-jre`, `git`, `curl`, `wget`, `unzip` |

---

## 🔄 Fluxo de Execução

```mermaid
flowchart TD
    A([Início: sudo su]) --> B[./installlab ou ./update]
    B --> C[Atualiza Repositórios & Sistema\napt-get update && apt-get upgrade]
    C --> D[Instala Compiladores e Dependências X11]
    D --> E[Desativa Serviços Desnecessários na VM]
    E --> F["Clona dioxfile/ns-2.34-allinone em /opt"]
    F --> G[Extrai ns-allinone-2.34.zip]
    G --> H[Executa ./install autônomo]
    H --> I["Configura /etc/profile.d/ns2.sh & ~/.bashrc"]
    I --> J["Cria links simbólicos em /usr/local/bin"]
    J --> K{"Executar simulação\ne análise de trace?"}
    K -- Sim --> L["Roda ns normalEnviroment_CBR.tcl"]
    L --> M["analisar_trace gera relatório\n(PDR, Vazão, Atraso, Jitter, NRL)"]
    M --> N([Concluído!])
    K -- Não --> N
```

---

## 📊 Simulação e Análise de Trace

Ao final da instalação, o script pergunta automaticamente se você deseja **executar uma simulação de teste e analisar o trace gerado** (ou você pode passar `--simular` para rodar direto).

Além disso, o utilitário **`analisar_trace`** fica instalado globalmente em `/usr/local/bin/analisar_trace` para ser usado em qualquer simulação futura!

### Como usar o analisador de trace manualmente
```bash
# Analisar o trace gerado pelo cenário padrão
analisar_trace /opt/ns-2.34-allinone/TRACE_Arquivo.tr

# Analisar e salvar o relatório em um arquivo de texto
analisar_trace TRACE_Arquivo.tr -o relatorio_trace.txt
```

### Métricas calculadas automaticamente
O `analisar_trace` detecta automaticamente o formato do arquivo `.tr` (**Wireless Antigo**, **Wireless Novo / `use-newtrace`** ou **Cabeado / Wired**) e calcula:

- **Entrega de Pacotes (AGT)**: Pacotes enviados, recebidos, perdidos, descartados (`Drop`) e encaminhados (`RTR`).
- **PDR (Packet Delivery Ratio)**: Taxa percentual de entrega de pacotes.
- **PLR (Packet Loss Ratio)**: Taxa percentual de perda de pacotes.
- **Throughput Médio (Vazão)**: Em `kbps` e `Mbps`, além de resumo automático dos arquivos `throughput*.tr` quando presentes.
- **Atraso Médio Fim-a-Fim (End-to-End Delay)**: Em milissegundos (`ms`).
- **Jitter Médio**: Variação média do atraso entre pacotes consecutivos (`ms`).
- **Overhead de Roteamento (NRL)**: Razão entre pacotes de controle de roteamento (OLSR/AODV/DSR/DSDV) e pacotes de dados recebidos.
- **Detalhamento por Protocolo/Tipo**: Contagem de enviados, recebidos, encaminhados e descartados por tipo de pacote (`cbr`, `tcp`, `AODV`, `OLSR`, etc.).

### Testes manuais rápidos

1. **Testar o console interativo do NS-2:**
   ```bash
   ns
   ```
   *Se a instalação foi bem-sucedida, você verá o prompt interativo `%`. Digite `exit` para sair.*

2. **Testar o Network Animator (NAM):**
   ```bash
   nam
   ```

3. **Rodar simulação real com cenário incluído:**
   ```bash
   cd /opt/ns-2.34-allinone
   ns normalEnviroment_CBR.tcl
   analisar_trace TRACE_Arquivo.tr
   ```

   Cenários de teste disponíveis em `/opt/ns-2.34-allinone`:
   - `normalEnviroment_CBR.tcl`: Simulação com tráfego CBR e geração de `TRACE_Arquivo.tr`, `NAM_Arquivo.nam` e `throughput*.tr`.
   - `PM_10n_600xy.tcl`: Modelo de mobilidade Random Waypoint com 10 nós.
   - `D_cbrTraf4.tcl`: Padrão de geração de tráfego CBR.

---

## 📁 Estrutura do Repositório

```text
labinstall/
├── installlab       # Script de inicialização / bootstrap (validação de root e despacho)
├── update           # Script orquestrador de instalação, build, variáveis e pós-simulação
├── analisar_trace   # Analisador de arquivos de trace (.tr) do NS-2 (PDR, Vazão, Delay, Jitter, NRL)
├── .gitattributes   # Garante quebras de linha LF para execução correta no Linux
└── README.md        # Documentação detalhada e estilizada do projeto
```

---

## ⚙️ Variáveis de Ambiente Criadas

As configurações são gravadas globalmente em `/etc/profile.d/ns2.sh`:

```bash
export NS_HOME="/opt/ns-2.34-allinone/ns-allinone-2.34"
export PATH="$PATH:$NS_HOME/bin:$NS_HOME/tcl8.4.18/unix:$NS_HOME/tk8.4.18/unix:$NS_HOME/ns-2.34:$NS_HOME/nam-1.14"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$NS_HOME/otcl-1.13:$NS_HOME/lib:/usr/X11R6/lib:/usr/local/lib"
export TCL_LIBRARY="$TCL_LIBRARY:$NS_HOME/tcl8.4.18/library:/usr/lib"
```

---

## 🤝 Créditos e Referências

- **NS-2 & NAM**: The VINT Project / nsnam ([nsnam.org](https://www.nsnam.org))
- **Pacote Corrigido & OLSR**: [dioxfile/ns-2.34-allinone](https://github.com/dioxfile/ns-2.34-allinone)
- **Protocolo UM-OLSR**: Desenvolvido por Francisco J. Ros (Universidade de Murcia).
- **Mantenedor do LabInstall**: [danielsoares15](https://github.com/danielsoares15)
