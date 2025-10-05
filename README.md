'''
# Sistema de Fidelidade SaaS

Este é um sistema web SaaS completo para programas de fidelidade, desenvolvido para ser flexível e multi-tenant. Ele permite que múltiplas empresas gerenciem seus próprios programas de pontos, prêmios e cupons de desconto.

O projeto foi construído com uma arquitetura moderna, utilizando as seguintes tecnologias:

- **Backend:** Python com FastAPI
- **Frontend (Portal Administrativo):** React.js
- **Frontend (Portal do Cliente):** React.js
- **Banco de Dados:** SQLAlchemy com suporte para PostgreSQL e SQLite (para desenvolvimento)

## Arquitetura

O sistema é dividido em três componentes principais:

1.  **API Backend (`/api`):** Uma API RESTful robusta que lida com toda a lógica de negócios, incluindo autenticação, gerenciamento de dados e as regras de fidelidade.
2.  **Portal Administrativo (`/admin-portal`):** Uma aplicação de página única (SPA) em React que permite aos administradores do sistema e das empresas gerenciarem todos os aspectos do programa de fidelidade.
3.  **Portal do Cliente (`/client-portal`):** Uma SPA em React onde os clientes finais podem consultar seu saldo de pontos, histórico e cupons disponíveis.

## Como Executar o Projeto

Siga os passos abaixo para configurar e executar o ambiente de desenvolvimento local.

### Pré-requisitos

- Python 3.10+
- Node.js 16+
- `pnpm` (ou `npm`/`yarn`)

### 1. Configurar e Iniciar a API (Backend)

Primeiro, vamos configurar e iniciar o servidor da API.

```bash
# Navegue até o diretório da API
cd api

# Instale as dependências do Python
pip install -r requirements.txt

# Inicialize o banco de dados com dados de exemplo (usando SQLite)
python3 init_db.py

# Inicie o servidor da API
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

A API estará disponível em `http://localhost:8000`.

### 2. Iniciar o Portal Administrativo (Frontend)

Em um **novo terminal**, inicie a aplicação React para o portal administrativo.

```bash
# Navegue até o diretório do portal administrativo
cd admin-portal

# Instale as dependências do Node.js
pnpm install

# Inicie o servidor de desenvolvimento
pnpm run dev --host
```

O portal administrativo estará acessível em `http://localhost:5173`.

**Credenciais de Acesso (Admin):**
- **Usuário:** `admin`
- **Senha:** `admin123`

### 3. Iniciar o Portal do Cliente (Frontend)

Em um **terceiro terminal**, inicie a aplicação React para o portal do cliente.

```bash
# Navegue até o diretório do portal do cliente
cd client-portal

# Instale as dependências do Node.js
pnpm install

# Inicie o servidor de desenvolvimento em uma porta diferente
pnpm run dev --host --port 5174
```

O portal do cliente estará acessível em `http://localhost:5174`.

**CPFs de Teste:**
- `123.456.789-00` (João Silva)
- `987.654.321-00` (Maria Santos)
- `456.789.123-00` (Pedro Costa)

## Estrutura do Projeto

```
loyalty_system/
├── api/                  # Código-fonte do backend (FastAPI)
│   ├── main.py           # Arquivo principal da API
│   ├── models.py         # Modelos do banco de dados (SQLAlchemy)
│   ├── schemas.py        # Schemas de dados (Pydantic)
│   ├── services.py       # Lógica de negócios
│   ├── auth.py           # Autenticação e segurança
│   ├── database.py       # Configuração do banco de dados
│   ├── init_db.py        # Script de inicialização do DB
│   └── requirements.txt  # Dependências do Python
├── admin-portal/         # Código-fonte do portal administrativo (React)
│   ├── src/
│   │   └── App.jsx       # Componente principal
│   └── ...
├── client-portal/        # Código-fonte do portal do cliente (React)
│   ├── src/
│   │   └── App.jsx       # Componente principal
│   └── ...
├── db_schema.md          # Documentação do esquema do banco de dados
└── README.md             # Este arquivo
```

## Próximos Passos

Este projeto é uma base sólida e funcional. Para evoluir para um ambiente de produção, os seguintes passos são recomendados:

1.  **Configurar um Banco de Dados de Produção:** Substituir o SQLite por uma instância do PostgreSQL.
2.  **Gerenciamento de Segredos:** Mover chaves secretas e credenciais para variáveis de ambiente.
3.  **Containerização:** Utilizar Docker e Docker Compose para simplificar o deploy.
4.  **Testes Automatizados:** Implementar testes unitários e de integração para a API.
5.  **Melhorias no Frontend:** Conectar todos os botões e funcionalidades dos portais com a API.
'''
