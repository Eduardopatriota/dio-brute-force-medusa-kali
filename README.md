# dio-brute-force-medusa-kali

# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido para o laboratório da [DIO](https://web.dio.me/), com o objetivo de simular cenários de ataques de força bruta em ambiente isolado e documentar técnicas de enumeração, validação de acesso e medidas de mitigação.

> **Aviso Legal:** Todos os testes aqui documentados foram executados exclusivamente em um ambiente de laboratório controlado e isolado (rede *host-only*), utilizando máquinas virtuais vulneráveis propositais. Nunca execute essas técnicas em sistemas sem autorização explícita.

---

## 🛠️ Arquitetura do Ambiente

O laboratório foi montado no **VirtualBox** utilizando uma rede interna isolada (*Host-Only*):

* **Atacante:** [Kali Linux](https://www.kali.org/) — IP: `192.168.56.X` *(substitua pelo seu IP)*
* **Alvo:** Metasploitable 2 (incluindo o [DVWA](https://github.com/digininja/DVWA)) — IP: `192.168.56.Y` *(substitua pelo seu IP)*

### Descoberta e Reconhecimento
Antes dos testes, utilizei o [Nmap](https://nmap.org/docs.html) para confirmar a conectividade e identificar os serviços ativos no alvo:

```bash
nmap -sV 192.168.56.Y
