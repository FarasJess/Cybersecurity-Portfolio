# 🛡️ Portfólio de Cibersegurança | Cloud Security, GRC & Pentest

> **Segurança em Nuvem, Governança (GRC) e Segurança Ofensiva** — Conectando fundamentos técnicos de infraestrutura Linux e testes de intrusão à triagem de incidentes em nuvem e **Governança, Riscos e Conformidade (GRC)**.

---

## 📌 Sobre Este Portfólio

Bem-vindo ao meu portfólio central de cibersegurança. Este repositório reúne laboratórios práticos, fluxos estruturados de resposta a incidentes, scripts de automação e artefatos de auditoria e conformidade desenvolvidos ao longo da minha jornada técnica na área de segurança da informação.

### 🎯 Áreas de Atuação em Destaque
* **Governança, Riscos e Conformidade (GRC):** Aplicação de políticas de controle de acesso (`POL-IAM-01`), rastreabilidade para auditoria, barreiras contra alucinação em IA e alinhamento com normas internacionais (**ISO/IEC 27001**).
* **Segurança em Nuvem (Cloud SecOps):** Triagem de alertas, análise de logs de auditoria, governança de identidade e acesso (IAM) e planos de contenção operacional.
* **Segurança Ofensiva e Hardening:** Testes de intrusão controlados, enumeração de serviços, análise de vulnerabilidades e estratégias de mitigação.
* **Administração e Segurança Linux:** Hardening de servidores, configuração segura de SSH, automação de gerenciamento de usuários e análise de tráfego de rede.

---

## 📂 Projetos e Laboratórios em Destaque

### 1. Segurança em Nuvem e Governança (GRC)
* **[Triagem de Incidentes AWS GuardDuty e Governança (ISO/IEC 27001)](./01-aws-guardduty-grc-triage/)**
  * **Foco:** Cloud SecOps, Governança de IAM, Conformidade (`POL-IAM-01`) e Artefatos de Auditoria.
  * **Resumo:** Desenvolvimento de um prompt investigativo com rigor de auditoria para alertas `Policy:IAMUser/RootCredentialUsage`, impondo regras contra invenção de dados, separando contenções reversíveis de irreversíveis e mapeando o evento aos controles da norma **ISO/IEC 27001 (`A.9` / `A.5.15` e `A.5.18`)**.
  * **Artefatos:**
    * [`prompt-investigacao-guardduty-grc.md`](./01-aws-guardduty-grc-triage/prompt-investigacao-guardduty-grc.md) — Prompt investigativo estruturado.
    * [`simulated-audit-output.md`](./01-aws-guardduty-grc-triage/simulated-audit-output.md) — Execução simulada validando as barreiras de conformidade e o checklist de auditoria.

### 2. Repositórios Anteriores de Laboratórios Práticos
* **[Laboratório de Teste de Intrusão Controlado (`Pentest-Controlled`)](https://github.com/FarasJess/Pentest-Controlled)**
  * **Foco:** Enumeração de Rede, Avaliação de Serviços, Testes de Força Bruta e Mitigação.
  * **Resumo:** Laboratório prático de testes controlados de autenticação SMB utilizando **Kali Linux**, **Nmap** e **Medusa**, acompanhado de recomendações defensivas e mitigação.
* **[Laboratórios de Cibersegurança e Análise de Ameaças (`Cybersecurity-a-mals`)](https://github.com/FarasJess/Cybersecurity-a-mals)**
  * **Foco:** Fundamentos de Ameaças, Conceitos Defensivos e Exercícios Práticos.
  * **Resumo:** Conjunto de exercícios práticos explorando vetores de ataque, controles defensivos e documentação técnica de segurança.
