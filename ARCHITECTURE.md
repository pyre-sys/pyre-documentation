# Arquitectura - Pyre

Documento que describe la arquitectura técnica, patrones de diseño y decisiones clave de la aplicación.

## 📐 Arquitectura General

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENTE WEB (Angular)                     │
│              (pyre-front - http://localhost:4200)            │
└────────────────────────┬────────────────────────────────────┘
                         │
                    HTTP/REST
                    (JWT Auth)
                         │
┌────────────────────────▼────────────────────────────────────┐
│               API REST (.NET Core 8.0)                       │
│         (pyreApi - http://localhost:8080)                    │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Controllers Layer                         │  │
│  │  (AuthController, HerramientaController, etc.)        │  │
│  └───────────────────────┬────────────────────────────┘  │
│                          │                                 │
│  ┌───────────────────────▼────────────────────────────┐  │
│  │              Services Layer                         │  │
│  │  (UsuarioService, HerramientaService, etc.)        │  │
│  │  - Lógica de negocio                               │  │
│  │  - Validaciones                                     │  │
│  │  - Orquestación                                     │  │
│  └───────────────────────┬────────────────────────────┘  │
│                          │                                 │
│  ┌───────────────────────▼────────────────────────────┐  │
│  │             Repositories Layer                      │  │
│  │  (GenericRepository, HerramientaRepository, etc.)  │  │
│  │  - Acceso a datos                                  │  │
│  │  - Queries                                          │  │
│  └───────────────────────┬────────────────────────────┘  │
│                          │                                 │
│  ┌───────────────────────▼────────────────────────────┐  │
│  │         Entity Framework Core                       │  │
│  │         (ORM + DbContext)                           │  │
│  └───────────────────────┬────────────────────────────┘  │
│                          │                                 │
└──────────────────────────┼─────────────────────────────────┘
                           │
                      Database
                    (PostgreSQL /
                     SQL Server)
```

## 🏗️ Patrones de Diseño

### 1. **Repository Pattern**
Abstracción de acceso a datos. Cada entidad tiene su repositorio específico.

```
GenericRepository<T>          UsuarioRepository
      ▲                               ▲
      │                               │
      └───────────┬────────┬──────────┘
                  │        │
        HerramientaRepository
        MovimientoHerramientaRepository
        AlertaRepository
```

**Ubicación:** `pyreApi/Repositories/`

### 2. **Service Pattern**
Encapsula lógica de negocio. Los Controllers no acceden directamente a Repositories.

```
Controller ──> Service ──> Repository ──> Database
```

**Ubicación:** `pyreApi/Services/`

### 3. **Dependency Injection (DI)**
Configurado en `Program.cs`. Inyección de servicios y repositorios en Controllers.

```csharp
builder.Services.AddScoped<UsuarioService>();
builder.Services.AddScoped<HerramientaService>();
```

## 🔐 Flujo de Autenticación

```
1. Usuario envía credentials (legajo + password)
       ▼
2. AuthController.Login() valida contra base de datos
       ▼
3. Si válido: genera JWT Token (HS256)
       ▼
4. Token retornado al cliente
       ▼
5. Cliente almacena token (localStorage)
       ▼
6. Cada request: Authorization: Bearer {token}
       ▼
7. Middleware JwtBearer valida token
       ▼
8. Si válido: procesa request; si no: retorna 401
```

**Configuración:** `Program.cs` (líneas 110-150)
**Validación:** Middleware de autenticación automático en todos los endpoints excepto `/api/auth/login`

## 📊 Capas de la Aplicación

### **1. Controllers** (`pyreApi/Controllers/`)
Exponen endpoints REST. Responsabilidades:
- Recibir requests HTTP
- Validar datos de entrada
- Llamar al Service correspondiente
- Retornar respuestas formateadas

**Ejemplos:**
- `AuthController` → Login, cambio de contraseña
- `HerramientaController` → CRUD de herramientas
- `MovimientoHerramientaController` → Registrar préstamos/devoluciones
- `AlertaController` → Consultar alertas automáticas

### **2. Services** (`pyreApi/Services/`)
Contienen la lógica de negocio. Responsabilidades:
- Aplicar reglas de negocio
- Validaciones complejas
- Orquestación de múltiples repositorios
- Cálculos y transformaciones

**Ejemplos:**
```csharp
// HerramientaService
- DisponibilidadDisponible()
- AplicarMantenimiento()
- VerificarAlertasVencidas()
```

### **3. Repositories** (`pyreApi/Repositories/`)
Acceso a datos. Responsabilidades:
- Queries a base de datos
- Métodos de búsqueda y filtrado
- Operaciones CRUD

**Patrón GenericRepository:**
```csharp
public class GenericRepository<T> where T : class
{
    public IQueryable<T> GetAll();
    public T? GetById(int id);
    public Task AddAsync(T entity);
    public Task UpdateAsync(T entity);
    public Task DeleteAsync(T entity);
}
```

### **4. Models** (`pyreApi/Models/`)
Entidades de base de datos. Representa tablas SQL.

**Relaciones principales:**
```
Usuario (1) ──────► (M) MovimientoHerramienta
                        │
                        └──► Herramienta (1)
                        └──► EstadoDisponibilidadHerramienta

Herramienta (1) ──────► (M) Alerta
Herramienta (1) ──────► (1) EstadoFisicoHerramienta
Herramienta (1) ──────► (1) FamiliaHerramientas
```

### **5. DTOs** (`pyreApi/Dtos/`)
Data Transfer Objects. Modelos para requests/responses.

**Propósito:**
- Separar modelo interno de API externa
- Controlar qué datos se exponen
- Validación de entrada

## 🗄️ Data Access

**ORM:** Entity Framework Core
**DbContext:** `pyreApi/Data/PyreDbContext.cs`

**Características:**
- Migrations versionadas en `Migrations/`
- Lazy loading deshabilitado (Explicit loading)
- Change tracking automático
- Queries con LINQ

## 🔄 Flujo de un Request Típico

```
Ejemplo: GET /api/herramientas/{id}

1. HTTP Request llega a HerramientaController
   └─ OnGet(int id)
   
2. Validación automática del token JWT
   └─ Si token inválido → 401 Unauthorized
   
3. Llamada a HerramientaService.GetByIdAsync(id)
   └─ Service valida lógica de negocio
   
4. Service llama a HerramientaRepository.GetByIdAsync(id)
   └─ Repository ejecuta query en BD
   
5. Resultado vuelve a Service (aplica transformaciones)
   
6. Service retorna a Controller (DTO mapeado)
   
7. Controller retorna HTTP 200 + JSON
   
8. Cliente recibe respuesta formateada
```

## 🔌 Configuración CORS

Permite que el frontend (http://localhost:5173 o dominio de producción) acceda a la API.

```csharp
// Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});
```

**⚠️ Nota:** En producción, cambiar `AllowAnyOrigin()` por dominio específico.

## 📱 Frontend Architecture (Angular)

```
src/
├── app/
│   ├── components/        # Componentes reutilizables
│   ├── pages/            # Páginas principales
│   ├── services/         # Servicios HTTP
│   ├── models/           # Interfaces TypeScript
│   └── app-routing.module.ts
├── assets/               # Imágenes, estilos
└── environment/          # Configuración por ambiente
```

**Comunicación Frontend-Backend:**
- HTTP Client (Angular)
- Servicios encapsulan llamadas a API
- Interceptores para agregar JWT automáticamente
- RxJS para streams reactivos

## 🚀 Estrategia de Deployment

**Backend:**
- Dockerizado (`Dockerfile`)
- Desplegado en Render.com
- Variables de entorno: `PORT`, `DATABASE_URL`, etc.

**Frontend:**
- Build optimizado (`ng build --prod`)
- Servido desde CDN o servidor estático
- Configuración de URLs por ambiente

## 🔒 Seguridad

| Aspecto | Implementación |
|---------|----------------|
| **Autenticación** | JWT Token (HS256) |
| **Autorización** | Roles (Admin, Supervisor, Usuario) |
| **CORS** | Configurado para frontends autorizados |
| **HTTPS** | Obligatorio en producción |
| **SQL Injection** | Prevenido por EF Core + parametrizadas |
| **XSS** | Angular sanitiza por defecto |

## 📝 Logging

**Niveles configurados en `Program.cs`:**
- **Information:** Logs de aplicación
- **Warning:** EF Core commands y queries
- **Error:** Excepciones

```
Console Logger → Salida estándar (visible en logs de Render)
```

---

**Última actualización:** 29 de abril, 2026
