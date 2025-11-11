# Desafio de Segurança: Análise e Simulação de Ataques Brute Force

Este repositório documenta a realização de um projeto prático de cibersegurança, realizado durante um bootcamp da DIO, focado em ataques de _brute force_. Utilizando **Kali Linux** e a ferramenta **Medusa**, foram simulados ataques contra diferentes serviços em ambientes vulneráveis controlados (**DVWA** e **Metasploitable 2**).

## 🎯 Objetivos do Projeto

- Compreender na prática os mecanismos de ataques de força bruta.
- Utilizar **Medusa** para auditar serviços web (formulários HTTP) e rede (SMB).
- Documentar o processo de enumeração, ataque e validação de acesso.
- Identificar vulnerabilidades e propor medidas de mitigação.

## 🛠️ Ambiente e Ferramentas Utilizadas

- **SO de Ataque:** Kali Linux
- **Ferramentas Principais:** Medusa, enum4linux, smbclient
- **Ambientes Alvo:**
  - Damn Vulnerable Web App (DVWA)
  - Metasploitable 2 (para SMB)
- **Virtualização:** VirtualBox (em rede interna/host-only)

---

## 📖 Cenários de Ataque Executados

### Cenário 1: Brute Force em Formulário Web (DVWA)

Neste cenário, o objetivo foi descobrir credenciais de login (usuário e senha) de um formulário web no DVWA.

**1. Análise do Formulário**
Antes do ataque, o formulário de login (`login.php`) foi inspecionado para identificar os parâmetros da requisição POST (os campos `username`, `password` e `Login`) e a mensagem de falha ("Login failed").

**2. Criação das Wordlists**
Foram criadas listas simples de usuários e senhas para o Medusa testar:

- `users.txt`:

  ```
  user
  msfadmin
  admin
  root
  ```

- `pass.txt`:
  ```
  123456
  password
  qwert
  msfadmin
  ```

**3. Execução do Ataque (Medusa)**
O comando a seguir foi usado para automatizar as tentativas de login, indicando o alvo, as listas, o módulo HTTP e os parâmetros do formulário:

