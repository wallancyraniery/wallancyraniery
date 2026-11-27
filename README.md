# Wallancy Raniery

**Desenvolvedor de Software | Backend · Full-stack · Mobile**

Desenvolvo aplicações, APIs e integrações com foco em confiabilidade, segurança e resolução de problemas reais. Minha experiência em processos industriais e eletrônica SMD contribui para uma abordagem orientada a dados, melhoria contínua e resultados verificáveis.

[LinkedIn](https://www.linkedin.com/in/wallancyraniery/) · [Projetos em destaque](#projetos-em-destaque) · [English summary](#english-summary)

## Competências técnicas

| Área | Tecnologias e práticas |
| --- | --- |
| Backend | Python, Node.js, Bun, TypeScript, NestJS, Fastify, APIs REST |
| Dados e sistemas distribuídos | PostgreSQL, SQL, Drizzle ORM, MikroORM, SQS, transações, idempotência, inbox/outbox |
| Web e mobile | React, Next.js, React Native, Expo, JavaScript, TypeScript |
| Engenharia e infraestrutura | Linux, Docker, Git, GitHub Actions, Supabase, Vercel, migrations, testes automatizados |

## Projetos em destaque

### 01 · [Processador distribuído de transações financeiras](https://github.com/wallancyraniery/jungle-backend-challenge)

**Desafio técnico · Código-fonte público**

Backend que processa operações financeiras por HTTP e mensageria, protegendo a consistência do saldo sob concorrência, entregas duplicadas e interrupções de processos.

- Precisão monetária com `bigint` e PostgreSQL `numeric`, ledger imutável e reconciliação.
- Idempotência persistente, transações atômicas, inbox/outbox e workers de recuperação.
- Validação local com PostgreSQL, mensageria SQS emulada e múltiplas instâncias.

**Resultado observado:** 288 operações sintéticas nos ensaios de carga, sem erros técnicos e com todas as carteiras conciliadas. Os resultados são locais, não representam capacidade de produção.

`TypeScript` · `Bun` · `NestJS` · `PostgreSQL` · `MikroORM` · `SQS` · `Docker`

[Repositório e instruções](https://github.com/wallancyraniery/jungle-backend-challenge) · [Arquitetura](https://github.com/wallancyraniery/jungle-backend-challenge/blob/main/ARCHITECTURE.md) · [Resultados de carga](https://github.com/wallancyraniery/jungle-backend-challenge/blob/main/docs/desempenho.md)

### 02 · [LocOrienta — gestão de locadoras de veículos](projects/locorienta.md)

**Implantação piloto · Código-fonte privado**

Plataforma de gestão de frota, publicação de veículos e acompanhamento de interessados, com autenticação, isolamento entre organizações e controle de acesso.

<a href="projects/locorienta.md"><img src="projects/assets/locorienta/plataforma_inteligente_para_locadoras.png" width="380" alt="Apresentação ilustrativa da interface da LocOrienta"></a>

*Imagem ilustrativa com dados demonstrativos.*

`Next.js` · `React` · `TypeScript` · `PostgreSQL` · `Drizzle` · `Supabase`

[Apresentação técnica](projects/locorienta.md) · [Vitrine pública](https://locacao-carros.vercel.app) · [Arquitetura e segurança](projects/locorienta.md#engenharia-e-tecnologias)

### 03 · [Planeja Inclusão — planejamento educacional individualizado](projects/planeja-inclusao.md)

**Versão operacional em validação · Código-fonte privado**

Aplicação web de apoio à organização de observações, objetivos, orientações e planos educacionais, com exportação em PDF, arquivo JSON editável, autenticação e separação entre identidade profissional e dados de planejamento.

`Next.js` · `React` · `TypeScript` · `Supabase Auth` · `Vitest` · `Playwright`

[Apresentação técnica](projects/planeja-inclusao.md) · [Evidências e limites](projects/planeja-inclusao.md#evidências-de-qualidade-e-limites)

<details>
<summary>Histórico do produto: protótipo Percurso</summary>

O protótipo explorou o fluxo avaliação → indicadores → habilidades → objetivos → atividades → documento. As capturas disponíveis são históricas e utilizam dados fictícios.

[Conhecer o protótipo e suas capturas](projects/percurso.md)

</details>

### 04 · Aplicação mobile e backend — projeto privado

**Desenvolvimento em andamento · Validação local**

Desenvolvimento de uma aplicação mobile integrada a uma API e banco relacional, com autenticação, permissões, persistência, fluxos de negócio e testes de integração. O código e os detalhes comerciais são mantidos em caráter privado. A homologação externa e a validação nativa final estão pendentes.

`React Native` · `Expo` · `TypeScript` · `Fastify` · `PostgreSQL`

## Formação e experiência

**Ciência da Computação — graduação em andamento**  
Previsão de conclusão: dezembro de 2028.

Experiência profissional anterior em processos de manufatura eletrônica SMD, programação de equipamentos, análise de capacidade e rastreabilidade, indicadores operacionais e automação de rotinas. Essa trajetória complementa minha atuação no desenvolvimento de sistemas e na análise de problemas operacionais.

## Oportunidades

Aberto a oportunidades em desenvolvimento backend, full-stack, integração de sistemas e estágio em tecnologia. Disponível para atuação presencial, híbrida ou remota, inclusive mudança de cidade.

**Contato:** [LinkedIn](https://www.linkedin.com/in/wallancyraniery/) · [GitHub](https://github.com/wallancyraniery)

---

## English summary

Software developer focused on backend, full-stack and mobile engineering, with a background in electronics manufacturing and industrial process improvement.

My portfolio includes a public distributed financial transaction processor validated with PostgreSQL and emulated SQS, private web applications for fleet operations and educational planning, and ongoing private mobile/backend development. I focus on data consistency, authorization, system integration, automated testing and practical software delivery.

Computer Science undergraduate, expected graduation in December 2028. Open to backend, full-stack and software engineering opportunities, including internships, remote, hybrid and on-site roles.

[Connect on LinkedIn](https://www.linkedin.com/in/wallancyraniery/)
