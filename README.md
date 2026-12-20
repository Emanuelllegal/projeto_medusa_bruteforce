# 🔐 Laboratório de Brute Force e Enumeração com Medusa

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte dos estudos práticos de cibersegurança, utilizando um ambiente virtual controlado para compreender técnicas de enumeração de serviços e testes de autenticação.

O laboratório utiliza o Kali Linux como máquina de análise e o Metasploitable 2 como máquina de destino vulnerável, permitindo a prática de ferramentas como Nmap, Medusa e enum4linux.

O objetivo é compreender o funcionamento dessas ferramentas, identificar serviços disponíveis e estudar a importância de senhas seguras e mecanismos de proteção contra acessos não autorizados.

## 🎯 Objetivos

- Compreender o funcionamento de ferramentas de enumeração.
- Identificar portas e serviços disponíveis.
- Realizar testes de conectividade entre máquinas virtuais.
- Estudar técnicas de Brute Force e Password Spraying.
- Compreender a enumeração de informações SMB.
- Documentar os procedimentos realizados no laboratório.

## 🖥️ Ambiente utilizado

| Componente | Descrição |
|---|---|
| Máquina de análise | Kali Linux |
| Máquina de destino | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Host-Only / Rede interna |
| Ferramentas | Nmap, Medusa e enum4linux |

**Endereço IP do Metasploitable 2:** `192.168.56.101`

## 🛠️ Ferramentas utilizadas

- **Kali Linux:** distribuição Linux voltada para testes de segurança.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável para fins educacionais.
- **Nmap:** ferramenta utilizada para descoberta de hosts e identificação de portas e serviços.
- **Medusa:** ferramenta utilizada para estudar testes de autenticação.
- **enum4linux:** ferramenta utilizada para obter informações relacionadas ao serviço SMB.

## 🔎 Desenvolvimento do laboratório

### 1. Identificação do endereço IP

Inicialmente, foi identificado o endereço IP da máquina Metasploitable 2 por meio do comando:

```bash
ip a
```

![IP do Metasploitable 2](images/01-ip-metasploitable.png)

### 2. Teste de conectividade

Após identificar o endereço IP, foi realizado um teste de conectividade entre as máquinas virtuais utilizando o comando:

```bash
ping -c 3 192.168.56.101
```

![Teste de conectividade](images/02-teste-conectividade-ping.png)

### 3. Análise do DVWA

Foi realizada uma análise do ambiente DVWA, observando o funcionamento da aplicação e as requisições relacionadas ao processo de autenticação.

![Análise do DVWA](images/03-analise-login-dvwa.png)

### 4. Identificação de portas e serviços com Nmap

O Nmap foi utilizado para identificar portas abertas e serviços disponíveis na máquina de laboratório.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

A opção `-sV` permite identificar versões dos serviços encontrados.

![Varredura de portas com Nmap](images/04-enumeracao-servicos-nmap.png)

### 5. Testes de autenticação com Medusa

A ferramenta Medusa foi utilizada no ambiente controlado para estudar testes de autenticação em serviços de rede.

Exemplo de comando utilizado no laboratório:

```bash
medusa -h 192.168.56.101 -u msfadmin -P wordlist.txt -M ftp
```

Também foram estudados conceitos relacionados a Brute Force e Password Spraying, observando a importância de políticas de autenticação e proteção contra tentativas repetidas de acesso.

### 6. Enumeração SMB com enum4linux

Foi utilizada a ferramenta enum4linux para estudar a obtenção de informações relacionadas ao serviço SMB.

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

O comando `tee` permite exibir a saída no terminal e salvá-la simultaneamente no arquivo `enum4_output.txt`.

![Enumeração SMB com enum4linux](images/05-enumeracao-usuarios-smb.png)

## 🛡️ Importância da segurança

As atividades realizadas demonstram a importância de adotar medidas de proteção em ambientes de rede, como:

- Utilização de senhas fortes e exclusivas.
- Implementação de bloqueio ou limitação de tentativas de autenticação.
- Monitoramento de logs e atividades suspeitas.
- Restrição de serviços desnecessários.
- Atualização frequente dos sistemas.
- Controle adequado de permissões de acesso.

## 📚 Aprendizados

Durante a realização deste laboratório, foi possível desenvolver conhecimentos práticos sobre:

- Configuração e utilização de máquinas virtuais.
- Comunicação entre máquinas em uma rede controlada.
- Identificação de portas e serviços.
- Utilização de ferramentas de enumeração.
- Funcionamento de testes de autenticação.
- Importância de medidas preventivas em segurança da informação.

## 📖 Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa – GitHub](https://github.com/jmk-foofus/medusa)
- [Metasploitable 2 – Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Nmap](https://nmap.org/)
- [enum4linux – GitHub](https://github.com/CiscoCXSecurity/enum4linux)

---

**Projeto desenvolvido para fins educacionais, utilizando exclusivamente um ambiente virtual de laboratório controlado.**

---

**Projeto desenvolvido para fins educacionais como prática de Segurança da Informação.**

Todos os testes foram realizados em ambiente de laboratório controlado.
