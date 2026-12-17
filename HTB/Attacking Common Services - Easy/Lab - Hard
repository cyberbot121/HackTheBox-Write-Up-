# Hack The Box — Attacking Common Services - Hard

**Difficulty:** Hard  
**Target:** WIN-HARD  
**IP Address:** `10.129.203.10`  
**Operating System:** Windows Server  
**Focus:** Service Enumeration, SMB, Credential Discovery, RDP and Microsoft SQL Server

---

# 🇧🇷 Versão em Português

## 1. Introdução

Neste laboratório, trabalhei na enumeração e exploração dos serviços disponíveis em um servidor Windows. O objetivo foi identificar possíveis pontos de entrada, analisar os compartilhamentos SMB, localizar informações sensíveis e utilizar as credenciais encontradas para obter acesso ao sistema.

Durante a análise, identifiquei serviços como SMB, RDP e Microsoft SQL Server. A enumeração dos compartilhamentos revelou arquivos com informações e possíveis credenciais, que posteriormente foram testadas utilizando o Metasploit.

## 2. Reconhecimento inicial

Comecei verificando a conectividade com o alvo:

```bash
ping 10.129.203.10
```

O host respondeu normalmente, com TTL 127 e sem perda de pacotes.

Em seguida, realizei a varredura inicial com o Nmap:

```bash
nmap -sSCV -T4 10.129.203.10
```

### Serviços identificados

| Porta | Serviço | Informação |
|---|---|---|
| 135 | MSRPC | Microsoft Windows RPC |
| 445 | SMB | Microsoft-DS |
| 1433 | MSSQL | Microsoft SQL Server 2019 |
| 3389 | RDP | Microsoft Terminal Services |

A identificação do serviço na porta 1433 chamou minha atenção, pois indicava a presença do Microsoft SQL Server 2019.

Também observei que o SMB utilizava a versão 3.1.1 e que a assinatura estava habilitada, mas não era obrigatória.

As informações NTLM identificaram o nome do computador como `WIN-HARD`, com versão Windows `10.0.17763`.

Para complementar o reconhecimento, executei uma varredura de todas as portas TCP:

```bash
nmap -sS -T5 -p- 10.129.203.10
```

O resultado confirmou quatro portas abertas: 135, 445, 1433 e 3389.

## 3. Enumeração SMB

Com a porta 445 identificada, iniciei a enumeração dos compartilhamentos SMB.

Primeiro, tentei listar os compartilhamentos sem fornecer credenciais:

```bash
smbclient -N -L //10.129.203.10
```

A enumeração retornou os seguintes compartilhamentos:

- ADMIN$
- C$
- Home
- IPC$

O compartilhamento `Home` chamou minha atenção, pois poderia conter arquivos acessíveis sem autenticação.

Consegui estabelecer uma conexão diretamente com ele:

```bash
smbclient -N //10.129.203.10/Home
```

Após acessar o compartilhamento, encontrei os diretórios:

```text
HR
IT
OPS
Projects
```

O diretório `HR` não apresentou arquivos relevantes durante a verificação inicial.

Já dentro de `IT`, encontrei três diretórios associados a usuários:

```text
Fiona
John
Simon
```

### 3.1. Coleta de arquivos

Durante a enumeração, identifiquei alguns arquivos que poderiam conter informações úteis.

Em `IT/Simon`, encontrei:

```text
random.txt
```

Em `IT/Fiona`:

```text
creds.txt
```

Em `IT/John`:

```text
information.txt
notes.txt
secrets.txt
```

Utilizei o comando `get` do SMBClient para baixar os arquivos:

```bash
get random.txt
get creds.txt
get information.txt
get notes.txt
get secrets.txt
```

### 3.2. Análise dos arquivos

Após baixar os arquivos, comecei a analisar seu conteúdo em busca de credenciais e informações que pudessem ajudar nas próximas etapas.

O arquivo `secrets.txt` continha uma lista de possíveis senhas.

