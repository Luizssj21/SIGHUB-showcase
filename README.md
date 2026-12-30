# SIGHUB · Gestão administrativa de um hub de educação digital

> Sistema que desenvolvo para o Hub de Educação Digital da Unimontes, onde atuo como bolsista · **em desenvolvimento**
>
> Este repositório é a vitrine pública do projeto. O código-fonte fica em um repositório privado e posso apresentá-lo em uma avaliação técnica.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django_6-092E20?style=flat&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat&logo=inertia&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

## Sobre

O SIGHUB reúne em uma plataforma só a gestão de pessoas, frequência, eventos, inventário, arquivos e reuniões de um hub universitário com bolsistas. Ele substitui fluxos espalhados entre Power BI, Power Apps e Google Drive, e se integra ao Notion e a automações com n8n e WhatsApp. Também gera os indicadores e relatórios usados na prestação de contas do projeto.

## Módulos

- **Pessoas e vínculos:** cadastro da equipe e dos bolsistas, vigência de bolsa, equipes e checklists de entrada, saída e acompanhamento mensal.
- **Frequência e jornada:** escala de plantão, avisos de mudança de horário, horas extras e saldo mensal.
- **Participações e certificados:** eventos, minicursos e submissões, com certificados em PDF enviados por e-mail e validação pública por código.
- **Inventário e empréstimos:** patrimônio com etiquetas em QR Code, empréstimos, reservas e insumos.
- **Repositório de arquivos:** pastas por projeto e equipe, permissões, cotas de espaço e histórico de versões.
- **Reuniões:** pautas, atas, decisões e encaminhamentos.
- **Painel de indicadores:** visão consolidada do hub com exportação em PDF e planilha.
- **Integrações:** API para o n8n e o WhatsApp, leitura de projetos do Notion, webhooks com idempotência e limite de requisições.

## Acesso e segurança

- Três perfis: Administrador, Gestor (a própria equipe) e Bolsista (os próprios registros).
- Controle de permissões por função, trilha de auditoria e cuidados com a LGPD.

## Arquitetura e stack

Monólito moderno com **Django + Inertia.js**: o Django cuida de rotas, autenticação, permissões e regras de negócio, e o React renderiza a interface a partir das views, sem um front-end separado. O código é dividido em apps Django por domínio (accounts, people, frequency, participations, inventory, repository, meetings, dashboard, integrations, audit, notifications).

| Camada | Tecnologias |
| :--- | :--- |
| Back-end | Python, Django 6, inertia-django, Django Ninja (API), ReportLab (PDF), openpyxl |
| Front-end | React 19, TypeScript, Inertia.js 3, Vite, Tailwind CSS 4, shadcn/ui |
| Dados | PostgreSQL 16, armazenamento de arquivos em MinIO |
| Infraestrutura | Docker Compose para produção com Gunicorn, agendador de tarefas e proxy Caddy |
| Qualidade | pytest (mais de 100 testes), verificação de tipos TypeScript, GitHub Actions |

## Telas

_Em breve._

---

**Luiz Fernando** · [LinkedIn](https://www.linkedin.com/in/luiz-fernando-ssj16/) · [Portfólio](https://portfolio-luizssj21.vercel.app/)
