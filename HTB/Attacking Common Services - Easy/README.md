1. Reconhecimento e enumeração inicial
Iniciei a máquina verificando a conectividade com o alvo por meio do ping, confirmando que o host 10.129.203.7 estava ativo.

Em seguida, configurei a resolução local do domínio inlanefreight.htb no arquivo /etc/hosts, permitindo acessar o alvo pelo hostname.

Realizei uma varredura com Nmap utilizando detecção de serviços e versões:
nmap -sSCV -T4 inlanefreight.htb


Identifiquei os seguintes serviços expostos:
Porta	Serviço	Informação identificada
21	FTP	Core FTP Server 2.0
25	SMTP	hMailServer
80	HTTP	Apache 2.4.53 / XAMPP
443	HTTPS	Core FTP HTTPS Server
587	SMTP	hMailServer
3306	MySQL	MariaDB 10.4.24
3389	RDP	Microsoft Terminal Services
A identificação dos serviços indicou que o alvo utilizava Windows, com hostname WIN-EASY.
2. Enumeração DNS
Tentei identificar possíveis subdomínios e registros DNS por meio de transferência de zona:
dig AXFR inlanefreight.htb


A transferência de zona falhou.

Posteriormente, utilizei o SubBrute para realizar enumeração de subdomínios com listas de palavras e resolvers:
./subbrute.py -p inlanefreight.htb -s ./names.txt -r ./resolvers.txt


Durante a execução, encontrei problemas relacionados à ausência de nameservers válidos na lista de resolvers, ocasionando um erro de índice (IndexError).
3. Enumeração de usuários SMTP
Continuei a investigação analisando o serviço SMTP, utilizando a ferramenta smtp-user-enum para verificar usuários válidos no domínio.

Inicialmente, executei o comando no diretório incorreto e corrigi o caminho da wordlist.
smtp-user-enum -M RCPT -U users.list -D inlanefreight.htb -t 10.129.203.7


A enumeração identificou um usuário válido:
fiona@inlanefreight.htb


4. Ataque de força bruta com Hydra
Com o usuário identificado, utilizei o Hydra para testar possíveis credenciais nos serviços POP3 e SMTP.

Primeiramente, realizei tentativas utilizando uma wordlist menor, sem encontrar credenciais válidas.

Depois, direcionei os testes para o serviço SMTP utilizando a wordlist RockYou:
hydra -l fiona@inlanefreight.htb -P /usr/share/wordlists/rockyou.txt 10.129.203.7 smtp -v


Credenciais identificadas
O Hydra encontrou uma credencial válida para o serviço SMTP.
5. Teste de acesso POP3
Após identificar as credenciais, iniciei a investigação do serviço POP3, utilizando Telnet para estabelecer uma conexão com a porta 110:
telnet 10.129.203.7 110


Comecei a testar a autenticação utilizando o comando USER, mas interrompi a execução antes de concluir o processo.
6. Aprendizados e ferramentas utilizadas
Durante essa etapa, trabalhei com:
- Nmap: reconhecimento de portas e identificação de serviços.
- Dig: tentativa de transferência de zona DNS.
- SubBrute: enumeração de subdomínios.
- SMTP-User-Enum: identificação de usuários válidos.
- Hydra: testes de credenciais em serviços de autenticação.
- Telnet: interação direta com o serviço POP3.
Principal aprendizado: reforcei a importância de seguir uma metodologia estruturada de reconhecimento e enumeração, correlacionando informações de diferentes serviços para identificar possíveis caminhos de acesso.

Status desta máquina: reconhecimento, enumeração de serviços, identificação de usuário e descoberta de credencial SMTP realizados. A autenticação POP3 e as etapas de acesso inicial e pós-exploração ainda não estão documentadas nas anotações enviadas.
