# 🛡️ Portfólio de Cibersegurança | Governança (GRC), Defesa & Segurança Ofensiva

> **Segurança da Informação, Governança (GRC) e Segurança Ofensiva** — Conectando fundamentos técnicos de infraestrutura e testes de intrusão à triagem de incidentes, agentes de IA defensivos e **Governança, Riscos e Conformidade (GRC)**.


---

## 📌 Sobre Este Portfólio

Bem-vindo ao meu portfólio central de cibersegurança. Este repositório reúne laboratórios práticos, fluxos estruturados de resposta a incidentes, agentes especializados e artefatos de auditoria e conformidade desenvolvidos ao longo da minha jornada prática em segurança da informação.

### 🎯 Áreas de Atuação em Destaque
* **Governança, Riscos e Conformidade (GRC):** Aplicação de políticas de controle de acesso (`POL-IAM-01`), rastreabilidade para auditoria, barreiras contra alucinação em IA e alinhamento com a norma **ISO/IEC 27001**.
* **Segurança em Nuvem (Cloud SecOps):** Triagem de alertas de segurança em nuvem, verificação de evidências em logs, governança de privilégios IAM e contenção operacional (*break-glass*).
* **Segurança Ofensiva e Hardening:** Testes de intrusão controlados, enumeração de serviços, análise de vulnerabilidades (AppSec / SQL Injection) e estratégias de mitigação.
* **Administração e Segurança Linux:** Hardening de servidores, configuração segura de SSH, automação de usuários e análise de tráfego de rede.

---

## 📂 Projetos e Laboratórios em Destaque

### 1. Segurança em Nuvem e Governança (GRC)
* **[Triagem de Incidentes AWS GuardDuty e Governança (ISO/IEC 27001)](./01-aws-guardduty-grc-triage/)**
  * **Foco:** Cloud SecOps, Governança de IAM, Conformidade (`POL-IAM-01`) e Artefatos de Auditoria.
  * **Resumo:** Desenvolvimento de um prompt investigativo com rigor de auditoria para alertas `Policy:IAMUser/RootCredentialUsage`, impondo regras contra invenção de dados, separando contenções reversíveis de irreversíveis e mapeando o evento aos controles da norma **ISO/IEC 27001 (`A.9` / `A.5.15` e `A.5.18`)**.
  * **Artefatos:**
    * [`prompt-investigacao-guardduty-grc.md`](./01-aws-guardduty-grc-triage/prompt-investigacao-guardduty-grc.md) — Prompt investigativo estruturado.
    * [`simulated-audit-output.md`](./01-aws-guardduty-grc-triage/simulated-audit-output.md) — Execução simulada validando as barreiras de conformidade e o checklist de auditoria.

### 2. Repositórios Anteriores de Projetos e Laboratórios Práticos
* **[Agente Mentor de Cibersegurança e Análise de Vulnerabilidades (`dio-agent-cybersecurity`)](https://github.com)**
  * **Foco:** AppSec, Análise de Vulnerabilidades (Tríade CIA & MITRE ATT&CK), Engenharia de Agentes (Markdown Skills) e Hardening Linux.
  * **Resumo:** Especialização de um agente de IA open source como mentor de cibersegurança utilizando apenas arquivos em Markdown (`SKILL.md`, base de conhecimento e persona). Validado em laboratório com análise e correção de SQL Injection em Python (`app.py`, consultas parametrizadas e revisão humana da técnica `T1190` do MITRE ATT&CK), triagem de servidor Ubuntu exposto e comparativo técnico contra respostas de chats genéricos.
* **[Configuração e Uso Prático de Agentes de IA (`dio-agent-entrega`)](https://github.com)**
  * **Foco:** Configuração de Harness (`AGENTS.md`), Engenharia de Prompts e Uso de Skills de IA.
  * **Resumo:** Laboratório prático de configuração local do DIO Agent e aplicação de fluxos estruturados baseados em skills para estudo técnico, depuração guiada de lógica de programação (JavaScript) sem respostas prontas e planejamento de trilha e carreira em tecnologia.
* **[Laboratório de Teste de Intrusão Controlado em SMB (`Pentest-Controlled`)](https://github.com)**
  * **Foco:** Reconhecimento de Rede (`nmap`), Ataque de Dicionário em SMB (`Medusa`), Validação (`smbclient`) e Mitigação.
  * **Resumo:** Simulação de ponta a ponta em rede isolada Host-Only (`192.168.56.0/24`) entre **Kali Linux** e **Metasploitable 2**, cobrindo enumeração de portas SMB (`139`/`445`), ataque de força bruta com wordlists customizadas, validação de acesso ao compartilhamento administrativo (`ADMIN$`) e recomendações de bloqueio de conta, política de senhas e atualização do Samba.
* **[Demonstração Educacional: Criptografia e Captura de Teclas (`Cybersecurity-a-mals`)](https://github.com)**
  * **Foco:** Criptografia Simétrica (`SHA-256 + XOR`), Análise de Comportamento de Keyloggers e Conscientização de Segurança.
  * **Resumo:** Script didático em Python desenvolvido para ambiente controlado demonstrando uma cifra de fluxo (`SHA-256 + XOR`) combinada com simulação de captura de teclas (`msvcrt`), evidenciando por que campos de senha mascarados (`******`) não protegem usuários contra executáveis não confiáveis.
