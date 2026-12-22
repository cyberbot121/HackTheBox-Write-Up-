# Hack The Box — Cap

**Difficulty:** Easy  
**Operating System:** Linux — Ubuntu 20.04.2 LTS  
**Target IP:** `10.129.244.29`

---

# 🇧🇷 Português

## 1. Reconhecimento e enumeração

Iniciei o laboratório realizando uma varredura com Nmap para identificar as portas abertas e os serviços disponíveis no alvo.

```bash
nmap -sSVC -T4 10.129.244.29
```

O resultado identificou três portas TCP abertas:

| Porta | Serviço | Versão / Informação |
|---|---|---|
| 21/tcp | FTP | vsftpd 3.0.3 |
| 22/tcp | SSH | OpenSSH 8.2p1 Ubuntu |
| 80/tcp | HTTP | Gunicorn — Security Dashboard |

O TTL observado durante o reconhecimento também era compatível com um sistema Linux.

## 2. Enumeração da aplicação web

Ao acessar o serviço HTTP pela porta 80, encontrei uma aplicação chamada **Security Dashboard**.

Durante a navegação, observei que, após executar um Security Snapshot, a aplicação redirecionava para um endereço no formato:

```text
/data/[id]
```

Esse comportamento chamou minha atenção, pois o identificador presente na URL poderia permitir acessar diferentes capturas de tráfego.

## 3. Enumeração com Burp Suite Intruder

Utilizei o Burp Suite para interceptar a requisição e enviar o parâmetro de identificação da captura para o Intruder.

Configurei uma sequência numérica de `0` a `1000`, testando diferentes identificadores.

Durante a análise dos resultados, observei:

- Código de resposta HTTP `200 OK`;
- Diferenças no tamanho das respostas (*Response Length*);
- Respostas com conteúdos distintos para diferentes identificadores.

A enumeração permitiu identificar a captura de **ID 0**, que continha informações sensíveis.

Essa situação caracteriza uma vulnerabilidade de controle de acesso do tipo **IDOR (Insecure Direct Object Reference)**, pois foi possível acessar dados de outras capturas alterando diretamente o identificador do recurso.

## 4. Análise do PCAP com Wireshark

Após identificar a captura de ID `0`, analisei o arquivo PCAP utilizando o Wireshark.

Durante a inspeção do tráfego, identifiquei comunicações utilizando o protocolo FTP.

A captura revelou credenciais transmitidas sem criptografia, incluindo a senha associada ao usuário `nathan`.

Esse achado foi importante porque as credenciais estavam expostas no tráfego de rede em texto claro (*plaintext*).

## 5. Acesso inicial — FTP

Com as credenciais encontradas no PCAP, tentei autenticar no serviço FTP.

```bash
ftp 10.129.244.29
```

Após realizar a autenticação, consegui acessar o serviço e visualizar os arquivos disponíveis.

Entre eles, encontrei o arquivo:

```text
user.txt
```

Realizei o download:

```bash
get user.txt
```

A leitura do arquivo revelou a primeira flag do laboratório.

**User Flag:**

```text
677b820f3dfa4166fac7c5c197393be4
```

## 6. Acesso via SSH — Reutilização de credenciais

Após obter a senha FTP do usuário `nathan`, decidi testar a mesma combinação de credenciais no serviço SSH.

```bash
ssh nathan@10.129.244.29
```

A autenticação foi bem-sucedida.

Isso confirmou a reutilização da mesma senha entre os serviços FTP e SSH, permitindo obter acesso direto ao sistema operacional.

Esse comportamento é conhecido como **Credential Reuse** e representa um risco de segurança quando uma credencial exposta em um serviço também é válida em outros serviços.

## 7. Enumeração local e escalada de privilégios

Após obter acesso ao sistema como `nathan`, comecei a verificar as permissões disponíveis.

Primeiro, executei:

```bash
sudo -l
```

O resultado indicou que o usuário não possuía permissões para executar comandos com sudo.

Em seguida, procurei por binários com Linux Capabilities:

```bash
getcap -r / 2>/dev/null
```

Entre os resultados, encontrei:

```text
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
```

A capability `cap_setuid` permite que o processo altere seu UID. Nesse caso, o interpretador Python possuía uma permissão especial que poderia ser utilizada para obter privilégios elevados.

Inicialmente, executei:

```bash
python3 -c 'import os; os.execl("/bin/sh", "sh")'
```

O shell foi iniciado, mas ainda estava sendo executado como o usuário `nathan`.

Depois, utilizei o método `os.setuid(0)` para alterar o UID do processo para zero antes de iniciar o shell:

```bash
python3 -c 'import os; os.setuid(0); os.execl("/bin/sh", "sh")'
```

Com a alteração, consegui obter um shell com privilégios de root.

Confirmei o acesso:

```bash
whoami
```

Resultado:

```text
root
```

## 8. Captura da Root Flag

Após obter privilégios de root, acessei o diretório `/root` e consultei o arquivo `root.txt`.

```bash
cat /root/root.txt
```

**Root Flag:**

```text
35e60deddd57e9873da4d699fe1c913f
```

---

## 9. Principais vulnerabilidades e aprendizados

| Vulnerabilidade / Técnica | Aprendizado |
|---|---|
| IDOR | Alteração de identificadores permitiu acessar capturas de outros usuários. |
| FTP sem criptografia | Credenciais foram expostas em texto claro no tráfego de rede. |
| Credential Reuse | A senha FTP também permitiu autenticação via SSH. |
| Linux Capabilities | A capability `cap_setuid` do Python permitiu a escalada de privilégios. |

### Ferramentas utilizadas

