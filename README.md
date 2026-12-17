# 🚗 App Motoristas

<p align="center">
  <a href="docs/images/motoristas.webp"><img src="docs/images/motoristas.webp" alt="Tela do App Motoristas com resumo de ganhos e corridas" width="47%"></a>
  <a href="docs/images/motoristas-corridas.webp"><img src="docs/images/motoristas-corridas.webp" alt="Histórico de corridas do App Motoristas" width="47%"></a>
</p>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-22272E?style=for-the-badge&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A52A2A?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-A93059?style=for-the-badge&logo=chartdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

## 📋 Sobre o projeto

O **App Motoristas** é um sistema web para quem dirige por aplicativos e precisa reunir corridas de várias plataformas para entender quanto realmente recebeu após os gastos.

### Como funciona na prática

1. Registre as corridas e seus custos. Os lançamentos podem ser consultados e editados no histórico, e o sistema calcula a receita líquida a partir dos valores informados.
2. O painel apresenta métricas e gráficos por período e plataforma. O histórico disponível e a exportação em CSV variam conforme o plano.

### Como o projeto é construído

O Flask serve a aplicação, o SQLAlchemy gerencia os dados e o Chart.js exibe os gráficos. Os planos usam cobrança Pix via Asaas, com modo de simulação para demonstração.

## ✨ Funcionalidades

- Autenticação de usuários (cadastro, login, logout e recuperação de senha em modo demo)
- CRUD completo de corridas com cálculo automático de receita líquida
- Dashboard com métricas e gráficos por período e plataforma
- Planos de assinatura (mensal, trimestral, anual)
- Pagamento via PIX com Asaas (e fallback de simulação)
- Exportação de relatório CSV (por nível de plano)

## 🛠️ Tecnologias

- Python + Flask
- SQLAlchemy + Flask-Migrate
- Flask-Login
- Bootstrap + Chart.js
- SQLite (desenvolvimento) / PostgreSQL (produção, via `psycopg`)

## 📦 Requisitos

- Python `3.13` (compatível)
- `pip`

Observação: as dependências já foram atualizadas para compatibilidade com Python 3.13.

## 🚀 Como executar

1. Criar e ativar ambiente virtual:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Instalar dependências:

```powershell
pip install -r requirements.txt
```

3. Criar `.env` (base no `.env.example`):

```env
SECRET_KEY=sua_chave_secreta
DATABASE_URL=sqlite:///motoristas.db
ASAAS_API_KEY=
ASAAS_WALLET_ID=
ASAAS_API_URL=https://sandbox.asaas.com/api/v3
PASSWORD_RESET_DEMO=false
```

4. Executar:

```powershell
python web/app.py
```

App disponível em `http://localhost:5000`.

## 🗂️ Estrutura do projeto

```text
app_motorista/
├── .env.example             # Modelo das variáveis de ambiente
├── requirements.txt         # Dependências do sistema web
├── web/                     # Código da aplicação Flask
│   ├── app.py               # Inicialização do aplicativo e registro dos módulos
│   ├── config.py            # Configurações de ambiente, banco e pagamento
│   ├── models.py            # Modelos de usuários, corridas e assinaturas
│   ├── blueprints/          # Módulos de rotas da aplicação
│   │   ├── auth.py          # Cadastro, login e recuperação de senha
│   │   ├── corridas.py      # Cadastro de corridas e cálculo dos custos
│   │   ├── dashboard.py     # Indicadores, filtros e exportação
│   │   └── subscription.py  # Planos, cobranças Pix e gerenciamento de assinatura
│   ├── templates/           # Páginas da aplicação renderizadas pelo Flask
│   └── static/              # Estilos e scripts executados no navegador
├── docs/                    # Arquivos de apoio à documentação
│   └── images/              # Capturas do painel e do histórico de corridas
└── README.md                # Documentação do projeto
```

## 🔐 Segurança

- Senhas com hash (Werkzeug)
- Controle de sessão com Flask-Login
- Variáveis sensíveis via `.env`
- `.gitignore` preparado para evitar versionamento de segredos e banco local

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