O arquivo `creds.txt` apresentava outra relação de possíveis credenciais do Windows.

Já o arquivo `random.txt` também continha sequências que poderiam ser utilizadas em testes de autenticação.

Um dos arquivos chamou atenção por apresentar as seguintes instruções:

```text
To do:
- Keep testing with the database.
- Create a local linked server.
- Simulate Impersonation.
```

Essas informações indicavam que o ambiente possuía uma relação com testes de banco de dados, servidores vinculados e impersonation.

Esse detalhe foi importante para direcionar a investigação para o SQL Server identificado anteriormente.

## 4. Organização da wordlist

Para facilitar os testes de autenticação, reuni as possíveis senhas encontradas nos arquivos.

Inicialmente, tentei combinar os arquivos utilizando nomes que não correspondiam aos arquivos baixados. Após corrigir os nomes, executei:

```bash
cat secrets.txt random.txt creds.txt > pass.txt
```

O arquivo `pass.txt` passou a reunir as possíveis senhas encontradas durante a enumeração SMB.

## 5. Teste de credenciais com Metasploit

Com a wordlist preparada, iniciei o Metasploit:

```bash
msfconsole
```

Pesquisei por módulos relacionados à autenticação SMB:

```text
search smb login
```

Encontrei o módulo:

```text
auxiliary/scanner/smb/smb_login
```

Selecionei o módulo:

```text
use 20
```

Verifiquei as opções disponíveis:

```text
show options
```

Configurei o usuário Fiona e o arquivo de senhas:

```text
set SMBUser Fiona
set PASS_FILE pass.txt
set RHOSTS 10.129.203.10
```

Executei o módulo:

```text
run
```

Após algumas tentativas, o Metasploit identificou uma combinação válida para o usuário Fiona.

Em seguida, alterei o usuário para John:

```text
set SMBUser John
run
```

O teste também identificou uma credencial válida para John.

As senhas foram encontradas por meio dos arquivos coletados no compartilhamento SMB. Por segurança, não estão reproduzidas neste documento.

## 6. Acesso remoto via RDP

Com as credenciais identificadas, comecei a testar o acesso remoto pela porta 3389.

Minha primeira tentativa foi:

```bash
xfreerdp /u:john /v:10.129.203.10
```

A conexão não foi estabelecida. Durante a tentativa, apareceram mensagens relacionadas ao Kerberos e à expiração da senha.

Também tentei especificar o domínio:

```bash
xfreerdp /v:10.129.203.10 /u:John /p:'[REDACTED]' /d:WIN-HARD /cert:ignore
```

O problema persistiu.

Depois, tentei utilizar o formato de usuário local e solicitar a senha pelo terminal:

```bash
xfreerdp /v:10.129.203.10 /u:'.\John' /from-stdin /cert:ignore /sec:nla
```

Essa tentativa também não funcionou.

Por fim, alterei o método de segurança para TLS:

```bash
xfreerdp /v:10.129.203.10 /u:'.\John' /from-stdin /cert:ignore /sec:tls
```

Dessa vez, a conexão foi estabelecida. A saída apresentou a inicialização do framebuffer gráfico e o carregamento dos canais do Remote Desktop.

Isso confirmou o acesso remoto ao ambiente Windows utilizando o usuário John.

## 7. Microsoft SQL Server

Durante o reconhecimento inicial, identifiquei o Microsoft SQL Server 2019 na porta 1433.

Além disso, o arquivo `information.txt` continha referências explícitas a:

- Testes com o banco de dados;
- Criação de um servidor vinculado local (*Linked Server*);
- Simulação de impersonation.

Essas informações indicavam que o banco de dados fazia parte do caminho de exploração do laboratório.

A flag obtida ao final do laboratório foi:

```text
HTB{46u$!n9_l!nk3d_$3rv3r$}
```

**Nota:** os comandos e a sequência exata utilizados na exploração do SQL Server não foram preservados nos registros disponíveis desta documentação.

