## 🔥 Live Demo
👉 https://seu-app.vercel.app  (em breve)


# 🚀 Task Manager SaaS

Sistema fullstack de gerenciamento de tarefas estilo Kanban, com autenticação, API REST e arquitetura escalável.

---

## 🌐 Demo

> 🔗 Em breve (adicione aqui após deploy)

* Frontend: https://seu-app.vercel.app
* Backend API: https://seu-backend.railway.app

---

## 📸 Preview

> (adicione prints aqui depois)

* Login Page
* Dashboard Kanban
* Tasks CRUD

---

## 🧠 Arquitetura

Projeto desenvolvido seguindo princípios de engenharia de software modernos:

* Clean Architecture
* Separation of Concerns
* Modular structure
* API RESTful

---

## ⚙️ Tech Stack

### 🔙 Backend

* Node.js
* Express
* Prisma ORM
* PostgreSQL
* JWT (Auth)
* Zod (validação)
* Winston (logs)

### 🎨 Frontend

* React
* Vite
* Tailwind CSS
* Zustand (state management)
* React Query (server state)

### 🐳 DevOps

* Docker
* Docker Compose
* GitHub Actions (CI/CD)

---

## 📦 Funcionalidades

* 🔐 Autenticação (Login / Registro)
* 🔑 JWT (Access + Refresh Token)
* ✅ CRUD de tarefas
* 📊 Organização estilo Kanban
* 🔒 Rotas protegidas
* ⚡ API performática

---

## 📁 Estrutura do Projeto

```
task-manager/
├── backend/
├── frontend/
├── docker-compose.yml
```

---

## 🚀 Como rodar o projeto

### 🐳 Usando Docker (RECOMENDADO)

```bash
docker-compose up --build
```

---

### 🔧 Rodando manualmente

#### Backend

```bash
cd backend
npm install
npx prisma migrate dev
npm run dev
```

#### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## 🔐 Variáveis de Ambiente

### Backend (.env)

```
DATABASE_URL=postgresql://user:password@localhost:5432/tasks
JWT_SECRET=supersecret
PORT=3000
```

---

## 🧪 Testes

```bash
cd backend
npm test
```

---

## ☁️ Deploy

### Backend

Deploy recomendado:

* Railway
* Render

---

### Frontend

* Vercel

---

## 🌍 Domínio

Você pode usar:

* domínio gratuito da Vercel
* ou domínio próprio (Namecheap, Hostinger)

---

## 🐳 Docker

### Subir tudo:

```bash
docker-compose up --build
```

### Derrubar:

```bash
docker-compose down
```

---

## 📊 Diferenciais Técnicos

* Arquitetura escalável
* Separação em camadas
* Código limpo (clean code)
* Pronto para produção
* Fácil deploy

---

## 🔮 Próximas melhorias

* Drag & Drop (Kanban)
* Dark Mode
* WebSockets (tempo real)
* Microserviços
* Monitoramento

---

## 👨‍💻 Autor

Desenvolvido por **[afonso alves]**

---

## 💼 Objetivo

Projeto desenvolvido com foco em:

* Portfólio profissional
* Demonstração de habilidades fullstack
* Preparação para vagas internacionais

---

## ⭐ Contribuição

Sinta-se livre para abrir PRs ou issues!

---

## 📄 Licença

MIT
