# 🖥️ Hack The Box — InlaneFreight

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=black)
![OS](https://img.shields.io/badge/OS-Windows-blue?style=flat-square&logo=windows)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)

> Documentação prática dos procedimentos de reconhecimento, enumeração e exploração realizados durante o laboratório InlaneFreight.

---

## 📌 1. Informações da máquina

| Informação | Detalhes |
|---|---|
| Máquina | InlaneFreight |
| Plataforma | Hack The Box |
| Endereço IP | `10.129.203.7` |
| Sistema operacional | Windows |
| Hostname | WIN-EASY |
| Domínio | `inlanefreight.htb` |
| Dificuldade | Easy |

## 🔎 2. Reconhecimento inicial

Inicialmente, realizei um teste de conectividade utilizando o `ping`, confirmando que o host estava ativo.

```bash
ping 10.129.203.7
```

Em seguida, configurei a resolução local do domínio no arquivo `/etc/hosts`:

```bash
sudo nano /etc/hosts
```

Adicionei a seguinte entrada:

```text
10.129.203.7 inlanefreight.htb
```

## 🛰️ 3. Enumeração de portas e serviços

Utilizei o Nmap para identificar portas abertas, serviços e suas respectivas versões.

```bash
nmap -sSCV -T4 inlanefreight.htb
```

### Serviços identificados

| Porta | Serviço | Versão / Informação |
|---|---|---|
| 21 | FTP | Core FTP Server 2.0 |
| 25 | SMTP | hMailServer |
| 80 | HTTP | Apache 2.4.53 / XAMPP |
| 443 | HTTPS | Core FTP HTTPS Server |
| 587 | SMTP | hMailServer |
| 3306 | MySQL | MariaDB 10.4.24 |
| 3389 | RDP | Microsoft Terminal Services |

**Observações:**
- O serviço HTTP apresentou a página padrão do XAMPP.
- O HTTPS retornou `401 Unauthorized`, indicando autenticação HTTP Basic.
- O serviço RDP revelou informações do sistema Windows.
- O servidor SMTP disponibilizou os mecanismos de autenticação LOGIN e PLAIN.

## 🌐 4. Enumeração DNS

Tentei realizar uma transferência de zona DNS utilizando o Dig:

```bash
dig AXFR inlanefreight.htb
```

**Resultado:** transferência de zona recusada.

Posteriormente, utilizei o SubBrute para tentar identificar subdomínios:

```bash
./subbrute.py -p inlanefreight.htb -s ./names.txt -r ./resolvers.txt
```

Durante a execução, encontrei problemas relacionados à ausência de nameservers válidos na lista de resolvers, ocasionando um erro `IndexError`.

## 📧 5. Enumeração de usuários SMTP

Utilizei o SMTP-User-Enum para verificar usuários válidos no domínio.

```bash
smtp-user-enum -M RCPT -U users.list -D inlanefreight.htb -t 10.129.203.7
```

**Resultado:**

Foi identificado um usuário válido:

```text
fiona@inlanefreight.htb
```

Essa descoberta permitiu direcionar os próximos testes de autenticação para uma conta existente.

## 🔐 6. Testes de autenticação com Hydra

Após identificar o usuário, utilizei o Hydra para testar credenciais nos serviços POP3 e SMTP.

Primeiramente, realizei tentativas com uma wordlist menor:

```bash
hydra -l fiona@inlanefreight.htb -P pws.list 10.129.203.7 pop3 -v
```

Também testei autenticação SMTP:

```bash
hydra -l fiona@inlanefreight.htb -P pws.list 10.129.203.7 smtp -v
```

As primeiras tentativas não retornaram credenciais válidas.

Posteriormente, utilizei a wordlist RockYou:

```bash
hydra -l fiona@inlanefreight.htb -P /usr/share/wordlists/rockyou.txt 10.129.203.7 smtp -v
```

**Resultado:** identifiquei uma credencial válida para autenticação SMTP.

> Por segurança, não reproduzo a senha diretamente nesta documentação.

## 📬 7. Interação com POP3

Após identificar a credencial, iniciei a investigação do serviço POP3 utilizando Telnet:

```bash
telnet 10.129.203.7 110
```

Comecei a interação com o serviço utilizando o comando `USER`, mas interrompi a execução antes de concluir a autenticação.

## 🧰 8. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Nmap | Reconhecimento de portas e serviços |
| Ping | Verificação de conectividade |
| Dig | Enumeração DNS |
| SubBrute | Descoberta de subdomínios |
| SMTP-User-Enum | Enumeração de usuários SMTP |
| Hydra | Testes de credenciais |
| Telnet | Interação com POP3 |

## 📚 9. Aprendizados

Durante este laboratório, pratiquei diferentes técnicas de reconhecimento e enumeração em um ambiente Windows.

Os principais conhecimentos trabalhados foram:

- Identificação de serviços e versões com Nmap.
- Configuração de resolução local de domínios.
- Tentativas de transferência de zona DNS.
- Enumeração de subdomínios.
- Identificação de usuários válidos através do SMTP.
- Testes de autenticação utilizando Hydra.
- Interação direta com serviços de e-mail via Telnet.

**Principal aprendizado:** a correlação entre informações obtidas em diferentes serviços pode revelar caminhos para identificação de usuários e descoberta de credenciais, tornando a enumeração uma etapa fundamental durante um teste de intrusão.

---

## 📊 10. Progresso do laboratório

| Etapa | Status |
|---|---|
| Reconhecimento inicial | ✅ Concluído |
| Enumeração de portas | ✅ Concluído |
| Enumeração DNS | ⚠️ Parcial |
| Enumeração SMTP | ✅ Concluído |
| Identificação de credenciais | ✅ Concluído |
| Acesso inicial | ⏳ Pendente |
| Escalação de privilégios | ⏳ Pendente |
| Captura de flags | ⏳ Pendente |

---

*Writeup desenvolvido a partir da minha execução prática do laboratório Hack The Box — InlaneFreight.*
