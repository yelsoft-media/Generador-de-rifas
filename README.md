# InterRifas

Plataforma web para publicar rifas y administrar boletos, clientes y órdenes. Incluye una experiencia pública de consulta y un panel administrativo.

## Funcionalidades

- Catálogo y páginas de detalle de rifas.
- Consulta de boletos y seguimiento de órdenes.
- Administración de rifas, clientes, usuarios y métodos de pago.
- Gestión de comprobantes y estados de las órdenes.
- Registro de actividad administrativa.

## Tecnologías

| Área | Tecnología |
|---|---|
| Aplicación | Next.js 16.2, React 19 y TypeScript |
| Estilos | Tailwind CSS 4 |
| Base de datos | PostgreSQL con Prisma 6 |
| Sesiones y contraseñas | jose y bcryptjs |
| Documentos | jsPDF |

## Desarrollo local

Requiere Node.js compatible con la versión de Next.js incluida, npm y PostgreSQL.

```bash
git clone https://github.com/yelsoft-media/Generador-de-rifas.git
cd Generador-de-rifas
npm ci
```

Crea un archivo `.env` en la raíz y configura estas variables con valores propios:

| Variable | Uso |
|---|---|
| `DATABASE_URL` | Conexión a PostgreSQL |
| `NEXTAUTH_SECRET` | Firma de las sesiones JWT |
| `ADMIN_EMAIL` | Correo de acceso administrativo por entorno |
| `ADMIN_PASSWORD` | Contraseña de ese acceso |

Configura explícitamente las credenciales y el secreto: el código incluye valores de respaldo para estas variables que no deben utilizarse en una instalación real.

Genera el cliente de Prisma y prepara una base exclusiva de desarrollo:

```bash
npx prisma generate
npx prisma migrate dev
npm run dev
```

Abre la URL indicada en la terminal. El acceso al panel está en `/admin/login`.

## Comandos

| Comando | Función |
|---|---|
| `npm run dev` | Iniciar desarrollo con Webpack |
| `npm run build` | Compilar la aplicación |
| `npm start` | Servir la compilación de producción |
| `npm run lint` | Revisar el código con ESLint |

## Organización

| Ruta | Contenido |
|---|---|
| `src/app/(public)/` | Catálogo, detalle y consulta de boletos |
| `src/app/admin/` | Panel de administración |
| `src/app/api/` | Rutas de servidor |
| `src/lib/` | Sesiones, permisos, órdenes y utilidades |
| `prisma/schema.prisma` | Modelo de datos |

## Preparación para publicación

Configura el entorno del servidor, genera el cliente Prisma y revisa las migraciones antes de compilar. El script `build` no inicializa la base de datos. Mantén las credenciales fuera del repositorio y respalda los datos antes de aplicar cambios de estructura.

## Mantenimiento

Proyecto mantenido por [Yelsoft Media](https://github.com/yelsoft-media).
