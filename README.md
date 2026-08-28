# Plataforma de Gestión para Tienda / Minimercado

Sistema web (monorepo) para digitalizar ventas (POS), inventario, caja,
créditos, clientes, compras, proveedores, reportes, notificaciones y
auditoría de una tienda.

Ver la arquitectura completa en [ARCHITECTURE.md](./ARCHITECTURE.md).

## Stack

- **backend**: Node.js + TypeScript + Express + Prisma + PostgreSQL + Zod + Vitest
- **frontend**: React + TypeScript + Vite + Tailwind CSS (pendiente)

## Requisitos

- Node.js >= 20
- Docker + Docker Compose

## Puesta en marcha (backend)

```bash
# 1. Levantar PostgreSQL
docker compose up -d db

# 2. Entrar al backend
cd backend
npm install

# 3. Crear .env a partir del ejemplo
copy .env.example .env

# 4. Migrar la base de datos y sembrar datos iniciales
npm run prisma:migrate
npm run seed

# 5. Ejecutar en desarrollo
npm run dev
```

La API queda en `http://localhost:4000` y la documentación Swagger en
`http://localhost:4000/api-docs`.

## Usuarios iniciales (sembrados)

| Rol       | Email                | Contraseña  |
| --------- | -------------------- | ----------- |
| ADMIN     | admin@minimarket.local | admin1234 |
| VENDEDOR  | vendedor@minimarket.local | vendedor1234 |

> Cambiar estas contraseñas después del primer ingreso.
