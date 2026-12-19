# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido para o laboratório da DIO, com o objetivo de documentar e simular cenários de testes de autenticação (força bruta, automação em formulário web e *password spraying*), validação de acesso e medidas de mitigação em ambiente controlado.

> **Aviso Legal:** Todo o conteúdo deste repositório tem fins educacionais e de auditoria defensiva. Em ambientes reais, nunca execute testes de intrusão ou enumeração sem autorização explícita.

---

## 🛠️ Arquitetura e Escopo do Laboratório

Conforme a proposta do desafio na DIO, o cenário de referência considera duas máquinas virtuais no **VirtualBox** em rede interna isolada (*Host-Only*):

* **Atacante / Auditor:** Kali Linux (`192.168.56.10` — exemplo de rede *host-only*)
* **Alvo de Laboratório:** Metasploitable 2 / DVWA (`192.168.56.20` — exemplo de rede *host-only*)

> Nota: este repositório consolida a documentação técnica, comandos de referência, limitações da ferramenta e recomendações defensivas do desafio. Caso você execute as VMs localmente, substitua os IPs pelos endereços atribuídos na sua interface *host-only* e anexe os prints em `images/`.

### Descoberta e Reconhecimento
Antes de qualquer teste de autenticação, o mapeamento de portas e versões identifica a superfície exposta:

```bash
nmap -sV 192.168.56.20
