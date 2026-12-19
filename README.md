1. Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático de cibersegurança da DIO. O objetivo foi estudar ataques de força bruta (Brute Force) e pulverização de senhas (Password Spraying), utilizando a ferramenta Medusa em um ambiente de laboratório controlado.

Todos os testes foram realizados em máquinas virtuais próprias, com finalidade educacional.

2. Objetivos

Compreender o funcionamento de ataques de força bruta.
Aprender a utilizar a ferramenta Medusa.
Identificar serviços disponíveis em uma máquina vulnerável.
Realizar testes controlados nos serviços FTP, SMB e em aplicação web.
Conhecer medidas de prevenção contra esses ataques.

3. Ferramentas utilizadas
Kali Linux: sistema operacional utilizado para executar os testes.
Metasploitable 2: máquina vulnerável utilizada como alvo.
Medusa: ferramenta utilizada para testar autenticações.
Nmap: ferramenta utilizada para identificar portas abertas e serviços.
DVWA: aplicação web utilizada para estudar vulnerabilidades.
VirtualBox: programa utilizado para criar e executar as máquinas virtuais.

4. Configuração do laboratório
O ambiente foi configurado com duas máquinas virtuais:
Atacante: Kali Linux.
Alvo: Metasploitable 2 sourceforge.
Rede: Host-only.
IP da máquina alvo: 192.168.56.101.
A configuração Host-only permitiu a comunicação entre as máquinas virtuais em uma rede isolada.

5. Comandos utilizados
5.1. Identificação do IP
Metasploitable 2:
ip a

5.2. Teste de conectividade
Para verificar a comunicação com a máquina alvo:
ping -c 4 192.168.56.101
Resultado: o comando foi utilizado para verificar se a máquina alvo estava acessível pela rede virtual.

5.3. Identificação de serviços com Nmap
nmap -sV 192.168.56.101
Resultado: foi realizada a identificação de portas abertas e serviços disponíveis na máquina alvo, auxiliando na escolha dos serviços para os testes.

5.4. Criar dois arquivos
criar um arquivo para os possíveis usuários () 
criar um arquivo para as possíveis senhas   ()
5.4.1 Teste FTP com Medusa
medusa -h 192.168.56.101 -u msfadmin -P wordlist.txt -M ftp
Resultado: foi realizado um teste controlado de autenticação no serviço FTP, utilizando um usuário e uma lista de senhas.

5.5. Teste de autenticação no DVWA
O DVWA foi utilizado para estudar o comportamento de formulários de autenticação diante de tentativas de login.
Foram realizadas tentativas controladas e observadas as respostas da aplicação.
Resultado: a atividade permitiu analisar o processo de autenticação e compreender como formulários vulneráveis podem ser explorados em um ambiente de laboratório.

5.6. Enumeração de Usuários e Compartilhamentos SMB
enum4linux -a 192.168.56.102 | tee enum4_output.txt
O que cada parte faz:
enum4linux: ferramenta de enumeração SMB.
-a: executa um conjunto amplo de verificações.
192.168.56.102: IP da máquina alvo.
|: encaminha a saída do comando.
tee: mostra o resultado no terminal e grava em um arquivo.
enum4_output.txt: nome do arquivo que armazenará o resultado.
Resultado: você terá a saída da enumeração exibida no terminal e salva em um arquivo de tex

5.7. Password Spraying no SMB
medusa -h 192.168.56.101 -U usuarios.txt -p senha_teste -M smbnt
Resultado: foi realizado um teste controlado utilizando uma senha contra diferentes usuários, demonstrando o conceito de Password Spraying.

6. Medidas de prevenção
Para reduzir os riscos de ataques de força bruta, algumas medidas de segurança são recomendadas:
Utilizar senhas fortes e exclusivas.
Implementar autenticação multifator (MFA).
Limitar a quantidade de tentativas de login.
Aplicar bloqueios temporários após várias tentativas incorretas.
Monitorar registros de autenticação (logs).
Desativar serviços desnecessários.
Restringir o acesso aos serviços por endereço IP.
Manter sistemas e serviços atualizados.

7. Conclusão

A realização deste projeto proporcionou conhecimentos práticos sobre ataques de força bruta e Password Spraying, além da utilização de ferramentas importantes para a área de segurança da informação.
Com o Kali Linux, Metasploitable 2, DVWA, Nmap e Medusa, foi possível estudar serviços vulneráveis, analisar processos de autenticação e compreender a importância de medidas preventivas.
O projeto reforçou a importância de senhas seguras, autenticação multifator, monitoramento e controle de tentativas de acesso para proteger sistemas contra acessos não autorizados.

8. Referências
Kali Linux
Medusa - GitHub
Metasploitable 2 sourceforge
DVWA - GitHub
Nmap
ChatGpt - Guia de Markdown

Projeto desenvolvido para fins educacionais como prática de segurança da informação.
