# LABORATÓRIO DE TESTES DE SEGURANÇA — KALI LINUX E METASPLOITABLE 2

![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Metasploitable 2](https://img.shields.io/badge/Metasploitable%202-Lab-red?style=for-the-badge)
![Nmap](https://img.shields.io/badge/Nmap-214478?style=for-the-badge&logo=nmap&logoColor=white)
![Medusa](https://img.shields.io/badge/Medusa-Password%20Auditing-orange?style=for-the-badge)
![DVWA](https://img.shields.io/badge/DVWA-Web%20Security-blue?style=for-the-badge)
![SMB](https://img.shields.io/badge/SMB-Enumeration-purple?style=for-the-badge)

---

## Sobre o Projeto

Este projeto apresenta a montagem de um laboratório virtual para estudo prático de segurança da informação e análise de vulnerabilidades.

O ambiente foi construído utilizando o **VirtualBox**, com duas máquinas virtuais:

* **Kali Linux:** distribuição utilizada para executar as ferramentas de análise e os testes de segurança.
* **Metasploitable 2:** máquina intencionalmente vulnerável, utilizada como alvo controlado para as atividades do laboratório.

Os testes foram organizados em três etapas, envolvendo análise de portas e serviços, avaliação de autenticação FTP, testes em formulário web com DVWA e enumeração do serviço SMB.

> **Importante:** todas as atividades descritas foram realizadas em ambiente virtual controlado e autorizado

Para consultar os comandos e scripts utilizados em cada etapa, acesse o arquivo [scripts.md](scripts.md).

---

## Tecnologias e Ferramentas

O laboratório utiliza as seguintes ferramentas:

* VirtualBox
* Kali Linux
* Metasploitable 2
* Nmap
* Medusa
* DVWA (Damn Vulnerable Web Application)
* enum4linux
* smbclient

---

## Preparação do Ambiente

### 1. Instalação do VirtualBox

O primeiro passo foi instalar o VirtualBox, ferramenta utilizada para criar e executar as máquinas virtuais.

Download: https://www.virtualbox.org

### 2. Download do Kali Linux

Em seguida, foi acessado o site oficial do Kali Linux, na seção destinada às imagens de máquinas virtuais.

Download: https://www.kali.org/get-kali/#kali-virtual-machines

### 3. Download do Metasploitable 2

Também foi realizado o download do Metasploitable 2, uma máquina virtual desenvolvida intencionalmente com vulnerabilidades para fins educacionais.

Download: https://sourceforge.net/projects/metasploitable/

![Download do Metasploitable 2](images/foto01.png)

### 4. Importação das máquinas virtuais

Após a instalação e o download dos arquivos necessários, as máquinas virtuais do Kali Linux e do Metasploitable 2 foram importadas para o VirtualBox.

### 5. Configuração da rede virtual

Foi realizada a configuração da rede das máquinas virtuais para permitir a comunicação entre o Kali Linux e o Metasploitable 2 dentro do laboratório.

![Configuração da rede no VirtualBox](images/foto02.png)

Após a configuração, o Metasploitable 2 foi inicializado e foi realizada uma captura do estado inicial da máquina.

![Estado inicial do Metasploitable 2](images/foto02_5.png)

![Metasploitable 2 inicializado](images/foto03.png)

![Captura adicional do Metasploitable 2](images/foto03_5.png)

### 6. Inicialização do Kali Linux

Logo após, a máquina virtual do Kali Linux foi inicializada.

![Kali Linux inicializado](images/foto04.png)

### 7. Acesso e identificação do Metasploitable 2

Para acessar o Metasploitable 2, foram utilizadas as credenciais padrão disponibilizadas pela máquina:

| Campo | Informação |
|---|---|
| Usuário | `msfadmin` |
| Senha | `msfadmin` |
| IP identificado no laboratório | `192.168.56.101` |

Após identificar o endereço IP do Metasploitable 2, foi realizado um teste de conectividade a partir do terminal do Kali Linux.

![Teste de conectividade entre as máquinas virtuais](images/foto05.png)

---

## Etapa 01 — Análise do serviço FTP

A primeira etapa consistiu em simular um cenário no qual um servidor FTP antigo poderia apresentar falhas de segurança.

O objetivo foi verificar se o serviço estava ativo e avaliar a segurança da autenticação no ambiente de laboratório.

Inicialmente, foi utilizada a ferramenta **Nmap** para identificar portas abertas e serviços disponíveis na máquina Metasploitable 2. Em seguida, foi verificado o acesso ao serviço FTP.

![Análise de portas e serviço FTP](images/foto06.png)

Como as credenciais de acesso não eram conhecidas inicialmente, foi utilizada a ferramenta **Medusa** com listas de usuários e senhas preparadas para o exercício.

O resultado obtido identificou uma combinação válida no serviço FTP:

```text
ACCOUNT FOUND: [ftp]
Host: 192.168.56.101
User: msfadmin
Password: msfadmin
[SUCCESS]
```

![Resultado do teste de autenticação FTP](images/foto07.png)

---

## Etapa 02 — Teste de autenticação em formulário web

A segunda etapa simulou uma situação de vulnerabilidade em uma aplicação web utilizando o **DVWA (Damn Vulnerable Web Application)**.

O objetivo foi demonstrar como tentativas automatizadas de autenticação podem ser realizadas em um formulário web de laboratório.

Para isso, foi configurada a ferramenta **Medusa** para realizar as tentativas utilizando listas de possíveis usuários e senhas (*wordlists*). Também foram considerados os parâmetros do formulário e a mensagem retornada quando ocorre uma tentativa de login inválida.

![Formulário web do DVWA](images/foto08.png)

As listas utilizadas serviram como base para as tentativas automatizadas, permitindo verificar se alguma combinação correspondia às credenciais configuradas na aplicação.

![Utilização de wordlists no teste de autenticação web](images/foto09.png)

---

## Etapa 03 — Enumeração e Password Spraying em SMB

A terceira etapa foi dedicada à análise do serviço **SMB**, com foco em enumeração de informações e avaliação de autenticação.

Primeiramente, foi utilizada a ferramenta **enum4linux** para coletar informações disponibilizadas pelo serviço SMB no ambiente de laboratório.

Em seguida, foi apresentada a técnica de *Password Spraying*.

**Password Spraying** é uma técnica de teste de autenticação na qual uma senha comum é verificada contra diferentes contas, em vez de testar diversas senhas em uma única conta.

No laboratório, foram preparadas listas de usuários e senhas para demonstrar o funcionamento do teste com o módulo SMB da ferramenta Medusa. Por fim, o `smbclient` foi utilizado para consultar os compartilhamentos SMB disponíveis com uma conta identificada durante a atividade.

![Enumeração e teste do serviço SMB](images/foto10.png)

---

## Scripts Utilizados

Todos os comandos utilizados para executar as atividades estão documentados separadamente no arquivo [scripts.md](scripts.md).

O documento reúne os comandos organizados por etapa, incluindo:

* Identificação do endereço IP;
* Teste de conectividade entre as máquinas;
* Análise de portas e serviços com Nmap;
* Testes de autenticação FTP;
* Testes de autenticação HTTP utilizando DVWA;
* Enumeração e avaliação do serviço SMB.

---

## Estrutura do Projeto

A estrutura de arquivos utilizada para organizar o relatório e as evidências é:

```text
projeto/
│
├── README.md
├── scripts.md
│
└── images/
    ├── foto01.png
    ├── foto02.png
    ├── foto02_5.png
    ├── foto03.png
    ├── foto03_5.png
    ├── foto04.png
    ├── foto05.png
    ├── foto06.png
    ├── foto07.png
    ├── foto08.png
    ├── foto09.png
    └── foto10.png
```

> **Observação:** os caminhos das imagens no README utilizam a pasta `images/`. Mantenha os nomes dos arquivos exatamente como apresentados na estrutura para que as imagens sejam exibidas corretamente no GitHub.

---

## Considerações Finais

A atividade permitiu montar um ambiente virtual controlado e praticar etapas fundamentais de uma avaliação de segurança: reconhecimento de serviços, verificação de conectividade, análise de autenticação, testes em aplicação web e enumeração de compartilhamentos SMB.

O uso do Kali Linux em conjunto com o Metasploitable 2 possibilitou executar os exercícios em um ambiente isolado, permitindo compreender na prática o funcionamento de ferramentas utilizadas em testes de segurança.