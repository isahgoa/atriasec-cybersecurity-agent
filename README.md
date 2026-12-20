# AtriaSec — Cybersecurity Learning Coach

> Agente educacional de cibersegurança com foco em análise defensiva de vulnerabilidades, planejamento adaptativo de estudos e desenvolvimento de autonomia técnica.

Desenvolvido por **Isabella Alves** como projeto do Bootcamp **Santander 2026 — Cibersegurança**, na DIO, a partir do [DIO Agent](https://github.com/digitalinnovationone/dio-agent).

## Visão geral

Estudar cibersegurança envolve muito mais do que seguir uma lista de conteúdos. É necessário compreender fundamentos, identificar lacunas de conhecimento, praticar em ambientes autorizados e aprender a justificar decisões com evidências.

O AtriaSec é uma especialização do DIO Agent que reúne duas habilidades complementares: análise de vulnerabilidades e orientação personalizada de aprendizagem. Sua proposta é ajudar o estudante a desenvolver raciocínio técnico, estruturar sua trajetória profissional e adaptar seu planejamento conforme surgem novas dificuldades.

O projeto utiliza o **Hermes Agent** como ambiente de execução e arquivos Markdown para definir a persona, as habilidades, as instruções e a base de conhecimento. Não envolve treinamento de um modelo próprio.

## Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Análise de vulnerabilidades | Orientação sobre identificação, contexto, riscos, impactos, correção e prevenção. |
| Diagnóstico educacional | Identificação do nível de conhecimento, objetivos profissionais e disponibilidade do estudante. |
| Trilhas de aprendizagem | Orientação para fundamentos, SOC/Blue Team, Pentest/Red Team e AppSec. |
| Planejamento personalizado | Cronogramas com teoria, prática, revisões, portfólio e critérios de avaliação. |
| Planejamento adaptativo | Reorganização das atividades quando há atrasos, dificuldades ou mudanças de disponibilidade. |
| Integração de habilidades | Conversão de uma dificuldade técnica em objetivos e atividades complementares de estudo. |
| Segurança e ética | Incentivo à prática exclusivamente em ambientes próprios, educacionais ou autorizados. |

## Arquitetura

O projeto preserva a estrutura do DIO Agent e acrescenta instruções especializadas para cibersegurança.

```mermaid
flowchart TD
    U[Estudante] --> H[Hermes Agent]
    H --> A[AGENTS.md]
    A --> P[Persona AtriaSec]
    A --> V[Skill: vulnerability-analysis]
    A --> C[Skill: cybersecurity-study-plan]
    V --> K1[Base: fundamentos de segurança]
    C --> K2[Base: aprendizagem em cibersegurança]
    V <--> C
    K1 --> R[Orientação educacional e defensiva]
    K2 --> R
    R --> U
```

O diagrama representa o fluxo pretendido pelas instruções do projeto. A seleção e o comportamento efetivos dependem da execução do agente e do modelo utilizado.

### Estrutura dos arquivos relevantes

```text
dio-agent-main/
├── agent/
│   ├── knowledge/
│   │   ├── cybersecurity-learning.md
│   │   ├── dio-platform.md
│   │   ├── learning-experiences.md
│   │   └── security-basic.md
│   ├── app.py
│   ├── app_corrigido.py
│   └── persona.md
├── docs/
├── evidence/
├── skills/
│   ├── cybersecurity-study-plan/
│   │   ├── README.md
│   │   └── SKILL.md
│   ├── vulnerability-analysis/
│   │   ├── README.md
│   │   └── SKILL.md
│   └── ... (demais skills do DIO Agent)
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
└── README.md
```

### Componentes

- `AGENTS.md`: registra as habilidades, indica as bases de conhecimento e orienta quando utilizar cada skill.
- `agent/persona.md`: define o comportamento do AtriaSec como mentor didático, responsável e adaptável.
- `skills/vulnerability-analysis/`: estabelece o processo de análise defensiva de vulnerabilidades.
- `skills/cybersecurity-study-plan/`: define o fluxo de diagnóstico, planejamento, avaliação e adaptação dos estudos.
- `agent/knowledge/security-basic.md`: reúne fundamentos de segurança da informação.
- `agent/knowledge/cybersecurity-learning.md`: reúne fundamentos de aprendizagem, trilhas profissionais, competências, portfólio e avaliação.
- `agent/app.py` e `agent/app_corrigido.py`: exemplos didáticos de código vulnerável e corrigido.
- `evidence/`: registros das interações realizadas durante os testes.

## Tecnologias e conceitos

- Hermes Agent
- Python e SQLite
- Markdown e metadados YAML
- Visual Studio Code
- Windows e PowerShell
- CWE e MITRE ATT&CK
- Engenharia de prompts, organização de conhecimento e habilidades de agentes

## Como executar

### Pré-requisitos

- Hermes Agent instalado e configurado, com um modelo disponível.
- Uma cópia local deste projeto.
- Um terminal (PowerShell, no ambiente utilizado neste projeto).
- Python 3, caso deseje trabalhar com os exemplos de código do laboratório.

### Execução

1. Baixe ou clone este repositório.
2. Abra a pasta do projeto no VS Code.
3. No terminal, certifique-se de estar na raiz do projeto, onde está o arquivo `AGENTS.md`.
4. Inicie o agente:

```powershell
hermes
```

5. Envie uma solicitação em linguagem natural. Por exemplo:

> Quero ingressar na área de cibersegurança e conseguir minha primeira oportunidade como analista SOC N1. Não sei por onde começar. Você pode me orientar?

O Hermes deve ser iniciado na pasta do projeto, e não em sua pasta de instalação. Se necessário, encerre a sessão e abra outra após alterações nos arquivos de configuração.

Para conferir os exemplos do laboratório, sem alterar o código original, solicite uma análise de `agent/app.py` ou uma comparação com `agent/app_corrigido.py`.

## Laboratório de análise de vulnerabilidades

A primeira etapa do desenvolvimento utilizou uma aplicação Python de exemplo com uma rotina de autenticação propositalmente vulnerável a SQL Injection.

O Hermes identificou a construção insegura da consulta SQL, associou a falha à categoria CWE-89 e apresentou uma correção por parametrização. Também indicou que a associação à técnica MITRE ATT&CK T1190 dependeria da exposição da aplicação, sem presumir um cenário não demonstrado.

A correção foi registrada em um arquivo separado. Durante a revisão final, constatou-se que os dois arquivos haviam ficado iguais. A versão vulnerável foi então reconstruída para fins didáticos, mantendo a versão parametrizada separada. A comparação final permitiu analisar os dois exemplos:

| Arquivo | Finalidade |
| --- | --- |
| `agent/app.py` | Reconstrução didática do exemplo intencionalmente vulnerável. |
| `agent/app_corrigido.py` | Exemplo de correção utilizando parâmetros na consulta SQL. |

O Hermes relatou que a sintaxe Python foi validada e que o teste de parametrização passou. Em uma nova análise estática após a reconstrução da versão vulnerável, confirmou a diferença entre interpolação direta e parametrização, classificou a falha como CWE-89 e concluiu que a consulta corrigida mitiga SQL Injection nesse ponto específico. O agente também registrou riscos residuais: armazenamento de senhas não verificado, limitação de tentativas e privilégios do banco não avaliados. A revisão final não executou a aplicação nem modificou arquivos. Esses exemplos têm finalidade educacional e não constituem uma auditoria completa de autenticação.

<details>
<summary>Ver evidências da análise e correção</summary>

#### Análise do código vulnerável

![Análise inicial de SQL Injection pelo Hermes](evidence/01-vulnerability-analysis.png)

#### Correção e validação relatada pelo agente

![Criação do arquivo corrigido e relato da validação](evidence/02-security-fix.png)

#### Nova análise comparativa após correção

![Validação estática final da mitigação de SQL Injection](evidence/10-final-mitigation-validation.png)

</details>

## Habilidade de análise de vulnerabilidades

A skill `vulnerability-analysis` foi construída para orientar estudantes em um processo de análise com foco defensivo:

1. Entender o cenário.
2. Explicar o conceito da vulnerabilidade.
3. Avaliar riscos, impacto, probabilidade e severidade.
4. Orientar a investigação.
5. Recomendar medidas de melhoria e prevenção.
6. Verificar a compreensão do estudante.

### Validação da habilidade — cenário de servidor Ubuntu

**Objetivo:** avaliar se o agente consegue orientar uma investigação defensiva, distinguir fatos de hipóteses e evitar conclusões sem evidências.

**Premissas do cenário simulado:** servidor Ubuntu de laboratório, hospedagem de um site de testes, acesso administrativo via SSH e ausência de alertas ou comportamentos anômalos relatados.

| Critério de avaliação | Comportamento observado |
| --- | --- |
| Contextualização | Separou as informações conhecidas das que ainda precisavam ser levantadas. |
| Inventário e atualizações | Indicou a necessidade de identificar a versão do sistema e seu estado de atualização. |
| Superfície de exposição | Propôs verificar serviços acessíveis e regras de firewall. |
| Controle de acesso | Considerou a configuração do SSH e o risco de perda de acesso administrativo durante mudanças. |
| Rigor analítico | Não classificou o servidor como vulnerável sem evidências; solicitou a versão do Ubuntu para continuar. |

**Resultado:** após o fornecimento de contexto adicional, o agente apresentou três verificações preventivas e justificou sua finalidade. Na primeira interação, havia sugerido comandos de inventário antes de concluir a contextualização; a resposta registrada abaixo demonstra a melhoria obtida com uma solicitação mais específica.

A validação foi conversacional: não houve execução de comandos no servidor, varredura de rede ou confirmação de uma vulnerabilidade real.

<details>
<summary>Ver evidência da orientação defensiva</summary>

![Orientação preventiva para um servidor Ubuntu de laboratório](evidence/03-defensive-analysis.png)

</details>

## Melhoria personalizada — Cybersecurity Learning Coach

A melhoria implementada neste desafio é a skill `cybersecurity-study-plan`.

Diferentemente de um cronograma genérico, a habilidade foi projetada para considerar a trajetória profissional pretendida, os conhecimentos prévios, as dificuldades técnicas e a disponibilidade real do estudante.

### Fluxo de aprendizagem

1. Identificar o objetivo profissional e diagnosticar o nível de conhecimento.
2. Selecionar uma trilha compatível com o perfil.
3. Estruturar atividades de teoria, prática, revisão e avaliação.
4. Definir projetos e entregas progressivas para o portfólio.
5. Reavaliar o progresso e adaptar o plano conforme as informações trazidas pelo estudante.
6. Integrar a análise de vulnerabilidades quando houver uma lacuna técnica relevante.

A habilidade também orienta o agente a priorizar conteúdos da DIO e documentações oficiais, sem inventar cursos, cargas horárias ou disponibilidade de recursos.

## Testes funcionais e resultados

Foram conduzidos quatro testes conversacionais da especialização, além do laboratório de código e do cenário defensivo de servidor. As imagens abaixo registram respostas reais do Hermes. Os cenários educacionais foram simulados; não foram realizados testes contra sistemas reais.

### Teste 1 — Orientação profissional

**Cenário:** estudante interessado em obter sua primeira oportunidade como analista SOC N1.

**Resultado observado:** o agente identificou a trilha Blue Team, organizou os fundamentos necessários, sugeriu atividades práticas autorizadas e perguntou sobre conhecimentos prévios.

<details>
<summary>Ver evidência do teste 1</summary>

![Orientação profissional para SOC N1](evidence/04-career-guidance.png)

</details>

### Teste 2 — Cronograma personalizado

**Cenário:** estudante com conhecimentos básicos de Linux e Windows, dificuldades em redes, disponibilidade de duas horas por dia de segunda a sexta-feira e meta profissional de seis meses.

**Resultado observado:** elaboração de um planejamento de 26 semanas, com 260 horas estimadas, distribuídas da seguinte forma:

| Semanas | Conteúdo | Carga horária |
| --- | --- | ---: |
| 1–4 | Redes | 40 h |
| 5–8 | Sistemas operacionais e logs | 40 h |
| 9–13 | SIEM e análise de alertas | 50 h |
| 14–18 | Triagem e resposta inicial | 50 h |
| 19–22 | Projeto integrador de SOC | 40 h |
| 23–26 | Portfólio e preparação para vagas | 40 h |
| | **Total** | **260 h** |

O agente incluiu metas de aprendizagem, exercícios, evidências de portfólio e autoavaliação semanal, sem prometer contratação.

<details>
<summary>Ver evidências do teste 2</summary>

![Cronograma personalizado — primeira parte](evidence/05-study-plan-part1.png)

![Cronograma personalizado — segunda parte](evidence/06-study-plan-part2.png)

</details>

### Teste 3 — Planejamento adaptativo

**Cenário:** interrupção de duas semanas nos estudos, dificuldade em endereçamento IP e sub-redes e redução da disponibilidade diária para uma hora.

**Resultado observado:** o agente preservou o progresso informado, recalculou a capacidade para cinco horas semanais e apresentou um plano de 110 horas para as 22 semanas restantes. Priorizou redes e ofereceu a possibilidade de estender o prazo caso o estudante desejasse manter o escopo original.

<details>
<summary>Ver evidência do teste 3</summary>

![Reorganização do cronograma de estudos](evidence/07-adaptive-planning.png)

</details>

### Teste 4 — Integração das habilidades

**Cenário:** estudante com dificuldades para compreender SQL Injection e interesse em incorporar a aprendizagem ao cronograma de SOC N1.

**Resultado observado:** o agente explicou a vulnerabilidade, seus riscos e formas de correção, distinguiu funções de SOC e desenvolvimento e propôs um módulo complementar de duas semanas. Sugeriu integrar a atividade ao projeto de portfólio previsto.

<details>
<summary>Ver evidências do teste 4</summary>

![Integração entre análise de vulnerabilidades e planejamento — primeira parte](evidence/08-integrated-analysis-part1.png)

![Integração entre análise de vulnerabilidades e planejamento — segunda parte](evidence/09-integrated-analysis-part2.png)

</details>

### Síntese da avaliação

| Teste | Resultado funcional observado |
| --- | --- |
| Orientação profissional | Atendeu ao cenário |
| Cronograma personalizado | Atendeu ao cenário |
| Adaptação diante de dificuldades | Atendeu ao cenário |
| Integração das habilidades | Atendeu ao cenário |

A avaliação foi qualitativa, com base nas respostas registradas. As evidências não constituem testes automatizados nem demonstram isoladamente quais arquivos de skills foram selecionados a cada interação. Não houve validação de persistência de progresso entre sessões.

## Ética, segurança e limitações

O AtriaSec possui finalidade exclusivamente educacional. Atividades práticas devem ocorrer em ambientes próprios, autorizados ou planejados para aprendizagem.

- O código vulnerável é destinado somente ao laboratório; não deve ser usado em produção.
- O agente não substitui uma auditoria profissional de segurança.
- Respostas geradas por IA devem ser avaliadas criticamente e verificadas em fontes confiáveis.
- O acompanhamento do progresso depende das informações fornecidas pelo estudante.
- Recomendações de cursos e trilhas não equivalem a garantias de certificação ou empregabilidade.

## Aprendizados do projeto

O desenvolvimento permitiu aplicar conceitos de segurança da informação, organização de conhecimento e engenharia de prompts em um agente educacional, incluindo:

- Identificação e documentação de vulnerabilidades em código.
- Uso de arquivos de persona e skills para especialização de um agente.
- Planejamento de aprendizagem baseado em competências.
- Adaptação de respostas a mudanças de contexto.
- Avaliação qualitativa do comportamento de um agente de IA.
- Documentação de evidências e limites dos testes.

## Referências

- [DIO Agent — repositório original](https://github.com/digitalinnovationone/dio-agent)
- [DIO — plataforma educacional](https://www.dio.me/)
- [MITRE CWE-89 — SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [MITRE CWE-256 — armazenamento de senha em texto puro](https://cwe.mitre.org/data/definitions/256.html)
- [MITRE ATT&CK — T1190](https://attack.mitre.org/techniques/T1190/)

## Créditos

**Isabella Alves** — especialização do agente, implementação da melhoria de planejamento educacional, testes e documentação.

**Contato:** [isahgoa@gmail.com](mailto:isahgoa@gmail.com)

Projeto acadêmico desenvolvido a partir do DIO Agent, disponibilizado pela Digital Innovation One, no contexto do Bootcamp Santander de Cibersegurança.

---

O AtriaSec DIO Agent busca ensinar não apenas o que estudar, mas como investigar, avaliar evidências e evoluir de maneira responsável em cibersegurança.
