# Plano de Negócios, Escopo e Arquitetura: Microlearning SaaS para Equipes de Vendas

Este documento apresenta a análise de produto (Product Management) e arquitetura de software (Senior Engineering) para a concepção, desenvolvimento e validação de uma plataforma SaaS de microlearning gamificado voltada para o treinamento de equipes de vendas em PMEs.

---

## 1. Proposta de Valor e Funcionalidades (MVP)

### 1.1. Core Business e Diferencial Competitivo
O **Core Business** deste SaaS é a **capacitação contínua e de alta retenção de equipes de vendas através de pílulas diárias de conhecimento**. Diferente de plataformas de LMS (Learning Management System) corporativas tradicionais, que são massivas, cansativas e acessadas apenas por obrigação (gerando baixo engajamento), este SaaS foca em:
*   **Microlearning Real (Mobile-First):** Conteúdos que podem ser consumidos em 3 a 5 minutos durante a rotina agitada do vendedor (ex: entre visitas a clientes ou em deslocamentos).
*   **Retenção Científica (Repetição Espaçada):** Quizzes inteligentes que revisitam perguntas respondidas incorretamente em intervalos otimizados para garantir a fixação do conhecimento de produtos, processos e técnicas de contorno de objeções.
*   **Gamificação Orientada a Resultados:** Rankings de equipes, sequências diárias (streaks) e recompensas reais atreladas ao engajamento no app, transformando a rotina de estudos em um hábito de alta performance.

---

### 1.2. Escopo de Funcionalidades do MVP (Mínimo Produto Viável)

Para garantir velocidade de lançamento e baixo custo, o escopo do MVP está dividido estritamente nas personas de maior impacto:

```mermaid
graph TD
    A[Gestor de Vendas / RH] -->|Cria trilhas e acompanha relatórios| B(Painel Administrativo Web)
    C[Vendedor / Aluno] -->|Consome conteúdo e joga quizzes| D(PWA Mobile-First)
    B --> E[(Banco de Dados Centralizado)]
    D --> E
```

#### Persona A: Vendedor (Visão do Aluno / Mobile PWA)
*   **Acesso Simplificado:** Login via *Magic Link* por e-mail ou OTP (One-Time Password), eliminando barreiras de senhas esquecidas.
*   **Feed de Aprendizado Diário:** Tela principal com a "Missão do Dia" (um card de conteúdo com vídeo de até 2 minutos ou carrossel de texto rápido, seguido de um quiz de 3 a 5 perguntas de fixação).
*   **Mecânica de Gamificação:**
    *   **Pontuação (XP/Moedas):** Ganho de moedas virtuais por acertos e conclusão de pílulas.
    *   **Streak Diário:** Indicador visual de quantos dias seguidos o usuário treinou, incentivando a consistência diária.
    *   **Leaderboard (Ranking):** Visualização da pontuação acumulada do mês na equipe ou empresa para estimular a competição saudável.
*   **Painel de Recompensas (Redeem):** Área para visualizar quais recompensas internas (ex: folga, vale-jantar, brindes corporativos) podem ser trocadas com os pontos acumulados.

#### Persona B: Gestor / Administrador (Painel Web)
*   **Dashboard de Engajamento:** Indicadores macro de engajamento (taxa de adesão diária, progresso geral das trilhas e identificação de vendedores com "streaks" ativos).
*   **Gestor de Usuários:** Convite rápido de novos vendedores via e-mail e organização de times/equipes.
*   **Gerenciador de Trilhas de Conteúdo (CRUD):**
    *   Estruturação de módulos compostos por pílulas de conhecimento.
    *   Editor de cards de conteúdo (upload de vídeo ou imagem + texto explicativo curto).
    *   Gerador de Quizzes (questões de múltipla escolha com feedbacks explicativos imediatos para respostas corretas/incorretas).
*   **Cadastro de Recompensas:** Painel simples para cadastrar e gerenciar os prêmios físicos/corporativos disponíveis para resgate.

---

### 1.3. Roadmapping: 3 Funcionalidades Premium (Fases Futuras)

1.  **IA Co-Pilot de Criação e Adaptação:**
    *   *Para o Administrador:* Geração automatizada de trilhas de microlearning e quizzes a partir do upload de PDFs, manuais de produtos ou gravação de calls de vendas (IA processa e divide em pequenos cartões de estudo).
    *   *Para o Vendedor:* Algoritmo adaptativo de perguntas. Se o vendedor erra muito sobre "técnicas de fechamento", a IA personaliza as missões diárias dele para reforçar esse conteúdo específico.
