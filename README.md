# 🔐 Laboratório de Brute Force e Password Spraying com Medusa

Projeto desenvolvido como parte de um desafio prático de **Cibersegurança da Digital Innovation One (DIO)**.

O objetivo é estudar o funcionamento de ataques de força bruta (*Brute Force*) e pulverização de senhas (*Password Spraying*), utilizando a ferramenta **Medusa** em um ambiente de laboratório controlado.

Todos os testes foram realizados em máquinas virtuais próprias, com finalidade exclusivamente educacional.

---

## 🎯 1. Objetivos do Projeto

- Compreender o funcionamento de ataques de força bruta.
- Conhecer e utilizar a ferramenta Medusa.
- Identificar portas abertas e serviços disponíveis em uma máquina vulnerável.
- Realizar testes controlados nos serviços FTP e SMB.
- Estudar processos de autenticação em aplicações web utilizando DVWA.
- Compreender o funcionamento da enumeração de usuários.
- Conhecer medidas de prevenção contra ataques de autenticação.

---

## 🧰 2. Ferramentas Utilizadas

| Ferramenta | Finalidade |
|:---|:---|
| **Kali Linux** | Sistema operacional utilizado para executar os testes. |
| **Metasploitable 2** | Máquina virtual vulnerável utilizada como alvo. |
| **Medusa** | Ferramenta utilizada para testes de autenticação. |
| **Nmap** | Identificação de portas abertas e serviços. |
| **DVWA** | Aplicação web utilizada para estudar vulnerabilidades. |
| **enum4linux** | Enumeração de informações relacionadas ao serviço SMB. |
| **VirtualBox** | Criação e execução das máquinas virtuais. |

---

## 🖥️ 3. Configuração do Laboratório

O ambiente foi configurado utilizando duas máquinas virtuais:

| Configuração | Descrição |
|:---|:---|
| Atacante | Kali Linux |
| Alvo | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Host-only |
| IP do alvo | `192.168.56.101` |

A configuração Host-only permitiu a comunicação entre as máquinas virtuais por meio de uma rede isolada, sem a necessidade de expor os testes à rede externa.

---

## 💻 4. Comandos e Experimentos

### 4.1. Identificação do endereço IP

Na máquina Metasploitable 2, foi utilizado:

```bash
ip a
```

O comando permite visualizar as interfaces de rede e identificar os endereços IP configurados na máquina.

### 4.2. Teste de conectividade

No Kali Linux, foi utilizado:

```bash
ping -c 3 192.168.56.101
```

O objetivo foi verificar a comunicação entre a máquina atacante e a máquina alvo.

**Resultado:** foram recebidas respostas da máquina de destino, confirmando a conectividade entre as máquinas virtuais.

### 4.3. Identificação de portas e serviços com Nmap

Comando utilizado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

**O que cada parâmetro faz:**

- `nmap`: inicia a ferramenta de análise de rede.
- `-sV`: identifica versões dos serviços encontrados.
- `-p`: especifica as portas que serão analisadas.
- `192.168.56.101`: endereço IP da máquina alvo.

**Resultado:** foram identificadas portas abertas e serviços disponíveis, incluindo FTP, SSH, HTTP e SMB.

### 4.4. Criação dos arquivos de usuários e senhas

Foram preparados arquivos de texto para armazenar possíveis nomes de usuários e senhas utilizados nos testes de autenticação.

- `usuarios.txt`: arquivo contendo possíveis nomes de usuários.
- `wordlist.txt`: arquivo contendo possíveis senhas.

Esses arquivos foram utilizados como listas de referência nos experimentos com a ferramenta Medusa.

### 4.5. Teste de autenticação no FTP com Medusa

Comando utilizado:

```bash
medusa -h 192.168.56.101 -u msfadmin -P wordlist.txt -M ftp
```

**O que cada parâmetro faz:**

- `medusa`: inicia a ferramenta.
- `-h`: informa o endereço do alvo.
- `-u`: define o nome do usuário.
- `-P`: indica o arquivo contendo a lista de senhas.
- `-M ftp`: seleciona o módulo de autenticação FTP.

**Resultado:** foi realizado um teste controlado de autenticação no serviço FTP, utilizando um usuário e uma lista de senhas no ambiente de laboratório.

### 4.6. Estudo de autenticação no DVWA

O DVWA (*Damn Vulnerable Web Application*) foi utilizado para estudar o comportamento de formulários de autenticação em aplicações web.

Durante o experimento, foram realizadas tentativas controladas de login e observadas as respostas da aplicação por meio das ferramentas de desenvolvedor do navegador.

**Resultado:** foi possível observar uma tentativa de autenticação malsucedida e analisar informações da requisição HTTP na aba Network do navegador.

