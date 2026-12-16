# Laboratório de Força Bruta e Password Spraying com Medusa

Repositório com as anotações, wordlists e evidências dos testes de autenticação que realizei durante o laboratório prático de segurança ofensiva da DIO. O foco foi entender na prática como o **Medusa** automatiza tentativas de login em diferentes protocolos e como esses serviços respondem a esse tipo de tráfego.

## Ambiente Utilizado

Para evitar qualquer vazamento de tráfego para a rede externa, subi duas máquinas virtuais no VirtualBox configuradas em modo **Host-Only** (rede interna):

* **Atacante:** Kali Linux (`192.168.56.101`) — ferramenta `medusa` v2.2
* **Alvo:** Metasploitable 2 (`192.168.56.102`) — serviços FTP, SMB e aplicação web DVWA

Antes de iniciar os testes, validei a conectividade entre as máquinas com `ping` e mapeei as portas abertas no alvo usando `nmap -sV ´192.168.56.102`.

---

## Estrutura do Projeto

```text
.
├── README.md
├── wordlists/
│   ├── users.txt        # Lista enxuta de usuários comuns e padrão do sistema
│   └── passwords.txt    # Senhas fracas usadas para validar os cenários
├── scripts/
│   └── run_medusa_lab.sh
└── images/              # Capturas de tela dos comandos e resultados
