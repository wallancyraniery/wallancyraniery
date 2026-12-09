# Wallancy Raniery

**Desenvolvedor de software | Backend · Full-stack · Mobile**

Desenvolvo aplicações, APIs e integrações, com atenção à consistência dos dados, segurança, testes e entrega de software. Minha formação técnica em Eletrônica e minha experiência em processos industriais SMD complementam a graduação em Ciência da Computação e a atuação em desenvolvimento.

[LinkedIn](https://www.linkedin.com/in/wallancyraniery/) · [Projetos](#projetos-em-destaque) · [English summary](#english-summary)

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
- Homologação web em ambiente restrito, com dados sintéticos e pagamentos simulados.
- Preparação de infraestrutura, rotinas de backup e recuperação e proteções operacionais. Integração de pagamentos de produção em desenvolvimento controlado, desabilitada por padrão.

**Evidência registrada:** 22 verificações online bem-sucedidas no checkpoint de homologação de 1 de dezembro de 2026, além de exercícios documentados de concorrência, recuperação e reinício de serviços. O resultado não equivale à aceitação de uma versão nativa autenticada, lançamento comercial ou validação de pagamentos reais.

`React Native` · `Expo` · `TypeScript` · `Fastify` · `Better Auth` · `PostgreSQL` · `Docker`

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
| Backend | Python, TypeScript, Node.js, Bun, NestJS, Fastify, APIs REST |
| Dados | PostgreSQL, SQL, Drizzle ORM, MikroORM, migrations, transações, autorização |
| Sistemas distribuídos | Mensageria SQS, idempotência, concorrência, inbox/outbox, recuperação |
| Web e mobile | HTML, CSS, JavaScript, React, Next.js, React Native, Expo |
| Engenharia e operação | Linux, Git, Docker, GitHub Actions, Supabase, Vercel, GitHub Pages, testes automatizados |

## Abordagem de engenharia

- Definir escopo, contratos e critérios de aceitação antes de implementar.
- Privilegiar soluções proporcionais ao problema, com responsabilidade sobre dados e permissões.
- Registrar decisões, resultados de testes e limitações de cada entrega.
- Separar desenvolvimento, homologação e produção; proteger dados e credenciais.

## Formação e experiência

**Ciência da Computação** — graduação em andamento, conclusão prevista para dezembro de 2028.

**Técnico em Eletrônica** — formação concluída.

Experiência profissional em manufatura eletrônica SMD, programação de equipamentos, análise de capacidade, rastreabilidade, indicadores e automação de rotinas. Essa trajetória fundamenta minha abordagem de melhoria contínua, investigação de falhas e organização de processos.

## Contato e oportunidades

Aberto a oportunidades em desenvolvimento de software, backend, full-stack, integração de sistemas e estágio em tecnologia, em modelos presencial, híbrido ou remoto.

[LinkedIn](https://www.linkedin.com/in/wallancyraniery/) · [GitHub](https://github.com/wallancyraniery)

---

## English summary

Software developer focused on backend, full-stack and mobile applications. I have a technical qualification in Electronics, a professional background in electronic manufacturing process improvement, and am pursuing a Computer Science degree (expected December 2028).

My portfolio includes a public distributed financial transaction processor, a private mobile marketplace with documented closed web homologation, fleet management and educational planning applications, and a dependency-free artist website published on GitHub Pages. I focus on data integrity, authorization, automated testing, documented engineering decisions and practical delivery. Local tests, restricted homologation and production readiness are treated as separate milestones.

Open to software development opportunities and internships, including remote, hybrid and on-site roles.

[Connect on LinkedIn](https://www.linkedin.com/in/wallancyraniery/)