2.  **Batalhas de Conhecimento P2P (Peer-to-Peer):**
    *   Modo de jogo onde um vendedor pode desafiar um colega em tempo real para um quiz rápido de 1 minuto sobre um produto específico. Estimula a competição amigável e dinamiza o aprendizado fora do cronograma padrão.
3.  **Integração com CRM (Closed-Loop Analytics):**
    *   Conexão direta com CRMs de mercado (HubSpot, Salesforce, RD Station). Isso permitirá ao gestor correlacionar diretamente o desempenho de treinamento de um vendedor com suas métricas comerciais reais (ex: "vendedores que completaram a trilha de objeções converteram 18% mais leads").

---

## 2. Arquitetura Tecnológica Recomendada

Para assegurar **baixo custo inicial (infraestrutura gratuita ou quase gratuita no lançamento)**, **alta velocidade de desenvolvimento** e **escalabilidade elástica**, adotaremos uma arquitetura modernizada e Serverless.

```mermaid
flowchart LR
    subgraph Frontend
        PWA[Next.js PWA Client]
    end
    subgraph Backend & Database
        SupaAuth[Supabase Auth]
        SupaDB[(Supabase PostgreSQL)]
        SupaStore[Supabase Storage]
        SupaEdge[Edge Functions]
    end
    subgraph Third-Party Integrations
        Asaas[Asaas/Stripe Payments]
        Resend[Resend Email API]
        Wpp[Twilio / WhatsApp API]
        CFStream[Cloudflare Stream Video]
    end

    PWA --> SupaAuth
    PWA --> SupaDB
    PWA --> SupaStore
    PWA --> CFStream
    SupaEdge --> Asaas
    SupaEdge --> Resend
    SupaEdge --> Wpp
```

### 2.1. Stack Tecnológica

| Camada | Tecnologia Recomendada | Justificativa | Custo Inicial |
| :--- | :--- | :--- | :--- |
| **Frontend (Aluno & Admin)** | **Next.js (React) + TailwindCSS + Shadcn/ui** | Um único repositório que gera um Progressive Web App (PWA) de alta performance para o celular do vendedor e o portal administrativo do gestor. Evita os custos e a burocracia de publicar nas lojas (App Store e Play Store) no MVP. | R$ 0.00 (Plano Hobby Vercel) |
| **Backend & Auth** | **Supabase (Serverless + Edge Functions)** | Gerenciamento de autenticação pronto (OAuth, Magic Links), lógica de banco via serverless functions. Menor tempo de desenvolvimento de infraestrutura de backend. | R$ 0.00 (Plano Gratuito) |
| **Banco de Dados** | **PostgreSQL (nativo do Supabase)** | Robusto, relacional (essencial para gerenciar a hierarquia de Trilhas > Pílulas > Quizzes > Respostas) e escalável por padrão. | R$ 0.00 (Plano Gratuito) |
| **Hospedagem** | **Vercel** | Deployment contínuo integrado com GitHub, CDN global e latência extremamente baixa. | R$ 0.00 (Plano Hobby) |
| **Armazenamento de Arquivos** | **Supabase Storage** | Para hospedar imagens, avatares e mídias estáticas de forma simplificada e segura. | R$ 0.00 (Até 1GB grátis) |

### 2.2. APIs e Integrações de Terceiros

*   **Gateway de Pagamento: Asaas ou Stripe**
    *   *Propósito:* Faturamento automático recorrente (assinatura mensal/anual) e suporte nativo a PIX parcelado ou cartão de crédito.
    *   *Custo:* Apenas taxas percentuais por transação bem-sucedida (Pay-as-you-go).
*   **Notificações & E-mails: Resend (E-mail) & Twilio/WppConnect (WhatsApp)**
    *   *Propósito:* Envio de e-mails de onboarding/login e alertas diários automáticos via WhatsApp (ex: "Seu streak de 12 dias está prestes a quebrar! Responda o quiz de hoje em 2 minutos").
    *   *Custo:* Resend possui plano gratuito generoso (3.000 e-mails/mês). API de WhatsApp cobra por sessão/mensagem enviada, ideal para escalar sob demanda.
