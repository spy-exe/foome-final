# Foome

Aplicativo de delivery de comida — projeto acadêmico. App mobile em **React Native (Expo)** consumindo uma **API REST em FastAPI** com banco **PostgreSQL**.

## Stack

- **App:** React Native 0.81 + Expo SDK 54, React Navigation, Axios
- **Backend:** FastAPI, SQLAlchemy, Alembic, autenticação JWT (access + refresh)
- **Banco:** PostgreSQL 16
- **Testes:** Jest (unitários/integração) e Maestro (fluxos E2E)

## Estrutura

```
.
├── App.js, index.js        # entrada do app Expo
├── screens/                # telas (Home, Restaurante, Carrinho, Perfil, ...)
├── components/             # componentes reutilizáveis
├── contexts/               # estado global (auth, carrinho, tema)
├── services/               # camada de acesso à API
├── navigation/             # navegação
├── constants/ hooks/ utils/
├── __tests__/  .maestro/   # testes
└── backend/                # API FastAPI + Postgres (docker-compose)
```

## Como rodar

### 1. Backend (API + banco)

Requer Docker. Na raiz do projeto:

```bash
docker compose up -d
```

Isso sobe o Postgres e a API em `http://localhost:8000`. As migrações (Alembic) e o
seed inicial (restaurantes e cardápios) rodam automaticamente na inicialização.

Documentação interativa da API: `http://localhost:8000/docs`

### 2. App (Expo)

Requer Node.js 20+.

```bash
npm install
cp .env.example .env   # ajuste EXPO_PUBLIC_API_URL se necessário
npx expo start
```

Abra no **Expo Go** (escaneando o QR) ou em um emulador Android/iOS.

> Em dispositivo físico, troque `EXPO_PUBLIC_API_URL` no `.env` para o IP da sua
> máquina na rede (ex.: `http://192.168.0.10:8000`), pois `localhost` aponta para o
> próprio celular.

## Testes

```bash
npm test            # Jest
# Fluxos Maestro em .maestro/ (requer Maestro instalado)
```

## Principais funcionalidades

- Cadastro, login e sessão com JWT (refresh automático)
- Navegação por restaurantes, cardápio e busca
- Carrinho, cupons e finalização de pedido
- Acompanhamento de pedido e histórico
- Perfil: editar dados, trocar e-mail/senha, endereços, tema claro/escuro
- Login por biometria
