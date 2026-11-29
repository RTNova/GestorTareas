# GestorTareas

Aplicación web de gestión de tareas con recordatorios. Cada usuario se registra, crea sus listas y organiza sus tareas por prioridad. Es un proyecto de práctica fullstack con React, Express y MongoDB.

## Qué puede hacer

- Registro e inicio de sesión con correo y contraseña (contraseñas cifradas con bcrypt y sesión con JWT).
- Crear, ver, editar y borrar listas de tareas.
- Crear, editar, completar y borrar tareas dentro de cada lista.
- Prioridad baja, media o alta, que se puede cambiar y sirve para ordenar.
- Fecha y hora de recordatorio opcional en cada tarea.
- Filtro de búsqueda en el panel principal.

## Tecnologías

| Parte | Stack |
| --- | --- |
| Frontend | React 18, Vite, React Router, Axios |
| Backend | Node.js, Express 4, Mongoose |
| Base de datos | MongoDB |
| Autenticación | JWT + bcrypt |

## Estructura

```
GestorTareas/
├── backend/
│   ├── index.js          # servidor Express y conexión a MongoDB
│   ├── middleware/auth.js
│   ├── models/           # User, List, Task
│   └── routes/           # auth, lists, tasks, reminders
└── frontend/
    └── src/
        ├── pages/        # Login, Register, Panel
        └── api.js        # cliente Axios con el token
```

## Cómo ejecutarlo

Necesitas Node.js y MongoDB funcionando en local (`mongodb://127.0.0.1:27017`).

**Backend** (puerto 3000):

```bash
cd backend
npm install
npm run dev     # o npm start
```

**Frontend** (Vite):

```bash
cd frontend
npm install
npm run dev
```

Abre la URL que te indique Vite (normalmente `http://localhost:5173`). El frontend llama al backend en `http://localhost:3000`.

## API

| Método | Ruta | Descripción |
| --- | --- | --- |
| POST | `/auth/register` | Crear usuario |
| POST | `/auth/login` | Iniciar sesión |
| GET | `/auth/me` | Datos del usuario actual |
| GET / POST | `/lists` | Listar y crear listas |
| PATCH / DELETE | `/lists/:id` | Editar y borrar una lista |
| GET / POST | `/tasks` | Listar y crear tareas |
| PATCH / DELETE | `/tasks/:id` | Editar y borrar una tarea |
| GET | `/reminders/pending` | Recordatorios pendientes |
| POST | `/reminders/:taskId/mark-sent` | Marcar un recordatorio como avisado |

## Estado

Es un simulacro para aprender, no está pensado para producción: la URL de la base de datos y el puerto están fijos en el código y el CORS está abierto.
