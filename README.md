# 🎾 Revesshop – Backend API

Backend REST para la tienda de productos de pádel **Revesshop**.  
Construido con **Node.js + Express + Supabase (PostgreSQL)**.

---

## 📁 Estructura del proyecto

```
revesshop/
├── src/
│   ├── config/
│   │   └── supabase.js           # Cliente Supabase
│   ├── controllers/
│   │   ├── auth.controller.js    # Registro, login, perfil
│   │   ├── productos.controller.js # CRUD + paginación
│   │   └── divisas.controller.js  # API externa (tasas de cambio)
│   ├── middleware/
│   │   ├── auth.middleware.js    # verifyToken + soloAdmin
│   │   ├── error.middleware.js   # Manejador centralizado
│   │   └── validate.middleware.js # express-validator rules
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── productos.routes.js
│   │   └── divisas.routes.js
│   ├── tests/
│   │   └── app.test.js           # Tests Jest + Supertest
│   └── index.js                  # Entry point
├── supabase_schema.sql            # Schema de BD listo para pegar
├── revesshop.postman_collection.json
├── .env.example
└── package.json
```

---

## 📦 Instalación

```bash
npm install
```

### Librerías necesarias

| Librería | Propósito |
|---|---|
| `express` | Framework HTTP |
| `@supabase/supabase-js` | Cliente de base de datos |
| `jsonwebtoken` | Generar y validar JWT |
| `bcryptjs` | Hash de contraseñas |
| `express-validator` | Validación de datos de entrada |
| `axios` | Consumir API externa de divisas |
| `cors` | Habilitar CORS para el frontend |
| `dotenv` | Variables de entorno |
| `jest` + `supertest` | Tests unitarios y funcionales |
| `nodemon` | Reinicio automático en desarrollo |

---

## ⚙️ Variables de entorno

Copia `.env.example` a `.env` y completa:

```env
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJ...
JWT_SECRET=clave_muy_segura
JWT_EXPIRES_IN=24h
PORT=3000
EXCHANGE_API_URL=https://open.er-api.com/v6/latest
BASE_CURRENCY=USD
```

---

## 🗄️ Base de datos (Supabase)

1. Ve a tu proyecto en [supabase.com](https://supabase.com)
2. Abre **SQL Editor**
3. Pega el contenido de `supabase_schema.sql` y ejecútalo
4. Esto crea las tablas `usuarios` y `productos` con datos de ejemplo

### Para crear un admin:
```bash
# 1. Registra el usuario via POST /auth/registro
# 2. Luego en Supabase SQL Editor ejecuta:
UPDATE usuarios SET rol='admin' WHERE email='tu@email.com';
```

---

## 🚀 Comandos

```bash
npm run dev    # Desarrollo (nodemon)
npm start      # Producción
npm test       # Jest – pruebas unitarias
```

---

## 🛣️ Endpoints

### Auth  `/auth`
| Método | Ruta | Protegida | Descripción |
|---|---|---|---|
| POST | `/auth/registro` | ❌ | Crear cuenta |
| POST | `/auth/login` | ❌ | Login → JWT |
| GET | `/auth/perfil` | ✅ Usuario | Ver mi perfil |

### Productos  `/productos`
| Método | Ruta | Protegida | Descripción |
|---|---|---|---|
| GET | `/productos` | ❌ | Listar con paginación y filtros |
| GET | `/productos/:id` | ❌ | Detalle de producto |
| POST | `/productos` | ✅ Admin | Crear producto |
| PUT | `/productos/:id` | ✅ Admin | Actualizar producto |
| DELETE | `/productos/:id` | ✅ Admin | Eliminar producto |

#### Paginación y filtros GET /productos
```
GET /productos?page=1&limit=10&categoria=palas&marca=Head&search=carbon
```

### Divisas  `/divisas`  (API Externa)
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/divisas/tasas` | Tasas actuales desde USD |
| GET | `/divisas/convertir?monto=100&de=USD&a=MXN` | Convierte montos |

---

## 🧠 Cómo funciona JWT

1. El cliente hace `POST /auth/login` con email + password
2. El backend verifica con bcrypt y firma un token con `{ id, email, rol }`
3. El cliente envía el token en cada request protegido:
   ```
   Authorization: Bearer eyJhbGci...
   ```
4. El middleware `verifyToken` lo decodifica; `soloAdmin` filtra por rol

---

## 🌍 API Externa – Conversión de Divisas

Se usa **ExchangeRate Open API** (`open.er-api.com`), **100% gratuita sin key**.  
Permite mostrar precios de productos en la moneda del cliente (MXN, EUR, GBP, etc.).

```
GET /divisas/convertir?monto=249.99&de=USD&a=MXN
→ { resultado: 4499.82, tasa: 18.00, ... }
```

---

## 🧪 Tests

Los tests verifican la capa HTTP sin necesidad de conexión a Supabase:

- Validaciones de entrada (400)
- Rutas sin token (401)
- Tokens inválidos (401)
- Estructura de respuestas

```bash
npm test
```

---

## 🐛 Debugging

- Todos los errores pasan por `errorHandler` en `error.middleware.js`
- El logger imprime `[timestamp] MÉTODO /ruta` en cada request
- Los errores de Supabase se capturan con `try/catch` y se relanzan via `next(err)`
- Para debug local: `console.log` en controllers o usa `node --inspect src/index.js`
