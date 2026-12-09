# Wallancy Raniery

**Desenvolvedor de Software | Software Engineering · Backend & Full Stack · Mobile · Cloud & DevOps**

Atuo no desenvolvimento de aplicações web e mobile, APIs, sistemas distribuídos e integrações, com atenção à arquitetura, consistência de dados, segurança, qualidade e operação de software. Utilizo agentes de IA como apoio à implementação e aos testes, participando da definição de requisitos, das decisões técnicas e da revisão das entregas. Minha formação técnica em Eletrônica e minha experiência em engenharia de processos industriais SMD complementam a graduação em Ciência da Computação.

[LinkedIn](https://www.linkedin.com/in/wallancyraniery/) · [Projetos](#projetos-em-destaque) · [English summary](#english-summary)

## Áreas de atuação e evidências

| Área | Fundamentação nos projetos e na experiência profissional |
| --- | --- |
| **Software Engineering** | Desenvolvimento de aplicações, definição de requisitos, testes automatizados, documentação e entrega de software |
| **Backend Development** | APIs REST, autenticação, autorização, regras de negócio e integrações |
| **Mobile Development** | Aplicação Android/iOS com React Native e Expo, integrada a API e banco relacional; homologação web fechada |
| **Cloud Computing** | Homologação na Railway, publicação na Vercel e preparação documentada de infraestrutura para AWS Lightsail, ainda sem implantação na AWS |
| **Software Architecture** | Organização de módulos e contratos, integração entre camadas, isolamento de organizações e sistemas distribuídos |
| **DevOps** | Linux, Docker, Docker Compose, GitHub Actions, preparação de ambientes, backup e recuperação |
| **Database Engineering** | PostgreSQL, SQL, migrations, integridade transacional, concorrência e controle de acesso |
| **AI-Assisted Development** | Uso de agentes de IA na implementação, investigação técnica e testes, com revisão e critérios de aceitação |
| **Process Engineering** | Experiência profissional em manufatura eletrônica SMD, capacidade produtiva, automação, rastreabilidade e melhoria contínua |

Essas áreas descrevem a prática e as evidências dos projetos, não certificações, senioridade especializada ou domínio autônomo de todas as tecnologias.

## Projetos em destaque

### 01 · [Processador distribuído de transações financeiras](https://github.com/wallancyraniery/jungle-backend-challenge)

**Desafio técnico · Repositório público**

Backend para processamento de operações financeiras via HTTP e mensageria, com concorrência, reentregas e recuperação de processos.

- Modelagem monetária com `bigint` e PostgreSQL `numeric`, ledger imutável, reconciliação e transações atômicas.
- Idempotência persistente, controle de concorrência por carteira, inbox/outbox e workers de recuperação.
- Validação com PostgreSQL, mensageria SQS emulada e múltiplos processos da aplicação.

**Evidência registrada:** 288 operações sintéticas em ensaios locais de carga, sem erros técnicos e com todas as carteiras conciliadas. Não representa capacidade em produção ou homologação na AWS.

`TypeScript` · `Bun` · `NestJS` · `PostgreSQL` · `MikroORM` · `SQS` · `Docker`

[Repositório](https://github.com/wallancyraniery/jungle-backend-challenge) · [Arquitetura](https://github.com/wallancyraniery/jungle-backend-challenge/blob/main/ARCHITECTURE.md) · [Resultados e metodologia](https://github.com/wallancyraniery/jungle-backend-challenge/blob/main/docs/desempenho.md)

### 02 · Marketplace mobile e backend

**Projeto para cliente · Código-fonte privado · Homologação web fechada**

Aplicação Android/iOS em desenvolvimento, com API, autenticação, autorização por papéis, catálogo de profissionais, disponibilidade, solicitações de atendimento e persistência relacional.

- Fluxos integrados entre aplicativo, API e banco de dados, com validação de conflitos de agenda e regras de negócio.
- Homologação web em ambiente restrito na Railway, com dados sintéticos e pagamentos simulados.
- Preparação e ensaio local de infraestrutura para AWS Lightsail, com Linux, Docker Compose, segregação de ambientes e procedimentos operacionais. Implantação AWS ainda pendente.
- Rotinas de backup criptografado, recuperação e proteções operacionais. Integração de pagamentos de produção em desenvolvimento controlado, desabilitada por padrão.

**Evidência registrada:** 22 verificações online bem-sucedidas no checkpoint de homologação de 1 de dezembro de 2026, além de exercícios documentados de concorrência, recuperação e reinício de serviços. O resultado não equivale à aceitação de uma versão nativa autenticada, lançamento comercial ou validação de pagamentos reais.

`React Native` · `Expo` · `TypeScript` · `Fastify` · `Better Auth` · `PostgreSQL` · `Docker` · `Railway`

Código, detalhes comerciais e acesso ao ambiente restrito não são disponibilizados no portfólio.

### 03 · [LocOrienta — gestão de locadoras de veículos](projects/locorienta.md)

**Aplicação web · Implantação piloto em desenvolvimento**

Plataforma para cadastro de frota, publicação de vitrines por locadora e acompanhamento de manifestações de interesse, com autenticação, autorização e isolamento por organização.

<a href="projects/locorienta.md"><img src="projects/assets/locorienta/plataforma_inteligente_para_locadoras.png" width="380" alt="Mockup ilustrativo da plataforma LocOrienta"></a>

*Mockup ilustrativo, com dados demonstrativos. Não representa uma captura funcional da aplicação hospedada.*

`Next.js` · `React` · `TypeScript` · `PostgreSQL` · `Drizzle ORM` · `Supabase`

[Estudo de caso](projects/locorienta.md) · [Vitrine pública](https://locacao-carros.vercel.app)

### 04 · [Planeja Inclusão — planejamento educacional individualizado](projects/planeja-inclusao.md)

**Aplicação web · Versão operacional em validação**

Ferramenta de apoio à organização de observações, objetivos, orientações e atividades, com revisão humana, exportação explícita em PDF e JSON versionado e separação entre identidade profissional e conteúdo individual do planejamento.

O projeto evoluiu do protótipo Percurso. Os testes documentados incluem fluxos de planejamento, segurança e autenticação local dedicada. A validação de autenticação hospedada e a revisão profissional independente permanecem distintas das evidências locais.

`Next.js` · `React` · `TypeScript` · `Supabase Auth` · `Vitest` · `Playwright`

[Estudo de caso](projects/planeja-inclusao.md) · [Histórico do protótipo Percurso](projects/percurso.md)

### 05 · [Wallancy Raniery — página artística](https://github.com/wallancyraniery/musica)

**Site estático · Publicado no GitHub Pages**

Página de apresentação musical com identidade visual própria, iluminação dinâmica associada às fotografias, player de vídeo personalizado, galeria interativa e fluxo de contato para shows via WhatsApp.

A implementação utiliza HTML, CSS e JavaScript sem frameworks ou etapas de compilação. Inclui fonte local licenciada, metadados de compartilhamento, layout responsivo e tratamento da preferência por movimento reduzido. A validação independente de acessibilidade e desempenho ainda é uma oportunidade de melhoria.

`HTML` · `CSS` · `JavaScript` · `GitHub Pages`

[Site publicado](https://wallancyraniery.github.io/musica/) · [Código-fonte](https://github.com/wallancyraniery/musica)

## Competências técnicas

| Área | Tecnologias e práticas presentes nos projetos |
| --- | --- |
| Backend | TypeScript, Node.js, Bun, NestJS, Fastify, APIs REST; Python em aprofundamento |
| Dados | PostgreSQL, SQL, Drizzle ORM, MikroORM, migrations, transações, autorização |
| Sistemas distribuídos | Mensageria SQS, idempotência, concorrência, inbox/outbox, recuperação |
| Web e mobile | HTML, CSS, JavaScript, React, Next.js, React Native, Expo |
| Cloud e operação | Railway, Supabase, Vercel, GitHub Pages; AWS Lightsail em preparação |
| DevOps e qualidade | Linux, Git, Docker, Docker Compose, GitHub Actions, testes automatizados, backup e recuperação |
| Desenvolvimento assistido por IA | Agentes de programação, revisão de alterações e validação de entregas |

## Abordagem de engenharia

- Definir escopo, contratos e critérios de aceitação antes de implementar.
- Privilegiar soluções proporcionais ao problema, com responsabilidade sobre dados e permissões.
- Registrar decisões, resultados de testes e limitações de cada entrega.
- Separar desenvolvimento, homologação e produção; proteger dados e credenciais.

## Formação e experiência

**Ciência da Computação — Estácio** — graduação em andamento, conclusão prevista para dezembro de 2028.

**Técnico em Eletrônica — CEP Brazópolis** — formação concluída em dezembro de 2016.

Experiência profissional em manufatura eletrônica SMD, programação de equipamentos, análise de capacidade, rastreabilidade, indicadores e automação de rotinas. Essa trajetória fundamenta minha abordagem de melhoria contínua, investigação de falhas e organização de processos.

## Contato e oportunidades

Aberto a oportunidades em desenvolvimento de software, backend, full-stack, mobile, cloud, integração de sistemas, automação e estágio em tecnologia, em modelos presencial, híbrido ou remoto, inclusive com possibilidade de mudança de cidade.

[LinkedIn](https://www.linkedin.com/in/wallancyraniery/) · [GitHub](https://github.com/wallancyraniery)

---

## English summary

Software developer working across software engineering, backend, full-stack and mobile development, software architecture, cloud, DevOps, database engineering and AI-assisted development. My technical qualification in Electronics and professional experience in industrial process engineering complement my ongoing Computer Science degree (expected December 2028).

My portfolio includes a public distributed financial transaction processor, a private mobile marketplace with documented restricted web acceptance testing on Railway, fleet management and educational planning applications, and a dependency-free artist website published on GitHub Pages. I focus on data integrity, authorization, automated testing, documented decisions and practical delivery, with AI agents supporting implementation and testing. AWS Lightsail infrastructure has been prepared and rehearsed locally; an AWS deployment remains pending. Local tests, restricted acceptance testing and production readiness are treated as separate milestones.

Open to software development opportunities and internships, including remote, hybrid and on-site roles.

[Connect on LinkedIn](https://www.linkedin.com/in/wallancyraniery/)
