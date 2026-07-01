# 🏨 Stay Vanilla — Modern Version

> ⚡ **Nota de Arquitetura: Do Vanilla ao Moderno**
>
> - **Este Repositório:** Evolução modular e escalável utilizando as ferramentas mais consolidadas e modernas do mercado.
>   <br />
> - **Versão Core Engine:** Abordagem purista feita 100% no braço com a _Vanilla Tech Stack_ (Zero Frameworks).
>   - Acesse em: **[Stay Vanilla — Core Engine](https://github.com/Dev-HideyukiTakahashi/stay-vanilla-core)**.

---

## 📌 Sobre o Projeto

O **Stay Vanilla (Modern)** é o sistema e portal de reservas para um hotel boutique de luxo. Este repositório representa a evolução do ecossistema, redesenhado para cenários de alta concorrência, escala e produção industrial.

O grande diferencial estratégico aqui é demonstrar a maestria na aplicação de frameworks modernos. Esta versão manifesta a habilidade de orquestrar ferramentas de mercado sob padrões rigorosos de tipagem, performance de banco de dados e arquitetura assíncrona de alta performance.

---

## 🔗 Links Úteis e Documentação Completa

- 📝 **Documentação (PRD, Requisitos & Regras de Negócio):** [Acesse o PRD no Notion](https://app.notion.com/p/StayVanilla-Sistema-de-Reservas-de-Hotel-3043a302750380d8abd8d02dc3fff408?source=copy_link)
- 🎨 **Design System & Protótipo:** [Acesse o Layout no Figma](https://www.figma.com/design/Cu6MJr49WRyYNSFK5LBram/stay-vanilla?node-id=0-1&t=yxpa03HHgnNWHn2a-1)

---

## 🛠️ Stack Tecnológica (Modern & Production-Ready)

- **Backend:** Fastify, TypeScript, Zod.
- **ORM & Banco:** Prisma ORM integrado ao PostgreSQL (Containers gerenciados via Docker).
- **Frontend:** React, Vite.

---

## 🚀 Destaques de Engenharia & Arquitetura

- **Tipagem Estrita Fim-a-Fim:** Contratos de API blindados via TypeScript integrados aos esquemas do Zod, garantindo validação de payloads na borda da requisição.
- **Modelagem e Migrações Automatizadas:** Banco de dados relacional robusto com relacionamentos, chaves estrangeiras e índices otimizados gerenciados pelo Prisma.
- **Garantia ACID & Isolamento:** Controle rigoroso de concorrência e transações via banco de dados para eliminar cenários de _Overbooking_ em agendamentos paralelos.
- **Segurança e JWT:** Autenticação stateless baseada em tokens JWT estruturados com controle de acesso baseado em funções (`RBAC - ADMIN vs GUEST`).
- **Componentização e Reatividade:** Interface SPA fluida construída em React, aplicando estratégias avançadas de renderização para evitar re-renders desnecessários.

---

## 💼 Regras de Negócio Implementadas (Resumo)

1. **Regimes Específicos & Concierge:** Alinhamento automático de consumos e comodidades extras acoplados à reserva ativa.
2. **Janelas de Horário Estritas:** Check-in às 14h e Check-out até as 11h, com gatilho automático de diária extra por atraso.
3. **Rotinas Automatizadas:** Cancelamento automatizado via jobs agendados para registros de _No-Show_ às 20h00, liberando o inventário em tempo real.

---

## 🔧 Como Executar o Projeto

### Pré-requisitos

- Node.js instalado (Versão utilizada: **v24.16.0**)
- Docker e Docker Compose configurados

### Passo a Passo

```bash
# 1. Clone o repositório
git clone [https://github.com/Dev-HideyukiTakahashi/stay-vanilla-modern.git](https://github.com/Dev-HideyukiTakahashi/stay-vanilla-modern.git)

cd stay-vanilla-modern

# 2. Suba o banco de dados PostgreSQL via Docker
docker-compose up -d

# 3. Instale as dependências e rode as migrações do Prisma
npm install
npm db:setup

# 4. Inicie o servidor de desenvolvimento (Híbrido)
npm run dev

# 5. Acesse no navegador:
http://localhost:5173
```

💡 Nota: O arquivo `.env` foi mantido no repositório apenas para facilitar a inicialização e apresentação. Em produção, ele seria ignorado via .gitignore.

---

✉️ Contato & Portfólio
LinkedIn: [Hideyuki Takahashi](https://www.linkedin.com/in/dev-hideyukitakahashi/)

E-mail: dev.hideyukitakahashi@gmail.com
