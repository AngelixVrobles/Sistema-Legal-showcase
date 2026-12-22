<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="Sistema Legal. La biblioteca jurídica y los expedientes de un bufete en la misma herramienta, desde el préstamo de un libro hasta el pago de un caso. Hecho con Next.js, TypeScript, Prisma, PostgreSQL y Radix UI. En la imagen, se elige el módulo Biblioteca Jurídica y se abre su panel, con los libros, los préstamos y los estantes."></picture>

En producción. El código es privado: ver [Sobre el código fuente](#sobre-el-código-fuente).

## Qué es

Sistema de gestión para bufetes de abogados que combina dos módulos en una sola plataforma: una **biblioteca jurídica** y la **gestión de expedientes legales**. Es el producto base del que derivan despliegues más acotados por cliente.

## Funcionalidades

- **Biblioteca jurídica**: organización y consulta de recursos legales.
- **Expedientes legales**: clientes, juzgados, documentos, pagos y seguimiento de casos.
- **Selección de módulo** y navegación según el contexto del usuario.
- **Autenticación** y gestión de perfiles.
- **Tablas avanzadas** (filtros, orden, paginación) con TanStack Table.
- **Generación de documentos / PDFs** y vista previa de Word.

## Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| Frontend | Next.js, React, TypeScript, Tailwind, Radix UI (shadcn) |
| Backend | Next.js (API routes), Prisma ORM |
| Base de datos | PostgreSQL |
| Documentos | jsPDF, jspdf-autotable, docx-preview |
| Datos / tablas | TanStack Table |
| Seguridad | NextAuth (sesiones), bcrypt |
| Infraestructura | Docker + docker-compose (app + PostgreSQL + nginx) |

## Mi rol

Diseño y desarrollo **full-stack** de la plataforma completa: arquitectura modular, modelo de datos con Prisma, backend, interfaz con sistema de componentes (Radix/shadcn) y generación de documentos.

## Retos y aprendizajes

- **Arquitectura modular** que permite activar/derivar módulos (biblioteca, expedientes) según el cliente.
- **Sistema de componentes reutilizable** con Radix UI para una UI consistente y accesible.
- **Generación de documentos legales** en PDF a partir de los datos del expediente.

## Capturas

> _Capturas reales de la aplicación, con marca de ejemplo y datos de demostración (sin datos reales de clientes)._

| Inicio de sesión | Selección de módulo |
|:---:|:---:|
| ![Login](screenshots/login.png) | ![Selección de módulo](screenshots/seleccion-modulo.png) |

| Biblioteca jurídica | Listado de libros |
|:---:|:---:|
| ![Biblioteca](screenshots/biblioteca.png) | ![Libros](screenshots/libros.png) |

---

### Sobre el código fuente

El código fuente es **privado** por tratarse de software propietario / de cliente con datos sensibles (información legal). Disponible para revisión en entrevista o con acceso de solo lectura bajo solicitud.

### Contacto

**Angelix Vásquez R.** · [GitHub](https://github.com/AngelixVrobles)