*   **Hospedagem e Player de Vídeo: Cloudflare Stream**
    *   *Propósito:* Hospedagem barata de vídeos curtos de treinamento, oferecendo streaming adaptativo baseado na velocidade de internet do vendedor (mobile/4G) e impedindo cópia/download fácil do conteúdo da empresa.
    *   *Custo:* Cobrança baseada em minutos de vídeo armazenados e visualizados (extremamente econômico comparado a Vimeo Pro).
*   **Inteligência Artificial (Opcional MVP): OpenAI API (GPT-4o-mini)**
    *   *Propósito:* Empregar no backend para ajudar o administrador a criar quizzes sugeridos a partir de textos curtos colados no sistema.
    *   *Custo:* Muito baixo (frações de centavos de dólar por cada requisição no modelo mini).

---

## 3. Modelo de Negócio e Monetização

O modelo de monetização B2B deve estar diretamente alinhado ao valor gerado: equipes engajadas vendendo mais.

### 3.1. Modelos de Cobrança Sugeridos

1.  **SaaS B2B por Assento Ativo (Per-User / Per-Seat):**
    *   A empresa paga uma mensalidade fixa de acordo com a quantidade de vendedores ativos cadastrados na plataforma.
    *   *Vantagem:* Escala organicamente à medida que o time de vendas da empresa cliente cresce.
2.  **Planos Anuais com Desconto (Anual Commitment):**
    *   Contrato anual pago em 12 parcelas ou à vista com desconto de 15% a 20%. Melhora o LTV (Lifetime Value) e o fluxo de caixa inicial do SaaS, reduzindo o *churn* (cancelamento).

---

### 3.2. Estrutura de Precificação Fictícia (Baseada no Mercado Brasileiro de PMEs)

Propõe-se uma estratégia de 3 tiers de preços para simplificar a decisão do comprador (RH ou Diretor Comercial):

| Plano | Capacidade / Usuários | Recursos Incluídos | Preço Sugerido (Mensal) | Preço Sugerido (Anualizado) |
| :--- | :--- | :--- | :--- | :--- |
| **Starter** | Até 15 usuários ativos | Trilhas de microlearning ilimitadas, gamificação padrão (XP, Streaks, Leaderboard), suporte por e-mail. | **R$ 299 / mês** | Equivalent a **R$ 249 / mês** |
| **Growth** | Até 50 usuários ativos | Tudo do Starter + Integração com WhatsApp para alertas, criador de quizzes auxiliado por IA, relatórios semanais de performance por e-mail para os gestores. | **R$ 799 / mês** | Equivalente a **R$ 679 / mês** |
| **Enterprise** | Acima de 50 usuários | Tudo do Growth + Integração com CRM de preferência, Single Sign-On (SSO) para funcionários, marca personalizada (White-label), e gerente de sucesso (CS) dedicado. | **Sob Consulta** (Min. R$ 1.999/mês) | Contrato Anual Customizado |

---

## 4. Roadmap de Desenvolvimento e Validação

Uma abordagem Lean Startup prioriza validar a dor do mercado e o engajamento real antes de focar na escalabilidade total do código.

```mermaid
gantt
    title Cronograma Executivo de Lançamento (MVP)
    dateFormat  YYYY-MM-DD
    section Fase 1: Design & UX
    Mapeamento de Fluxos e Figma UI/UX      :active, f1, 2026-05-01, 21d
    section Fase 2: Dev Core
    Setup Supabase & Front-End Next.js    :f2, after f1, 42d
    section Fase 3: Integrações
    Gateway de Pagamentos & Notificações   :f3, after f2, 14d
    section Fase 4: Piloto
    Soft Launch & Feedback Loop            :active, f4, after f3, 30d
```

### 4.1. Roadmap de Execução (Fases 1 a 4)

*   **Fase 1: Concepção, Wireframes e Design UI/UX (Semanas 1 a 3)**
    *   Mapeamento detalhado da jornada do usuário (do login ao quiz diário).
    *   Criação de protótipos de alta fidelidade no Figma (Mobile-First para o vendedor e Web Desktop para o painel administrativo).
    *   *Design System:* Paleta de cores vibrantes com alto contraste, utilizando elementos de feedback visual rápidos (verde para acerto, vermelho para erro, animação de chamas para streaks).
