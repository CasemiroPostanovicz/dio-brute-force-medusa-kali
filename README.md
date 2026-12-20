# Análise Prática e Registro: Força Bruta com Medusa e Kali Linux

Repositório criado para apresentação do desafio de projeto do bootcamp **Santander - Cibersegurança do Zero à prática (DIO)**.

> **Isenção de responsabilidade:** Este repositório documenta um laboratório isolado executado exclusivamente para fins de estudo (IP, conectividade, reconhecimento com Nmap e teste de força bruta em FTP com Medusa), além da análise conceitual dos cenários de DVWA e SMB e recomendações de defesa. Nenhum teste foi realizado contra sistemas reais ou sem permissão.

---

## Aviso Ético e Legal

Os instrumentos e métodos apresentados neste documento servem apenas para fins educacionais e de proteção. Realizar tentativas de login não autorizadas contra redes, sites ou servidores de terceiros é ilegal. Qualquer reprodução prática deve ocorrer somente em ambientes controlados e isolados de laboratório (como máquinas virtuais locais).

---

## Arquitetura do Laboratório

O laboratório executado utiliza duas máquinas virtuais no **Oracle VirtualBox** conectadas por uma rede **Host-Only (`VirtualBox Host-Only Ethernet Adapter`)**:

* **Kali Linux (Invasor):** sistema voltado para auditoria de segurança, utilizado para executar os testes com **Nmap** (`7.92`) e **Medusa** (`v2.2`).
* **Metasploitable 2 (Alvo vulnerável):** ambiente intencionalmente frágil (`Ubuntu 8.04`, kernel `2.6.24-16-server`) criado para prática de cibersegurança.

**Por que usar rede Host-Only?**
Porque ela cria uma rede privada somente entre as máquinas virtuais e o computador hospedeiro, isolando o alvo vulnerável da rede doméstica e da internet. Isso evita expor uma máquina propositalmente insegura a perigos externos e impede que tráfego de teste saia do laboratório.

---

## Etapa Prática Executada (com Evidências)

### 1. Identificação do IP do alvo (Metasploitable 2)

Após o boot e login no Metasploitable 2 (`msfadmin`), foi executado o comando `ip a` para identificar o endereço atribuído à interface `eth0` na rede isolada Host-Only:

* **IP identificado:** `192.168.56.102/24` (broadcast `192.168.56.255`)
* **MAC da interface `eth0`:** `08:00:27:82:d1:7f`

![IP do Metasploitable 2 na rede Host-Only](images/01-metasploitable-ip.png)

### 2. Teste de conectividade (Kali Linux → Metasploitable 2)

No terminal do Kali Linux, a comunicação direta na rede Host-Only foi validada com 15 pacotes ICMP:

```bash
ping -c 15 192.168.56.102
```

* **Resultado:** 15 pacotes transmitidos, 15 recebidos, **0% de perda** (`time 14276ms`).
* **Latência (`rtt`):** mínima `0.305 ms` | média `1.139 ms` | máxima `2.231 ms`.

![Teste de ping na rede Host-Only](images/02-ping-host-only.jpg)

### 3. Reconhecimento de portas e serviços (Nmap)

Para mapear a superfície de ataque do alvo, foi realizada a identificação de serviços e versões:

```bash
nmap -sV 192.168.56.102
```

A varredura (`Nmap 7.92`) foi concluída em **29,35 segundos** (`Host is up`, latência de `0.0032s`), identificando **977 portas fechadas** e **23 portas TCP abertas**, com destaque para os serviços relacionados ao desafio:

| Porta / Protocolo | Serviço | Versão / Observação identificada |
| :--- | :--- | :--- |
| `21/tcp` | FTP | `vsftpd 2.3.4` (utilizado no teste com Medusa) |
| `22/tcp` | SSH | `OpenSSH 4.7p1 Debian 8ubuntu1` |
| `23/tcp` | Telnet | `Linux telnetd` |
| `80/tcp` | HTTP | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` |
| `139/tcp` e `445/tcp` | SMB (`netbios-ssn`) | `Samba smbd 3.X - 4.X` (`workgroup: WORKGROUP`) |
| `2121/tcp` | FTP | `ProFTPD 1.3.1` |
| `3306/tcp` e `5432/tcp` | Bancos de dados | `MySQL 5.0.51a` e `PostgreSQL 8.3.0 - 8.3.7` |
| `8180/tcp` | HTTP | `Apache Tomcat/Coyote JSP engine 1.1` |

*(Outras portas identificadas no print incluem `25/tcp` SMTP, `53/tcp` DNS, `111/tcp` rpcbind, `512–514/tcp` r-services, `1099/tcp` Java RMI, `1524/tcp` bindshell, `2049/tcp` NFS, `5900/tcp` VNC, `6000/tcp` X11, `6667/tcp` UnrealIRCd e `8009/tcp` AJP13.)*

![Serviços identificados com Nmap](images/03-nmap-servicos.jpg)

### 4. Teste de força bruta em FTP (Medusa)

O protocolo **FTP** tradicional não cifra credenciais nem dados em trânsito, tornando-o um alvo clássico quando combinado a senhas fracas ou contas padrão.

O **Medusa** (`v2.2`) foi executado a partir do diretório pessoal do Kali com os parâmetros:

* `-h`: endereço IP do alvo (`192.168.56.102`)
* `-u`: nome de usuário único (`msfadmin`)
* `-P`: arquivo de wordlist com 11 senhas (`senhas_teste.txt` — cópia didática em `wordlists/senhas_teste.txt` neste repositório)
* `-M`: módulo do serviço testado (`ftp`)

```bash
medusa -h 192.168.56.102 -u msfadmin -P senhas_teste.txt -M ftp
```

Na execução registrada, o Medusa testou as senhas em sequência (`Admin123`, `123456`, `admin`, `senha`, `password` e `msfadmin`) e validou a credencial na **6ª de 11 tentativas**:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]
```

