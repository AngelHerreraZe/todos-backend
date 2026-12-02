# ✅ Todos API

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?logo=sequelize&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

API REST sencilla para administrar **tareas pendientes** (CRUD completo). Proyecto del bootcamp de Academlo.

## 📡 Endpoints

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| GET | `/api/v1/todos` | Listar tareas |
| POST | `/api/v1/todos` | Crear tarea |
| PUT | `/api/v1/todos/:id` | Actualizar tarea |
| DELETE | `/api/v1/todos/:id` | Eliminar tarea |

## 🚀 Cómo ejecutarlo

Requisitos: **Node 18+** y **PostgreSQL**.

1. Crea la base de datos y ajusta la conexión en `src/utils/database.js`.
2. Ejecuta:

```bash
npm install
npm run dev      # http://localhost:8000
```

## 🔗 Relacionado

[todov2](https://github.com/AngelHerreraZe/todov2) — versión con usuarios y categorías.

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
