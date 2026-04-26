# Digital Stock Web

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-Propietaria-red.svg)](#-licencia)

> **Sistema web de gestión de inventario, ventas, compras y reportes** con autenticación JWT segura, generación de facturas en PDF, envío automático por correo electrónico y panel administrativo en tiempo real.

---

## Tabla de contenido

- [Descripción](#-descripción)
- [Características](#-características)
- [Stack tecnológico](#%EF%B8%8F-stack-tecnológico)
- [Arquitectura](#-arquitectura-del-proyecto)
- [Requisitos previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Configuración](#%EF%B8%8F-configuración)
- [Uso](#-uso)
- [Roles y permisos](#-roles-y-permisos)
- [Seguridad](#-seguridad)
- [Scripts disponibles](#-scripts-disponibles)
- [Licencia](#-licencia)
- [Contacto](#-contacto)

---

## Descripción

**Digital Stock Web** es una aplicación web full-stack diseñada para pequeñas y medianas empresas (PyMEs) que requieren un control preciso y centralizado de su inventario, operaciones comerciales y proveedores. La plataforma permite registrar productos, gestionar clientes y proveedores, procesar ventas y compras con facturación PDF automática, y visualizar la salud del negocio mediante un dashboard interactivo con gráficas y reportes mensuales/quincenales.

El sistema implementa un esquema de seguridad robusto basado en **JWT en cookies HttpOnly**, **CSRF double-submit**, **rate limiting** y **CSP estricto**, lo que lo hace apto para entornos de producción. Incluye además integración con la **tasa oficial del dólar (BCV)** para conversiones automáticas en operaciones financieras.

---

## Características

### Gestión operativa
- **Inventario**: gestión completa de productos con control de stock, precios en USD/Bs y alertas de stock bajo.
- **Ventas**: registro de operaciones con cálculo automático de totales, IVA y descuentos. Generación de factura en PDF.
- **Compras**: gestión de órdenes a proveedores con actualización automática del inventario.
- **Clientes y proveedores**: directorios independientes con búsqueda, paginación y validación de datos.
- **Envío automático de facturas por email** tras cada venta (Nodemailer + Gmail SMTP).

### Reportes y analítica
- **Dashboard ejecutivo** con KPIs en tiempo real (ingresos, egresos, ganancia, productos con stock bajo).
- **Gráficas interactivas** (Chart.js): ventas vs. compras, top productos, tendencias mensuales.
- **Reportes mensuales y quincenales** con desglose detallado.
- **Conversión automática Bs/USD** mediante consumo de la API oficial DolarAPI (BCV).

### Administración
- **Autenticación segura** con JWT en cookie HttpOnly + protección CSRF.
- **Sistema de roles** (`admin` / `user`) con permisos granulares.
- **Bitácora (audit log)** de todas las acciones críticas con filtros por usuario, fecha y acción.
- **Gestión de usuarios** desde el panel administrativo (creación, edición, deshabilitación).

### Calidad y rendimiento
- **Hardening completo**: helmet, CSP estricto, HSTS, rate limiting, validación de entradas.
- **Logging estructurado** con Pino (JSON en producción, formato legible en desarrollo).
- **Compresión gzip**, paginación nativa en todas las listas, cierre limpio del pool MySQL.

---

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| **Backend** | Node.js 18+, Express 4.21, MySQL 5.7+/MariaDB |
| **Frontend** | HTML5, CSS3, JavaScript Vanilla (ES6+), Chart.js |
| **Autenticación** | JWT (jsonwebtoken), bcrypt, CSRF double-submit |
| **PDF** | PDFKit |
| **Email** | Nodemailer (SMTP) |
| **Seguridad** | helmet, express-rate-limit, express-validator |
| **Logging** | Pino, pino-pretty |
| **Build / Tooling** | esbuild, ESLint, Prettier, nodemon |

---

## Arquitectura del proyecto

```
Sistema/
├── server/                          # Backend Express
│   ├── app.js                       # Punto de entrada del servidor
│   ├── config/                      # Configuración (BD, etc.)
│   ├── controllers/                 # Lógica de negocio
│   ├── routes/                      # Definición de rutas
│   ├── middleware/                  # Auth, CSRF, validación, rate limit
│   └── utils/                       # Email, PDF, paginación, logger
├── public/                          # Frontend estático
│   ├── index.html                   # Landing page
│   ├── pages/                       # Vistas internas (dashboard, ventas, etc.)
│   ├── css/                         # Estilos modulares
│   ├── js/                          # Lógica de cliente (API, layout, vistas)
│   └── src/                         # Recursos (favicon, imágenes)
├── migrations/                      # Migraciones SQL
├── scripts/                         # Scripts auxiliares (build, etc.)
├── digital-stock.sql                # Schema base de la BD
├── .env.example                     # Plantilla de configuración
└── package.json
```

---

## Requisitos previos

Antes de instalar, asegúrate de tener:

- **Node.js** ≥ 18.x ([descargar](https://nodejs.org/))
- **npm** ≥ 9.x (incluido con Node.js)
- **MySQL** ≥ 5.7 o **MariaDB** ≥ 10.3
- **Cuenta de Gmail** con [App Password](https://support.google.com/accounts/answer/185833) habilitada (para envío de facturas)
- **Git** (para clonar el repositorio)

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/<tu-usuario>/digital_stock_web.git
cd digital_stock_web
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Crear la base de datos

```bash
# Crear esquema base
mysql -u root -p < digital-stock.sql

# Aplicar migración de robustez (índices, DECIMAL, utf8mb4, FKs)
mysql -u root -p digital-stock < migrations/001_schema_hardening.sql
```

### 4. Configurar variables de entorno

```bash
cp .env.example .env
```

Edita `.env` con tus credenciales reales (ver [Configuración](#%EF%B8%8F-configuración)).

### 5. Generar un JWT_SECRET seguro

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Copia el resultado en la variable `JWT_SECRET` de tu `.env`.

---

## Configuración

Variables de entorno requeridas en `.env`:

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `PORT` | Puerto del servidor HTTP | `3000` |
| `NODE_ENV` | Entorno (`development` / `production`) | `development` |
| `DB_HOST` | Host de MySQL | `localhost` |
| `DB_PORT` | Puerto de MySQL | `3306` |
| `DB_USER` | Usuario de MySQL | `root` |
| `DB_PASSWORD` | Contraseña de MySQL | — |
| `DB_NAME` | Nombre de la BD | `digital-stock` |
| `JWT_SECRET` | **Clave de firma de tokens** (mín. 32 caracteres, recomendado 128 hex) | — |
| `JWT_EXPIRES_IN` | Duración del token | `24h` |
| `EMAIL_HOST` | Host SMTP | `smtp.gmail.com` |
| `EMAIL_PORT` | Puerto SMTP | `587` |
| `EMAIL_USER` | Cuenta de envío | — |
| `EMAIL_PASS` | App Password de Gmail | — |
| `DOLAR_API_URL` | API tasa BCV | `https://ve.dolarapi.com/v1/dolares/oficial` |
| `LOG_LEVEL` | Nivel de logs (`trace`/`debug`/`info`/`warn`/`error`) | `info` |

> **Importante**: nunca commitees tu archivo `.env` real. El sistema valida al arrancar que todas las variables críticas estén presentes.

---

## Uso

### Modo desarrollo

```bash
npm run dev
```

El servidor se reinicia automáticamente ante cambios (nodemon). Disponible en `http://localhost:3000`.

### Modo producción

```bash
npm start
```

### Acceder a la aplicación

1. Abre el navegador en `http://localhost:3000`.
2. Inicia sesión con las credenciales del administrador inicial.
3. Desde la sección **Usuarios** puedes crear nuevas cuentas con rol `admin` o `user`.

### Flujo típico de trabajo

1. **Configurar productos** → registra precio en USD, stock inicial y categoría.
2. **Registrar proveedores y clientes** desde sus respectivas secciones.
3. **Registrar una compra** → el stock se incrementa automáticamente.
4. **Registrar una venta** → el stock se descuenta y se envía la factura PDF al email del cliente.
5. **Consultar el dashboard** para ver KPIs en tiempo real.
6. **Generar reportes** mensuales o quincenales en formato visual.

---

## Roles y permisos

| Rol | Permisos |
|---|---|
| **`admin`** | Acceso total: gestión de productos, proveedores, clientes, usuarios, bitácora y reportes. |
| **`user`** | Operaciones de venta/compra/clientes; solo lectura en productos y proveedores. |

> El primer administrador se crea durante la inicialización del sistema. Los nuevos usuarios solo pueden ser creados por un administrador desde la sección **Usuarios**.

---

## Seguridad

El sistema implementa múltiples capas de defensa:

- **JWT en cookie HttpOnly** + `Secure` (en producción) + `SameSite=Strict`.
- **CSRF double-submit cookie pattern** para todas las mutaciones.
- **Rate limiting** en endpoints sensibles de autenticación y registro.
- **Bcrypt** con cost factor elevado para hash de contraseñas.
- **Helmet** con CSP estricto (sin `'unsafe-inline'` en `script-src`/`style-src`).
- **HSTS** + `upgrade-insecure-requests` activos en producción.
- **Validación de variables de entorno** al arrancar (fail-fast).
- **express-validator** en todos los puntos de entrada que aceptan input.
- **Cierre limpio (graceful shutdown)** ante `SIGTERM`/`SIGINT` que drena el pool MySQL.
- **Sanitización de logs** (no se registran tokens, contraseñas ni datos sensibles).

---

## Scripts disponibles

| Script | Descripción |
|---|---|
| `npm start` | Inicia el servidor en modo producción |
| `npm run dev` | Inicia con nodemon (autoreload) |
| `npm run lint` | Ejecuta ESLint |
| `npm run lint:fix` | ESLint con autocorrección |
| `npm run format` | Formatea el código con Prettier |
| `npm run format:check` | Verifica formato sin escribir |
| `npm run build` | Build de producción (esbuild) |

---

## Licencia

**Software propietario — Todos los derechos reservados.**

**Copyright © 2026.** Este software es propiedad exclusiva de su autor. Su código fuente, diseño, documentación y demás componentes están protegidos por las leyes de propiedad intelectual y derechos de autor aplicables.

Queda estrictamente prohibido, sin autorización previa, expresa y por escrito del propietario:

- Copiar, reproducir, distribuir o publicar total o parcialmente el código o sus componentes.
- Modificar, adaptar, traducir o crear obras derivadas a partir de este software.
- Realizar ingeniería inversa, descompilar o desensamblar el sistema.
- Sublicenciar, vender, alquilar, ceder o transferir el software o cualquier derecho sobre él.
- Utilizar el software con fines comerciales o no comerciales fuera del alcance autorizado por el propietario.

El acceso al código no implica la cesión de ningún derecho sobre el mismo. Cualquier uso no autorizado constituirá una violación de los derechos de propiedad intelectual y será perseguido conforme a la legislación vigente.

Para solicitar permisos, licencias de uso o consultas legales, contactar directamente con el propietario del proyecto.

---

## Contacto

Para consultas, soporte o solicitudes de licencia, contactar directamente con el propietario del proyecto.

---

<p align="center">
  martj2024@gmail.com
</p>