![Resultado do teste de força bruta em FTP com Medusa](images/04-medusa-ftp.jpg)

---

## Cenários Adicionais Estudados (Conceitual)

Além da validação prática em FTP, os dois cenários abaixo (cujos serviços também apareceram abertos no Nmap) foram estudados de forma conceitual:

### Formulário Web (DVWA)

A **DVWA (Damn Vulnerable Web Application)** permite praticar testes em formulários de login HTTP em diferentes níveis de segurança. Nesse cenário, o fluxo envolve:

1. Analisar como o formulário envia credenciais (geralmente requisição `POST`, nomes dos campos de usuário/senha e cookies ou tokens de sessão).
2. Identificar uma **string de falha** (ex.: mensagem de login incorreto) para que o Medusa diferencie tentativas falhas de logins válidos.
3. Configurar o módulo HTTP (`-M http`), cujas opções exatas podem ser consultadas no Kali com `medusa -M http -q`.

### Password Spraying em SMB

A diferença principal entre as abordagens estudadas é:

* **Brute Force tradicional:** testa **muitas senhas** em **um único usuário** (gera mais ruído e costuma bloquear a conta rapidamente).
* **Password Spraying:** testa **poucas senhas comuns** contra **uma lista grande de usuários**, reduzindo a chance de disparar bloqueio automático (*account lockout*) em ambientes corporativos.

No serviço **SMB** (portas `139/tcp` e `445/tcp`), o módulo `smbnt` pode ser utilizado em laboratório combinando uma lista de usuários (`-U`) com uma senha candidata única (`-p`):

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios_teste.txt -p SenhaTeste123 -M smbnt
```

---

## Wordlists Didáticas

*Wordlists* são arquivos de texto simples contendo uma palavra por linha (usuários ou senhas prováveis) usados para testar a robustez de credenciais. A pasta [`/wordlists`](wordlists/) armazena a lista curta (`senhas_teste.txt`) utilizada no teste em FTP neste repositório.

---

## Medidas de Prevenção e Mitigação

| Serviço / Vetor | Principal Risco | Como Proteger na Prática |
| :--- | :--- | :--- |
| **FTP** | Credenciais em texto claro e tentativas ilimitadas | Substituir por **SFTP** ou **FTPS**; desabilitar acesso anônimo; usar autenticação por chave; restringir IPs por firewall. |
| **Aplicações Web (Login)** | Automação de tentativas em formulários | Implementar **rate limiting**, bloqueio temporário por IP/conta (ex.: Fail2ban), **MFA (autenticação multifator)**, CAPTCHA após falhas e hashing seguro de senhas no servidor. |
| **SMB** | Password spraying, enumeração e acesso lateral | Desativar **SMBv1**; exigir senhas longas e únicas; aplicar política de bloqueio inteligente de contas; segmentar a rede e restringir a porta 445 via firewall. |
| **Geral (Todos)** | Senhas fracas, serviços legados e falta de visibilidade | Desativar serviços desnecessários (como Telnet/r-services), adotar gerenciadores de senhas, aplicar **menor privilégio** e monitorar logs de falhas de login. |

---

## Reflexões e Aprendizados

* O que mais me chamou a atenção ao rodar o laboratório foi ver na prática como o Nmap expôs 23 portas TCP abertas no Metasploitable 2 em menos de 30 segundos, incluindo serviços antigos e inseguros como Telnet e FTP. 
* Ver o Medusa validar a senha padrão `msfadmin` na 6ª de 11 tentativas no FTP deixou muito claro como credenciais fracas ou previsíveis não resistem nem a uma wordlist pequena. 
* Na parte conceitual, o ponto que considerei mais relevante foi entender a diferença entre Brute Force tradicional e Password Spraying, já que o segundo reduz o risco de bloquear contas ao testar poucas senhas comuns em vários usuários. 
* Entre as medidas defensivas, considero essenciais a autenticação multifator (MFA), o uso de senhas fortes e únicas com gerenciador, o rate limiting e o monitoramento constante dos logs de falha de login.

---

## Referências

* Kali Linux – Documentação Oficial
* DVWA – Damn Vulnerable Web Application
* Medusa – Documentação e manual (`medusa -h` / `medusa -d`)
* Nmap – Manual Oficial
* Bootcamp Santander - Cibersegurança do Zero à prática (DIO)