## 8. Conclusão

Este laboratório demonstrou a importância de analisar os serviços expostos e não limitar a investigação apenas às portas identificadas inicialmente.

A enumeração SMB permitiu acessar arquivos sem autenticação, encontrar informações internas e montar uma wordlist com possíveis credenciais. Os testes realizados com o Metasploit confirmaram credenciais válidas para dois usuários, e uma delas permitiu estabelecer uma conexão RDP.

Outro ponto importante foi a identificação do SQL Server e das referências a Linked Servers e Impersonation nos arquivos encontrados.

### Principais aprendizados

- Reconhecimento de serviços com Nmap;
- Enumeração de compartilhamentos SMB;
- Acesso a compartilhamentos sem autenticação;
- Identificação e coleta de arquivos sensíveis;
- Construção de wordlists a partir de informações coletadas;
- Testes de autenticação SMB com Metasploit;
- Identificação de credenciais válidas;
- Acesso remoto utilizando FreeRDP;
- Identificação de possíveis caminhos de exploração envolvendo SQL Server, Linked Servers e Impersonation.

---

# 🇺🇸 English Version

## 1. Introduction

In this lab, I worked on enumerating and exploiting services exposed by a Windows server. The objective was to identify potential entry points, inspect SMB shares, locate sensitive information, and use the discovered credentials to gain access to the system.

During the assessment, I identified services such as SMB, RDP, and Microsoft SQL Server. SMB enumeration revealed files containing internal information and potential credentials, which I later tested using Metasploit.

## 2. Initial Reconnaissance

I started by checking connectivity to the target:

```bash
ping 10.129.203.10
```

The host responded successfully, with a TTL of 127 and no packet loss.

Next, I performed an initial Nmap scan:

```bash
nmap -sSCV -T4 10.129.203.10
```

### Identified Services

| Port | Service | Information |
|---|---|---|
| 135 | MSRPC | Microsoft Windows RPC |
| 445 | SMB | Microsoft-DS |
| 1433 | MSSQL | Microsoft SQL Server 2019 |
| 3389 | RDP | Microsoft Terminal Services |

The service running on port 1433 caught my attention because it indicated the presence of Microsoft SQL Server 2019.

I also observed that SMB was using version 3.1.1, with message signing enabled but not required.

NTLM information identified the computer as `WIN-HARD`, running Windows version `10.0.17763`.

To complement the initial reconnaissance, I performed a full TCP port scan:

```bash
nmap -sS -T5 -p- 10.129.203.10
```

The scan confirmed four open ports: 135, 445, 1433, and 3389.

## 3. SMB Enumeration

After identifying port 445, I started enumerating SMB shares.

First, I attempted to list available shares without providing credentials:

```bash
smbclient -N -L //10.129.203.10
```

The enumeration returned the following shares:

- ADMIN$
- C$
- Home
- IPC$

The `Home` share caught my attention because it could contain files accessible without authentication.

I successfully connected directly to it:

```bash
smbclient -N //10.129.203.10/Home
```

After accessing the share, I found the following directories:

```text
HR
IT
OPS
Projects
```

The `HR` directory did not contain relevant files during the initial inspection.

Inside `IT`, I found three user-related directories:

```text
Fiona
John
Simon
```

### 3.1. File Collection

During enumeration, I identified several files that could contain useful information.

Inside `IT/Simon`:

```text
random.txt
```

Inside `IT/Fiona`:

```text
creds.txt
```

Inside `IT/John`:

```text
information.txt
notes.txt
secrets.txt
```

I used the SMBClient `get` command to download the files:

```bash
get random.txt
get creds.txt
get information.txt
get notes.txt
get secrets.txt
```

### 3.2. File Analysis

After downloading the files, I inspected their contents for credentials and information that could help with the next steps.

The `secrets.txt` file contained a list of potential passwords.

