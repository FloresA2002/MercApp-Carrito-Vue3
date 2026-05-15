# MercApp

MercApp es una aplicación web SPA (Single Page Application) desarrollada con Vue 3 + Vite y un API REST propio construido con Node.js y Express.  
La aplicación permite visualizar productos, filtrarlos, buscarlos, administrar un carrito de compras y realizar operaciones CRUD completas sobre productos.

---

# Características Principales

## Frontend (Vue 3)

- SPA con Vue Router
- Composition API
- Componentes reutilizables
- Comunicación mediante Props y Eventos
- Lazy Loading de vistas
- Suspense y fallback de carga
- Búsqueda reactiva
- Filtro por categorías
- Carrito persistente con localStorage
- Diseño responsive moderno
- Manejo de estados y composables personalizados

---

## Backend (Node.js + Express)

- API REST completa
- CRUD de productos
- Endpoint de categorías
- Validación básica
- Manejo de errores HTTP
- Persistencia con archivo JSON
- Seed automático de datos

---

# Tecnologías Utilizadas

## Frontend

- Vue 3
- Vue Router
- Vite
- Composition API

## Backend

- Node.js
- Express
- Nodemon

---

# Estructura del Proyecto


mercapp/
│
├── backend/
│   ├── data/
│   ├── routes/
│   ├── controllers/
│   ├── utils/
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── router/
│   │   ├── views/
│   │   └── App.vue
│   │
│   └── vite.config.js
│
└── README.md

# Instalación y Ejecución
1. Clonar repositorio
git clone URL_DEL_REPOSITORIO
Backend
Entrar al backend
cd backend
Instalar dependencias
npm install
Ejecutar seed de datos
npm run seed
Iniciar servidor
npm run dev

# Servidor disponible en:

http://localhost:3000
Frontend
Entrar al frontend
cd frontend
Instalar dependencias
npm install
Iniciar aplicación
npm run dev

# Aplicación disponible en:

http://localhost:5173
# Funcionalidades Implementadas
Productos
Listado de productos
Detalle de producto
Crear producto
Editar producto
Eliminar producto
Búsqueda por nombre/descripción
Filtro por categoría
# Carrito
Añadir productos
Aumentar/disminuir cantidad
Eliminar productos
Total calculado automáticamente
Persistencia con localStorage
Simulación de compra exitosa
# UX/UI
Diseño minimalista moderno
Paleta negro + verde
Hover animations
Responsive design
Transiciones suaves
Loading spinner
Suspense fallback
# API REST
# Endpoints
Productos
GET /api/products
GET /api/products/:id
POST /api/products
PUT /api/products/:id
DELETE /api/products/:id
# Categorías
GET /api/categories
# Validaciones
Nombre obligatorio
Precio > 0
Stock >= 0
Categoría requerida
URL de imagen válida
# Requisitos Cubiertos
Vue 3 Composition API
SFC (Single File Components)
Vue Router
Props y Emits
Composables
Computed Properties
Reactividad
CRUD REST
Lazy Loading
Suspense
Persistencia
Manejo de errores
Responsive UI
