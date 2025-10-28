# ☕ CoffeeByte — Full Stack App (C# + React + TypeScript)

<p align="center">
  <img src="https://img.shields.io/badge/.NET-7.0-6b4f4b?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/React-18.2.0-b87b59?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-5.1-6b4f4b?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-bc9a78?style=for-the-badge" />
</p>

---

<p align="center">
  <img src="https://cdn-icons-png.flaticon.com/512/924/924514.png" width="90" alt="coffee logo" />
</p>

<p align="center"><em>“Combina o sabor do café com o código que desperta ideias.”</em></p>

---

## 💡 Visão Geral

**CoffeeByte** é um projeto full stack que une o poder do **C# (ASP.NET Core + SQLite)** com a leveza do **React + TypeScript (Vite)**. Ele simula um catálogo de cafés e serve como base de estudo para integração entre backend e frontend modernos.

---

## 🧱 Estrutura do Projeto

```
coffeebyte/
├── backend/           # API ASP.NET Core + EF Core
│   ├── Models/        # Entidades (Coffee)
│   ├── Data/          # DbContext e SQLite
│   └── Program.cs     # Endpoints Minimal API
└── frontend/          # Interface React + TypeScript (Vite)
    ├── src/components # Componentes React
    ├── src/api.ts     # Axios com baseURL configurável
    └── src/App.tsx    # Lógica principal
```

---

## 🚀 Como Rodar Localmente

### 🖥️ 1. Clonar o repositório

```bash
git clone https://github.com/seu-usuario/coffeebyte.git
cd coffeebyte
```

### ⚙️ 2. Configurar o Backend (C#)

```bash
cd backend
dotnet restore
dotnet run
```

> A API rodará em `https://localhost:5001` (ou `http://localhost:5000`)

Endpoints disponíveis:

```
GET    /api/coffees
GET    /api/coffees/{id}
POST   /api/coffees
PUT    /api/coffees/{id}
DELETE /api/coffees/{id}
```

### 🌐 3. Configurar o Frontend (React + TS)

```bash
cd ../frontend
npm install
npm run dev
```

> O app abrirá em `http://localhost:5173`

Crie um arquivo `.env` se necessário:

```
VITE_API_BASE=http://localhost:5000/api
```

---

## 🧩 Principais Funcionalidades

✅ Listagem de cafés existentes.
✅ Cadastro de novos cafés com nome, descrição e preço.
✅ Exclusão de cafés.
✅ Integração total via API REST.
✅ Design leve, responsivo e temático.

---
<!--
## 📸 Capturas (estilo Coffee)

<p align="center">
  <img src="https://i.imgur.com/7g0v1YJ.png" width="600" style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.15)" alt="preview 1" />
</p>
<p align="center">
  <img src="https://i.imgur.com/y0n3uJ1.png" width="600" style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.15)" alt="preview 2" />
</p>

> *Imagens ilustrativas — substitua pelas capturas reais do seu projeto.*
---
!-->

## 🔧 Melhorias Futuras

* 🔐 Autenticação com JWT
* 🖼️ Upload de imagens por café
* ⭐ Sistema de avaliações e favoritos
* 🐳 Deploy Docker + CI/CD (GitHub Actions)

---

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b minha-feature`
3. Commit: `git commit -m 'Adiciona nova feature'`
4. Push: `git push origin minha-feature`
5. Abra um Pull Request ☕

---

## 📄 Licença

Este projeto está sob a licença **MIT** — sinta-se à vontade para usar e adaptar.

---

<p align="center">
  <img src="https://img.shields.io/badge/made_with-love-bc9a78?style=for-the-badge&logo=heart" />
</p>

<p align="center">
  <strong>Desenvolvido com carinho por Ceci</strong><br/>
  <em>Feito para quem acredita que o melhor código vem com um bom café ☕</em>
</p>
