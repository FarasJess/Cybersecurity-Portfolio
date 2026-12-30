# 🛡️ Triagem de Incidentes AWS GuardDuty e Governança (GRC)

> **Artefato de Portfólio** | Operações de Segurança em Nuvem (Cloud SecOps) + Governança, Riscos e Conformidade (GRC)

## 📌 Visão Geral

Este projeto demonstra como a **Engenharia de Prompts estruturada** conecta a resposta técnica a incidentes em nuvem com a **Governança, Riscos e Conformidade (GRC)** pronta para auditoria.

Construído em torno de um alerta do **Amazon GuardDuty (`Policy:IAMUser/RootCredentialUsage`)**, o prompt transforma achados brutos em um fluxo de investigação determinístico voltado tanto para o **Engenheiro de Segurança de Plantão** quanto para o **Analista de Governança e Conformidade**.

### 🎯 Principais Pilares de Segurança e Governança
* **Barreiras Contra Alucinação (Auditabilidade):** Em auditoria e resposta a incidentes, dados inventados (como IPs, IDs de conta, números de chamado ou conclusões sem evidência) invalidam relatórios oficiais. O prompt proíbe a IA de preencher lacunas e exige a separação explícita entre **fatos confirmados** e **hipóteses**.
* **Triagem Orientada a Políticas (`POL-IAM-01`):** Conecta a investigação técnica a uma Política de Controle de Acesso corporativa que regula o uso emergencial (*break-glass*) da conta raiz.
* **Alinhamento com Normas (ISO/IEC 27001):** Gera automaticamente um artefato de auditoria mapeando o evento aos controles de acesso da **ISO/IEC 27001** (`A.9.2.3` na versão 2013 / `A.5.15` e `A.5.18` na versão 2022), acompanhado de um checklist formal de remediação.
* **Avaliação de Impacto Operacional:** Exige a descrição do impacto em uma linha antes de qualquer recomendação de contenção reversível ou irreversível.

### 📂 Estrutura da Pasta
* [`prompt-investigacao-guardduty-grc.md`](./prompt-investigacao-guardduty-grc.md) — Prompt completo pronto para uso em triagens de segurança e auditoria.
* [`simulated-audit-output.md`](./simulated-audit-output.md) — Teste prático comprovando a eficácia das regras contra alucinação e a geração do artefato ISO 27001.