- Nmap
- Burp Suite Intruder
- Wireshark
- FTP Client
- SSH
- Linux Capabilities
- Python 3

### Conclusão

A máquina Cap demonstrou como falhas aparentemente independentes podem ser encadeadas para comprometer um sistema.

O processo começou com a identificação de uma falha de controle de acesso na aplicação web. A enumeração de capturas permitiu localizar um arquivo PCAP contendo credenciais FTP expostas em texto claro.

A reutilização dessas credenciais possibilitou o acesso via SSH. Por fim, a identificação de uma configuração insegura de Linux Capabilities no Python permitiu a escalada de privilégios até root.

O laboratório reforçou a importância de controles de autorização adequados, criptografia na transmissão de dados, políticas de senhas e revisão das permissões especiais concedidas aos binários do sistema.

---

# 🇺🇸 English

## 1. Reconnaissance and Enumeration

I started the lab by performing an Nmap scan to identify open ports and available services on the target.

```bash
nmap -sSVC -T4 10.129.244.29
```

The scan identified three open TCP ports:

| Port | Service | Version / Information |
|---|---|---|
| 21/tcp | FTP | vsftpd 3.0.3 |
| 22/tcp | SSH | OpenSSH 8.2p1 Ubuntu |
| 80/tcp | HTTP | Gunicorn — Security Dashboard |

The observed TTL was also consistent with a Linux system.

## 2. Web Application Enumeration

After accessing the HTTP service on port 80, I found an application named **Security Dashboard**.

While navigating the application, I noticed that after generating a Security Snapshot, it redirected to a URL following this pattern:

```text
/data/[id]
```

This behavior caught my attention because the identifier in the URL could potentially allow access to different traffic captures.

## 3. Enumeration with Burp Suite Intruder

I used Burp Suite to intercept the request and send the capture identifier parameter to Intruder.

I configured a numeric sequence from `0` to `1000` to test different identifiers.

While analyzing the results, I observed:

- HTTP response status `200 OK`;
- Different response lengths;
- Different response contents for certain identifiers.

The enumeration allowed me to identify capture **ID 0**, which contained sensitive information.

This behavior represents an **IDOR (Insecure Direct Object Reference)** vulnerability, as I could access other captures by directly modifying the resource identifier.

## 4. PCAP Analysis with Wireshark

After identifying capture ID `0`, I analyzed the PCAP file using Wireshark.

During traffic inspection, I identified communications using the FTP protocol.

The capture revealed credentials transmitted without encryption, including the password associated with the `nathan` user.

This finding was significant because the credentials were exposed in plaintext network traffic.

## 5. Initial Access — FTP

Using the credentials discovered in the PCAP, I attempted to authenticate to the FTP service.

```bash
ftp 10.129.244.29
```

After successfully authenticating, I accessed the service and inspected the available files.

I found the following file:

```text
user.txt
```

I downloaded it using:

```bash
get user.txt
```

Reading the file revealed the first lab flag.

**User Flag:**

```text
677b820f3dfa4166fac7c5c197393be4
```

## 6. SSH Access — Credential Reuse

After obtaining the FTP password for the `nathan` user, I decided to test the same credentials against the SSH service.

```bash
ssh nathan@10.129.244.29
```

Authentication was successful.

This confirmed that the same password was reused across FTP and SSH, allowing me to obtain direct access to the operating system.

This behavior is known as **Credential Reuse** and represents a security risk when credentials exposed through one service are also valid on other services.

## 7. Local Enumeration and Privilege Escalation

After gaining access as `nathan`, I started checking the available permissions.

First, I ran:

```bash
sudo -l
```

The output indicated that the user was not allowed to execute commands through sudo.

Next, I searched for binaries with Linux Capabilities:

```bash
getcap -r / 2>/dev/null
```

Among the results, I found:

```text
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
```

The `cap_setuid` capability allows a process to change its UID. In this case, the Python interpreter had a special permission that could be leveraged to obtain elevated privileges.

Initially, I executed:

```bash
python3 -c 'import os; os.execl("/bin/sh", "sh")'
```

The shell started, but it was still running as the `nathan` user.

I then used `os.setuid(0)` to change the process UID to zero before starting the shell:

```bash
python3 -c 'import os; os.setuid(0); os.execl("/bin/sh", "sh")'
```

This allowed me to obtain a shell with root privileges.

I confirmed the access by running:

```bash
whoami
```

Output:

```text
root
```

## 8. Root Flag

After obtaining root privileges, I accessed the `/root` directory and read the `root.txt` file.

```bash
cat /root/root.txt
```

**Root Flag:**

```text
35e60deddd57e9873da4d699fe1c913f
```

---

## 9. Main Vulnerabilities and Lessons Learned

| Vulnerability / Technique | Key Takeaway |
|---|---|
| IDOR | Modifying resource identifiers allowed access to other users' captures. |
| Unencrypted FTP | Credentials were exposed in plaintext network traffic. |
| Credential Reuse | The FTP password also allowed SSH authentication. |
| Linux Capabilities | Python's `cap_setuid` capability enabled privilege escalation. |

### Tools Used

- Nmap
- Burp Suite Intruder
- Wireshark
- FTP Client
- SSH
- Linux Capabilities
- Python 3

### Conclusion

The Cap machine demonstrated how seemingly independent security weaknesses can be chained together to compromise a system.

The process started with an access control vulnerability in the web application. Enumerating the available captures led to a PCAP file containing FTP credentials transmitted in plaintext.

Credential reuse enabled SSH access. Finally, identifying an insecure Linux Capabilities configuration on the Python binary allowed privilege escalation to root.

This lab reinforced the importance of proper authorization controls, encrypted data transmission, strong password policies, and careful auditing of special permissions assigned to system binaries.
