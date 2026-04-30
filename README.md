# Pyre - Sistema de Gestión de Herramientas

Plataforma integral para administrar herramientas, préstamos, mantenimiento y auditoría en ambientes industriales.

## 📋 Documentación

| Documento | Descripción |
|-----------|-------------|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Diseño técnico, decisiones y flujos de la aplicación |
| [API.md](./API.md) | Referencia completa de endpoints REST |
| [DEVELOPMENT.md](./DEVELOPMENT.md) | Guía de desarrollo local, testing y deploy |
| [DATABASE.md](./DATABASE.md) | Esquema de datos, modelos y relaciones |

## 🚀 Quick Start

### Backend
```bash
cd pyreApi
dotnet restore
dotnet run
# API disponible en http://localhost:8080
```

### Frontend
```bash
cd pyre-front
npm install
npm start
# Disponible en http://localhost:4200
```

## 📦 Stack Tecnológico

**Backend:**
- .NET 8 / ASP.NET Core
- Entity Framework Core (ORM)
- JWT Authentication
- SQL Server / PostgreSQL

**Frontend:**
- Angular 19
- Bootstrap 5 + PrimeNG
- RxJS (reactive programming)
- TypeScript 5.7

## 🔗 Enlaces Útiles

- **API en Producción:** https://pyre-backend.onrender.com
- **Repositorio Backend:** `./pyreApi`
- **Repositorio Frontend:** `./pyre-front`

## 📞 Contacto

Para preguntas técnicas o problemas, consulta la sección de Troubleshooting en [DEVELOPMENT.md](./DEVELOPMENT.md)

---

**Última actualización:** 29 de abril, 2026 | **Versión:** 1.0