*   **Fase 2: Desenvolvimento Core do MVP (Semanas 4 a 9)**
    *   **Banco de Dados:** Modelagem lógica no PostgreSQL (tabelas de perfis, empresas, trilhas, pílulas, perguntas, logs de respostas e resgate de prêmios).
    *   **Área do Vendedor (PWA):** Construção da interface do quiz e visualização de recompensas integrada ao banco de dados Supabase.
    *   **Área Administrativa Web:** Desenvolvimento do painel web simplificado para cadastro de novos cursos e convite rápido a novos vendedores.
*   **Fase 3: Integrações e Ajustes (Semanas 10 a 11)**
    *   Integração do faturamento e assinaturas via Stripe/Asaas no painel administrativo.
    *   Configuração do fluxo de e-mails e das mensagens automáticas de engajamento diário no WhatsApp.
    *   Testes de resiliência e usabilidade em conexões móveis fracas (3G/4G instável).
*   **Fase 4: Soft Launch e Iteração Rápida (Semana 12+)**
    *   Disponibilização da plataforma para um grupo controlado de 3 a 5 empresas parceiras (em caráter de Beta Fechado gratuito ou com preço subsidiado).
    *   Monitoramento diário dos KPIs de usabilidade (tempo médio de resposta, abandono no meio do quiz e retenção semanal).

---

### 4.2. Como Validar a Ideia sem Escrever Código (Lean Validation)

Antes de contratar desenvolvedores ou iniciar a programação, utilize duas táticas de validação de mercado para certificar a demanda do cliente B2B e o engajamento do usuário final:

#### Tática A: Teste de Fumaça (Smoke Test - Validação B2B)
1.  **Construa uma Landing Page de Alta Conversão:** Utilize plataformas low-code/no-code (ex: Framer ou Landingi) para estruturar uma página direcionada a Diretores Comerciais e Gerentes de RH.
2.  **Apresente a Dor e a Solução:** Destaque o problema do esquecimento imediato de treinamentos corporativos tradicionais e apresente telas simuladas do seu Figma (vídeos curtos, quizzes no celular, ranking do time).
3.  **Botão de Ação Clássico:** Insira uma chamada clara para ação: *"Quero treinar minha equipe de vendas"*.
4.  **Pesquisa de Qualificação:** Ao clicar, direcione o usuário para um formulário rápido (ex: Typeform ou Tally) perguntando:
    *   Quantos vendedores estão no seu time atualmente?
    *   Qual o maior desafio de treinamento hoje (falta de tempo, esquecimento de produtos, resistência a plataformas)?
    *   Você estaria disposto a participar de um teste piloto de 14 dias com a sua equipe?
5.  **Critério de Sucesso:** Se obtiver mais de 30 leads qualificados (PMEs com 5+ vendedores) a um custo aceitável de aquisição por tráfego pago (LinkedIn Ads / Google Ads), há tração de compra.

#### Tática B: O MVP Concierge (Validação de Engajamento do Vendedor)
1.  **Venda um Piloto Manual:** Aborde 2 ou 3 gestores de vendas locais de PMEs e ofereça um "Programa Experimental de Treinamento Dinâmico de 1 Semana via WhatsApp" de forma totalmente manual.
2.  **Operação Manual Diária (Sem Código):**
    *   Toda manhã, envie no grupo de WhatsApp dos vendedores uma pílula de conhecimento curta (um texto direto de 3 parágrafos ou uma imagem sintetizada).
    *   Anexe um link único do Google Forms ou Tally contendo exatamente 3 perguntas de múltipla escolha sobre aquele tema.
    *   No final do dia, tabule as respostas manualmente em uma planilha, crie uma imagem simples simulando o "Ranking Diário" e envie no grupo com mensagens de parabéns aos líderes.
    *   Ofereça um prêmio simbólico (ex: um iFood Card de R$ 50) para quem terminar no topo da classificação no fim da semana.
3.  **Métricas de Sucesso Cruciais:**
    *   *Engajamento:* Os vendedores abriram e responderam os formulários de forma recorrente ao longo dos 5 dias úteis sem cobranças excessivas do gestor?
    *   *Retenção:* O índice de acerto nas perguntas de fixação melhorou ao longo da semana?
    *   *Percepção do Gestor:* O gerente de vendas percebeu o time comentando sobre o ranking e aplicando o conhecimento no dia a dia?
    *   Se a resposta a estes pontos for positiva operando manualmente, o desenvolvimento do PWA gamificado automatizado está 100% justificado.
