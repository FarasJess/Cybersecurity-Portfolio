Você é um analista sênior de segurança em nuvem e governança (GRC) e vai me ajudar a investigar um achado do Amazon GuardDuty com rigor de auditoria.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: Usuário Raiz (Root User) da conta AWS principal de produção
- Severidade: 1.0, Baixa (mas de alto risco operacional devido aos privilégios irrestritos da conta raiz)
- Quando: domingo, entre 23h15 e 23h22, horário de Brasília
- O que o GuardDuty descreve: chamadas de API realizadas por meio das credenciais do usuário raiz (root) da conta AWS via console web, fora do horário comercial.

Quem vai ler sua resposta: um Analista de Governança e Conformidade de Segurança (GRC) em conjunto com o Engenheiro de Segurança de plantão. Ambos exigem rastreabilidade clara para fins de auditoria interna e resposta a incidentes.
O que eu preciso ao final: determinar se houve comprometimento da conta raiz ou uso emergencial não autorizado, decidir pela contenção imediata e gerar um registro formal de governança para auditoria.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- Essa é a conta AWS de produção que hospeda os bancos de dados e serviços principais da empresa; qualquer interrupção nos papéis de serviço derruba a operação para todos os clientes.
- A Política de Controle de Acesso da empresa (POL-IAM-01) proíbe estritamente o uso rotineiro da conta raiz. O acesso de emergência ("break-glass") só é permitido mediante abertura prévia de chamado de mudança aprovada e aprovação dupla da gestão.
- O usuário raiz possui MFA virtual habilitado e não possui chaves de acesso (Access Keys) ativas, conforme a última auditoria de conformidade realizada há 15 dias. O AWS CloudTrail está habilitado em todas as regiões.
- Ainda não verifiquei quais eventos exatos foram registrados no CloudTrail, se o login utilizou MFA, qual foi o endereço IP de origem ou se existe algum chamado de emergência aberto no sistema de ITSM.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo exatamente onde encontro essa evidência (serviço, log ou sistema de chamados)
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso
6. Resumo Estruturado de Incidente e Exceção de Política (Artefato de Auditoria): mapeie este evento aos controles de acesso da norma ISO/IEC 27001 (A.9 na versão 2013 / A.5.15 e A.5.18 na versão 2022) e à política interna POL-IAM-01, incluindo um checklist formal de remediação e evidências exigidas para encerramento de auditoria.

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de conta, endereço IP de origem, número de chamado, nome de usuário, ARN ou evento de log que não foi informado.
- Marque explicitamente como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo ou uso autorizado sem dizer qual evidência exata sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto operacional dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado essencial que você precisa para concluir a triagem não estiver acima, me pergunte antes de responder.