The `creds.txt` file included another collection of possible Windows credentials.

The `random.txt` file also contained sequences that could be tested during authentication attempts.

One file stood out because it contained the following instructions:

```text
To do:
- Keep testing with the database.
- Create a local linked server.
- Simulate Impersonation.
```

This information suggested that the environment involved database testing, linked servers, and impersonation.

It was an important clue that helped direct the investigation toward the SQL Server identified during the initial scan.

## 4. Wordlist Preparation

To make authentication testing easier, I combined the potential passwords found in the downloaded files.

After correcting the filenames used in my initial attempt, I executed:

```bash
cat secrets.txt random.txt creds.txt > pass.txt
```

The resulting `pass.txt` file contained the potential passwords collected during SMB enumeration.

## 5. Credential Testing with Metasploit

With the wordlist prepared, I launched Metasploit:

```bash
msfconsole
```

I searched for SMB authentication modules:

```text
search smb login
```

I found the following module:

```text
auxiliary/scanner/smb/smb_login
```

I selected it:

```text
use 20
```

Then, I checked the available options:

```text
show options
```

I configured the Fiona username and the password list:

```text
set SMBUser Fiona
set PASS_FILE pass.txt
set RHOSTS 10.129.203.10
```

I executed the module:

```text
run
```

After several attempts, Metasploit identified a valid credential combination for Fiona.

Next, I changed the username to John:

```text
set SMBUser John
run
```

The test also identified a valid credential for John.

The passwords were discovered through the files collected from the SMB share. For security reasons, they are not disclosed in this document.

## 6. Remote Access via RDP

After identifying valid credentials, I started testing remote access through port 3389.

My first attempt was:

```bash
xfreerdp /u:john /v:10.129.203.10
```

The connection was unsuccessful. The output included Kerberos-related messages and a password expiration error.

I also tried specifying the domain:

```bash
xfreerdp /v:10.129.203.10 /u:John /p:'[REDACTED]' /d:WIN-HARD /cert:ignore
```

The issue persisted.

Next, I tried using the local account format and requesting the password through the terminal:

```bash
xfreerdp /v:10.129.203.10 /u:'.\John' /from-stdin /cert:ignore /sec:nla
```

This attempt was also unsuccessful.

Finally, I changed the security protocol to TLS:

```bash
xfreerdp /v:10.129.203.10 /u:'.\John' /from-stdin /cert:ignore /sec:tls
```

This time, the connection was established. The output showed the graphical framebuffer initialization and the loading of Remote Desktop channels.

This confirmed remote access to the Windows environment using the John account.

## 7. Microsoft SQL Server

During the initial reconnaissance, I identified Microsoft SQL Server 2019 running on port 1433.

Additionally, the `information.txt` file contained explicit references to:

- Further database testing;
- Creating a local linked server;
- Simulating impersonation.

These clues indicated that the database was part of the lab's exploitation path.

The flag obtained at the end of the lab was:

```text
HTB{46u$!n9_l!nk3d_$3rv3r$}
```

**Note:** The exact commands and sequence used to exploit SQL Server were not preserved in the available records for this documentation.

## 8. Conclusion

This lab demonstrated the importance of thoroughly examining exposed services instead of limiting the investigation to the initial port scan.

SMB enumeration provided access to files without authentication, exposed internal information, and allowed me to build a wordlist using the collected data. Metasploit confirmed valid credentials for two users, and one of those credentials allowed me to establish an RDP connection.

Another important aspect was identifying SQL Server and the references to Linked Servers and Impersonation found in the collected files.

### Key Takeaways

- Service reconnaissance with Nmap;
- SMB share enumeration;
- Accessing unauthenticated network shares;
- Identifying and collecting sensitive files;
- Building wordlists from collected information;
- SMB authentication testing with Metasploit;
- Identifying valid credentials;
- Remote access using FreeRDP;
- Identifying potential SQL Server exploitation paths involving Linked Servers and Impersonation.
