# Planeja Inclusão — planejamento e acompanhamento educacional individualizado

**Produto da Improve · Versão operacional em validação · Código-fonte privado**

[Voltar ao perfil](../README.md) · [Conhecer o histórico do Percurso](percurso.md)

[Problema](#o-problema) · [Funcionamento](#como-funciona) · [Engenharia](#engenharia-e-decisões) · [Evidências](#evidências-de-qualidade-e-limites) · [Evolução](#evolução-e-próximos-passos)

> O Planeja Inclusão é uma ferramenta de apoio ao planejamento educacional. Não realiza diagnóstico, não prescreve intervenções e não substitui decisões de profissionais, documentos institucionais ou avaliação de evidência independente. A demonstração utiliza exclusivamente cenários e informações fictícias.

## O problema

Entre a observação das necessidades educacionais e a construção de um plano aplicável há um trabalho importante: contextualizar barreiras, reconhecer potencialidades, formular objetivos, comparar alternativas, registrar adaptações e rever decisões.

O Planeja Inclusão investiga como tornar esse percurso mais organizado e rastreável, **sem transformar sugestões em decisões automáticas**. O profissional mantém o controle sobre o que registrar, selecionar, modificar, rejeitar e levar para revisão.

A iniciativa surgiu do **Percurso**, um protótipo de Discovery que explorava a sequência avaliação → indicadores → habilidades → objetivos → atividades → documento. O produto atual é uma evolução arquitetural e funcional, não apenas uma mudança de nome. A [página histórica do protótipo](percurso.md) preserva capturas reais daquela etapa, com identificação explícita de que não são da versão presente.

## Como funciona

| Etapa | Possibilidades implementadas |
| --- | --- |
| Contextualização | Registrar observações, potencialidades, interesses, barreiras, apoios e condições para planejamento, sem realizar diagnóstico |
| Objetivos | Elaborar, editar, reorganizar ou rejeitar objetivos, preservando a decisão do profissional |
| Orientações | Consultar dez fichas de orientação em síntese, com fontes, pré-condições e limitações declaradas; não são prescrições ou recomendações validadas |
| Atividades | Explorar doze atividades demonstrativas, comparar condições de aplicação, adaptar ou registrar propostas próprias |
| Revisão | Conferir as escolhas e pendências antes de compor um documento de planejamento |
| Saída | Visualizar a prévia, exportar PDF ou arquivo JSON v2 editável, com importação explícita e migração controlada de arquivos v1 |

PEI, PDI e PAEE são tratados como **finalidades institucionais distintas**, não como formulários oficiais intercambiáveis. A composição final depende de revisão profissional e das exigências de cada instituição.

### Uma decisão relevante sobre dados

O serviço de autenticação identifica **profissionais**, não estudantes. O conteúdo individual de um planejamento fica na memória da aba e em arquivos baixados **somente por decisão explícita do usuário**. A aplicação não possui cadastro de estudantes, salvamento automático em nuvem ou envio de planos a serviços de IA.

Isso reduz a superfície de tratamento remoto de dados, mas impõe limites: o trabalho pode se perder ao recarregar ou fechar a aba, e o usuário é responsável pela guarda dos arquivos que exportar. Nenhum plano deve ser preenchido com dados reais de estudantes nesta etapa de validação.

## Engenharia e decisões

| Área | Implementação e propósito |
| --- | --- |
| Interface | Next.js 16, React 19, TypeScript estrito e Tailwind CSS; organização do fluxo e respostas de interface |
| Identidade | Supabase Auth dedicado; validação de identidade no servidor e rotas protegidas; sem cadastro público na versão hospedada |
| Segurança | Validação de origem e entrada, cookies de sessão, redirecionamentos controlados, respostas privadas sem cache e recusa de cadastro no servidor |
| Estado de trabalho | Memória temporária da aba, com importação/exportação local explícita e contrato de arquivo versionado |
| Conteúdo de apoio | Catálogo demonstrativo com autoria, versão, referências, limites e estado editorial; escolha humana explícita |
| Qualidade | Vitest, Playwright, TypeScript, ESLint, auditoria de dependências e GitHub Actions |
| Hospedagem | Projeto Netlify em modo privado e Supabase exclusivo; autenticação hospedada ainda sem homologação completa |

### Fronteiras intencionais

O catálogo e as orientações são conteúdo genérico de apoio, enquanto os registros específicos do plano permanecem no dispositivo. Nenhum resultado educacional é inferido automaticamente a partir de um diagnóstico.

Os fluxos de login e recuperação foram implementados, mas a demonstração online continua restrita: **o comportamento real de sessão, cookies, proxy e callback na Netlify, assim como o envio de e-mails externos, ainda precisa de testes hospedados**. A existência de uma implantação técnica não significa acesso aberto ao produto.

### Fluxo conceitual da versão atual

~~~mermaid
flowchart TD
    A[Profissional autenticado] --> B[Contexto e observações]
    B --> C[Objetivos editáveis]
    C --> D[Consulta de orientações e atividades]
    D --> E[Seleção, adaptação ou rejeição]
    E --> F[Revisão do planejamento]
    F --> G[Prévia e exportação explícita]
    G --> H[PDF ou JSON local]
~~~

O diagrama resume o comportamento funcional pretendido e exercitado localmente; **não é uma captura de tela** nem prova de uso em instituição.

## Evidências de qualidade e limites

Na revisão técnica de 3 de novembro de 2026, o checkpoint privado da fase P3 registrou os seguintes resultados, repetidos com sucesso em execuções separadas de GitHub Actions para push e pull request:

| Evidência | Resultado e alcance |
| --- | --- |
| Testes unitários | **215 aprovados**, em código e componentes |
| Testes de planejamento no navegador | **20 aprovados**, com cenários sintéticos |
| Testes de segurança no navegador | **7 aprovados**, no ambiente controlado |
| Autenticação real local | **11 cenários obrigatórios aprovados**, com Supabase dedicado e e-mails capturados localmente; não equivale a Auth hospedado |
| Qualidade de compilação | Typecheck, lint, build e instalação reproduzível aprovados |
| Auditoria de dependências | Nenhum achado de produção no gate registrado; pendências moderadas de desenvolvimento permanecem documentadas sob exceção temporária |

Os workflows e o código-fonte são privados. Os números descrevem a execução verificada no checkpoint, não uma garantia de ausência de falhas, segurança integral ou eficácia pedagógica.

As dez fichas de orientação ainda exigem **revisão profissional independente** e verificação de correspondência com as fontes originais, pertinência ao contexto brasileiro e limitações de uso. Parte do conteúdo demonstrativo carrega restrições **CC BY-NC 4.0**; titularidade e licenças precisam ser resolvidas antes de exploração comercial. A acessibilidade de PDF e a conformidade com requisitos institucionais também não estão certificadas.

## Evolução e próximos passos

O produto está em preparação para sessões com profissionais usando **exclusivamente dados fictícios**. O próximo ciclo prevê validar a autenticação hospedada, a entrega de e-mails e o comportamento de sessões; depois observar a compreensão do fluxo, registrar dificuldades e revisar as orientações com especialistas.

Não há anúncio de lançamento público, contratação institucional, resultado educacional medido ou disponibilidade comercial nesta etapa.

## Contribuição técnica e de produto

O trabalho combina Discovery, definição de escopo, modelagem do fluxo, decisões de privacidade, implementação web, revisão de arquitetura, testes automatizados e organização de evidências. Demonstra a capacidade de transformar um problema aberto em um sistema funcional, com decisões explícitas sobre o que ainda não foi validado.

O **código-fonte do Planeja Inclusão permanece privado**, assim como o da LocOrienta. Esta página é uma apresentação pública de produto e engenharia; não disponibiliza dados de usuários, credenciais nem detalhes operacionais sensíveis.

---

### English overview

**Planeja Inclusão** is a private-source web product under technical and professional validation. It supports educational professionals in organizing contextual observations, editable objectives, guidance, activity adaptations, and reviewable plans. Users explicitly export local PDF or versioned JSON files; individual planning content is not stored in a cloud database.

Built with Next.js, React, TypeScript, Supabase Auth, Vitest, Playwright, and GitHub Actions. Local and CI tests have passed, but hosted authentication, email delivery, independent professional review, and commercial content rights remain pending. The product is not publicly launched.

[Back to the public portfolio](../README.md)