```bash
medusa -h 192.168.1.2 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

**4. Resultado**
O Medusa testou as combinações e identificou com sucesso as credenciais válidas, retornando "ACCOUNT FOUND". Com isso, foi possível realizar o login no painel do DVWA.

![Usuário logado](./images/Captura%20de%20tela%20de%202025-11-07%2016-22-47.png)
![Usuário logado](./images/admin.png)

---

### Cenário 2: Enumeração de SMB e Password Spraying

Este cenário simulou um ataque comum em redes corporativas: identificar usuários válidos em um servidor de arquivos (SMB) e testar senhas comuns contra eles (Password Spraying).

**1. Enumeração de Usuários (enum4linux)**
O primeiro passo foi usar o `enum4linux` para extrair uma lista de usuários reais do serviço SMB no Metasploitable 2.

```bash
enum4linux -a 192.168.1.2 | tee enum4_output.txt
```

Essa varredura revelou diversos usuários do sistema, incluindo `user`, `msfadmin` e `service`, que se tornaram a base para o ataque.

![enum4linux](./images/enum4linux.png)

**2. Criação das Wordlists (Usuários e Senhas Comuns)**
Com base nos usuários encontrados, foi criada uma lista de alvos (`smb_users.txt`). A lista de senhas (`senhas_spray.txt`) foi focada em senhas fracas e comuns.

- `smb_users.txt`:

  ```
  user
  msfadmin
  service
  ```

- `senhas_spray.txt`:
  ```
  password
  123456
  Welcome123
  msfadmin
  ```

**3. Execução do Ataque (Medusa - Password Spraying)**
O Medusa foi configurado para o módulo `smbnt` e executado em modo _password spraying_ (testando uma senha de cada vez contra todos os usuários, para evitar bloqueios).

```bash
medusa -h 192.168.1.2 -U smb_users.txt -p senhas_spray.txt -M smbnt -t 2 -T 50
```

**4. Resultado e Validação**
O Medusa encontrou uma combinação válida: `User: msfadmin` e `Password: msfadmin`.

![accessallowed](./images/account%20found.png)

Para validar o acesso, foi utilizado o `smbclient` com as credenciais descobertas, confirmando o acesso bem-sucedido aos compartilhamentos de rede.

```bash
smbclient -L //192.168.1.2 -U msfadmin
```

![smbclient](./images/validação.png)

---

## 📚 Conceitos e Tópicos Estudados

Durante o projeto, foram revisados diversos conceitos fundamentais de autenticação e tipos de ataques:

- **Protocolos de Autenticação:**

  - **Stateless (Sem Estado):** Onde cada requisição carrega a informação de identidade, como o HTTP Basic Auth.
  - **Stateful (Com Estado):** Usa um identificador de sessão (ex: cookie) após o login inicial.
  - **Federada:** Delega a autenticação para um provedor confiável (ex: Google) usando protocolos como OAuth ou SAML.

- **Tipos de Ataques de Força Bruta:**

  - **Ataque de Dicionário:** Testa senhas de uma lista pré-definida (wordlist).
  - **Força Bruta Pura (Permutação):** Testa todas as combinações de caracteres possíveis.
  - **Ataque Híbrido:** Combina wordlists com regras de modificação (ex: `senha` -> `S3nh@`).
  - **Password Spraying:** Testa uma única senha comum contra múltiplos usuários.
  - **Credential Stuffing:** Reutiliza credenciais vazadas de um serviço em outros.

- **Outras Ferramentas Analisadas:**
  - **Hydra:** Popular para ataques de rede, suporta mais de 50 protocolos.
  - **Ncrack:** Dos criadores do Nmap, otimizado para redes grandes e com modo "stealth".
  - **John (the Ripper):** Ferramenta clássica para quebra de _hashes_ offline.
  - **WPSCan:** Focada especificamente em auditoria e ataques a sites WordPress.

## 🛡️ Recomendações e Mitigações

Com base nas vulnerabilidades exploradas, as seguintes medidas de segurança são essenciais para prevenir ataques de _brute force_:

1.  **Contra Brute Force em Formulários Web:**

    - **Implementar Limites de Tentativa (Rate Limiting):** Bloquear um IP ou usuário após um número X de tentativas falhas (ex: 5 tentativas).
    - **Usar CAPTCHA:** Exigir a validação humana após algumas tentativas falhas para impedir a automação.
    - **Autenticação de Múltiplos Fatores (MFA):** Exigir um segundo fator (código de app, SMS) além da senha.
    - **Monitoramento e Alertas:** Gerar alertas para picos de tentativas de login falhas.

2.  **Contra Password Spraying e Enumeração SMB:**
    - **Políticas de Senhas Fortes:** Exigir senhas complexas (mínimo de caracteres, uso de maiúsculas, minúsculas, números e símbolos) e proibir senhas comuns.
    - **Configuração Segura do SMB:** Desabilitar a enumeração de usuários anônimos e restringir o acesso ao SMB apenas para IPs/máquinas autorizadas.
    - **Treinamento de Usuários:** Conscientizar sobre os riscos de usar senhas fracas ou reutilizá-las.
    - **Logs de Auditoria:** Monitorar logs de autenticação do SMB para detectar múltiplas falhas de login de diferentes usuários com a mesma senha.

## 🏁 Conclusão

Este projeto demonstrou como ferramentas acessíveis como o Medusa podem ser usadas para explorar fraquezas básicas de autenticação. A facilidade em executar ataques de _brute force_ contra formulários web mal protegidos e serviços de rede mal configurados (como o SMB) reforça a necessidade de implementar múltiplas camadas de defesa, começando pelas políticas de senhas e monitoramento de logs.

## ⚠️ Aviso Ético

Todo o conteúdo e os testes documentados neste repositório foram realizados em um ambiente de laboratório controlado, isolado e privado, utilizando máquinas virtuais (DVWA e Metasploitable 2) destinadas especificamente para estudos de segurança.

As ferramentas e técnicas aqui descritas são exclusivamente para fins educacionais e de conscientização. O uso dessas informações para atacar ou testar sistemas sem autorização explícita e legal é crime.