### 4.7. Enumeração de usuários e compartilhamentos SMB

Comando utilizado:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

**O que cada parte faz:**

- `enum4linux`: ferramenta de enumeração de informações SMB.
- `-a`: executa um conjunto amplo de verificações.
- `192.168.56.101`: endereço IP da máquina alvo.
- `|`: encaminha a saída do comando.
- `tee`: exibe o resultado no terminal e também salva em um arquivo.
- `enum4_output.txt`: arquivo utilizado para armazenar a saída.

**Resultado:** foi possível visualizar informações relacionadas aos usuários e identificadores RID encontrados durante a enumeração.

### 4.8. Password Spraying no SMB

Comando utilizado:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -p senha_teste -M smbnt
```

**O que cada parâmetro faz:**

- `medusa`: inicia a ferramenta.
- `-h`: informa o endereço do alvo.
- `-U`: indica o arquivo contendo possíveis usuários.
- `-p`: define uma senha utilizada no teste.
- `-M smbnt`: seleciona o módulo de autenticação SMB NT.

**Resultado:** foi realizado um teste controlado utilizando uma senha contra diferentes usuários, demonstrando o conceito de Password Spraying.

---

## 📸 5. Registros dos Experimentos

As capturas abaixo documentam as principais etapas realizadas durante a configuração e execução do laboratório.

### 5.1. Identificação do IP — Metasploitable 2

![Identificação do IP da máquina Metasploitable 2](images/01-ip-metasploitable.png)

*Utilização do comando `ip a` para identificar o endereço IP da máquina alvo.*

### 5.2. Teste de conectividade — Ping

![Teste de conectividade entre as máquinas](images/02-teste-conectividade-ping.png)

*Verificação da comunicação entre Kali Linux e Metasploitable 2 utilizando o comando ping.*

### 5.3. Análise de autenticação — DVWA

![Análise de autenticação no DVWA](images/03-analise-login-dvwa.png)

*Visualização de uma tentativa de login malsucedida e análise da requisição HTTP pela aba Network do navegador.*

### 5.4. Identificação de serviços — Nmap

![Identificação de portas e serviços com Nmap](images/04-enumeracao-servicos-nmap.png)

*Análise das portas abertas e identificação dos serviços disponíveis na máquina alvo.*

### 5.5. Enumeração de usuários — SMB

![Resultado da enumeração SMB](images/05-enumeracao-usuarios-smb.png)

*Visualização dos usuários e identificadores RID encontrados durante a enumeração com enum4linux.*

---

## 🛡️ 6. Medidas de Prevenção

Para reduzir os riscos de ataques de força bruta e Password Spraying, algumas medidas de segurança são fundamentais:

| Medida | Finalidade |
|:---|:---|
| Senhas fortes | Dificultar tentativas de descoberta de credenciais. |
| MFA | Adicionar uma camada extra de autenticação. |
| Limite de tentativas | Reduzir tentativas excessivas de login. |
| Bloqueio temporário | Impedir novas tentativas após várias falhas. |
| Monitoramento de logs | Identificar atividades suspeitas. |
| Desativação de serviços | Reduzir a superfície de ataque. |
| Restrição de acesso | Limitar conexões por endereço IP. |
| Atualizações | Corrigir vulnerabilidades conhecidas. |

---

## 📚 7. Aprendizados e Conclusão

A realização deste projeto proporcionou conhecimentos práticos sobre ataques de força bruta e Password Spraying, além da utilização de ferramentas importantes para a área de Segurança da Informação.

Com o Kali Linux, Metasploitable 2, DVWA, Nmap, Medusa e enum4linux, foi possível estudar serviços vulneráveis, analisar processos de autenticação e compreender como funciona a enumeração de informações em um ambiente controlado.

O projeto também reforçou a importância da utilização de senhas seguras, autenticação multifator, monitoramento de registros e controle de tentativas de acesso.

---

## 📖 8. Referências

- [Kali Linux — Documentação Oficial](https://www.kali.org/docs/)
- [Medusa — GitHub](https://github.com/jmk-foofus/medusa)
- [Metasploitable 2 — SourceForge](https://sourceforge.net/projects/metasploitable/)
- [DVWA — GitHub](https://github.com/digininja/DVWA)
- [Nmap — Documentação Oficial](https://nmap.org/book/man.html)
- [enum4linux — GitHub](https://github.com/CiscoCXSecurity/enum4linux)
- [GitHub — Markdown](https://docs.github.com/pt/get-started/writing-on-github)
- [ChatGPT — OpenAI](https://chatgpt.com/) — Auxílio na organização, elaboração e formatação da documentação do projeto.

---

**Projeto desenvolvido para fins educacionais como prática de Segurança da Informação.**

Todos os testes foram realizados em ambiente de laboratório controlado.
