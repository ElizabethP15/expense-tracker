# 💰 Dashboard de Gastos Personales

Dashboard fullstack para registrar y visualizar ingresos y gastos.

**Demo:** [https://expense-tracker-eli.vercel.app](https://expense-tracker-eli.vercel.app)  
**API:** [https://expense-tracker-production.up.railway.app](https://expense-tracker-production.up.railway.app)

## Stack

- **Frontend:** React + TypeScript + Recharts + Tailwind CSS
- **Backend:** Node.js + Express + TypeScript + Prisma ORM
- **Base de datos:** PostgreSQL (Supabase)
- **Auth:** JWT con bcrypt
- **Deploy:** Vercel + Railway

## Funcionalidades

- Registro e inicio de sesión con JWT
- Agregar transacciones (ingresos/gastos) con categoría y fecha
- Resumen financiero: total ingresos, gastos y balance
- Gráfica de barras: ingresos vs gastos por mes (últimos 6 meses)
- Gráfica de torta: distribución por categoría
- Eliminar transacciones

## Correr localmente

### Requisitos

- Node.js 18+
- Cuenta en Supabase (gratis)

### Backend

```bash
cd backend
npm install
cp .env.example .env   # completar con tus credenciales
npx prisma generate
npm run db:push
npm run dev
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env   # agregar VITE_API_URL=http://localhost:3001/api
npm run dev
```

## Usuario de prueba

Si corrés el seed (`npm run db:seed` en el backend):

- Email: `test@test.com`
- Contraseña: `password123`
