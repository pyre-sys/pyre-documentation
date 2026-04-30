# Guía de Desarrollo - Pyre

Instrucciones para configurar el entorno local, desarrollar features, testear y hacer deploy.

---

## 🛠️ Requisitos Previos

### Sistema
- **Windows 10+**, **macOS 10.14+** o **Linux (Ubuntu 18.04+)**
- **Git** 2.30+
- **Visual Studio Code** o **Visual Studio Community** (recomendado)

### Backend (.NET)
- **.NET 8 SDK** → [Descargar](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- **SQL Server Express** o **PostgreSQL 14+**
  - *Windows:* SQL Server Express [aquí](https://www.microsoft.com/en-us/sql-server/sql-server-express)
  - *macOS/Linux:* PostgreSQL [aquí](https://www.postgresql.org/download/)

### Frontend (Angular)
- **Node.js 20+ LTS** → [Descargar](https://nodejs.org/)
- **npm 10+** (incluido con Node.js)

Verificar instalación:
```bash
dotnet --version
node --version
npm --version
git --version
```

---

## 📂 Estructura del Proyecto

```
Pyre/
├── README.md                      # Entry point
├── ARCHITECTURE.md                # Diseño técnico
├── API.md                         # Referencia de endpoints
├── DATABASE.md                    # Esquema de datos
├── DEVELOPMENT.md                 # Este archivo
│
├── pyreApi/                       # Backend (.NET Core)
│   ├── Controllers/              # API endpoints
│   ├── Services/                 # Lógica de negocio
│   ├── Repositories/             # Acceso a datos
│   ├── Models/                   # Entidades BD
│   ├── Dtos/                     # Data Transfer Objects
│   ├── Data/                     # DbContext
│   ├── Migrations/               # Migraciones EF Core
│   ├── Program.cs                # Configuración principal
│   ├── appsettings.json          # Settings (datos sensibles)
│   ├── appsettings.Development.json
│   ├── pyreApi.csproj            # Dependencias .NET
│   └── Dockerfile
│
└── pyre-front/                    # Frontend (Angular 19)
    ├── src/
    │   ├── app/
    │   │   ├── components/       # Componentes reutilizables
    │   │   ├── pages/            # Páginas principales
    │   │   ├── services/         # Servicios HTTP
    │   │   ├── models/           # Interfaces TypeScript
    │   │   └── app-routing.module.ts
    │   ├── assets/               # Imágenes y estilos globales
    │   └── environments/         # Config por ambiente
    ├── package.json              # Dependencias Node
    ├── angular.json              # Configuración Angular
    └── tsconfig.json             # Configuración TypeScript
```

---

## 🚀 Instalación Local

### 1. Clonar repositorio
```bash
git clone <URL_DEL_REPOSITORIO> Pyre
cd Pyre
```

### 2. Configurar Backend

#### 2.1 Base de datos
**Con SQL Server:**
```bash
# Crear BD (en SQL Server Management Studio o línea de comandos)
CREATE DATABASE PyreDb;
```

**Con PostgreSQL:**
```bash
createdb pyredb
```

#### 2.2 Restaurar conexión en `appsettings.Development.json`
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=PyreDb;User Id=sa;Password=YourPassword;"
  }
}
```

#### 2.3 Instalar dependencias y ejecutar migraciones
```bash
cd pyreApi

# Restaurar paquetes NuGet
dotnet restore

# Aplicar migraciones (crear tablas)
dotnet ef database update

# Verificar que todo funcione
dotnet build
```

#### 2.4 Ejecutar API en desarrollo
```bash
dotnet run

# La API estará disponible en: http://localhost:8080
# Swagger UI (si está habilitado): http://localhost:8080/swagger
```

### 3. Configurar Frontend

```bash
cd ../pyre-front

# Instalar dependencias
npm install

# Ejecutar servidor de desarrollo
npm start

# La app estará disponible en: http://localhost:4200
```

**En otro terminal, si necesitas ver logs de Node:**
```bash
npm start -- --poll=2000  # En Windows con WSL
```

---

## 🔄 Flujo de Desarrollo

### Crear una nueva feature

#### Paso 1: Crear rama
```bash
# Desde la rama main
git checkout main
git pull

# Crear rama feature
git checkout -b feature/nombre-descriptivo
# Ejemplo: feature/agregar-reporte-herramientas
```

#### Paso 2: Desarrollar

**Backend:**
1. Crear Model en `Models/` si es entidad nueva
2. Crear Migration: `dotnet ef migrations add NombreMigracion`
3. Crear DTO en `Dtos/`
4. Crear/actualizar Repository
5. Crear/actualizar Service
6. Crear/actualizar Controller
7. Testing: `dotnet test`

**Frontend:**
1. Generar componente: `ng generate component pages/nombre`
2. Crear service: `ng generate service services/nombre`
3. Crear modelo en `models/`
4. Implementar lógica
5. Testing: `npm test`

#### Paso 3: Testing local

**Backend:**
```bash
# Ejecutar tests
dotnet test

# Con cobertura
dotnet test /p:CollectCoverage=true
```

**Frontend:**
```bash
# Tests unitarios
npm test

# Build de producción
npm run build
```

#### Paso 4: Commit
```bash
git add .
git commit -m "feat: descripción clara de cambios

- Punto 1
- Punto 2"
```

**Guía de commit:**
- `feat:` Nueva feature
- `fix:` Arreglo de bug
- `refactor:` Cambios de código sin cambiar funcionalidad
- `docs:` Cambios en documentación
- `test:` Agregar/modificar tests
- `chore:` Tareas de mantenimiento (deps, config, etc.)

#### Paso 5: Push y Pull Request
```bash
git push origin feature/nombre-descriptivo

# Crear PR en GitHub
```

---

## 🧪 Testing

### Backend Unit Tests

```bash
cd pyreApi

# Ejecutar todos los tests
dotnet test

# Test específico
dotnet test --filter "NombreClase"

# Con verbosidad
dotnet test -v normal
```

**Estructura de tests:**
```
Tests/
├── Services/
│   └── HerramientaServiceTests.cs
├── Controllers/
│   └── HerramientaControllerTests.cs
└── Repositories/
    └── HerramientaRepositoryTests.cs
```

### Frontend E2E Tests

```bash
cd pyre-front

# Tests con Jasmine/Karma
npm test

# Tests de integración (E2E)
ng e2e
```

---

## 🐛 Debugging

### Backend (.NET)

**En Visual Studio:**
1. Poner breakpoint (click en línea)
2. `Debug > Start Debugging` (F5)
3. La app se pausará en el breakpoint
4. Ver variables en Inspector

**En VS Code:**
1. Instalar extensión **C#**
2. Crear `.vscode/launch.json`
3. F5 para iniciar debug

**Usando Logging:**
```csharp
logger.LogInformation("Debug: {value}", variableADebugear);
```

### Frontend (Angular)

**Chrome DevTools:**
1. Abrir http://localhost:4200
2. F12 (abrir DevTools)
3. Ir a Sources
4. Poner breakpoints

**RxJS Debugging:**
```typescript
import { tap } from 'rxjs/operators';

this.service.getData().pipe(
  tap(data => console.log('Data:', data)),
  tap(error => console.error('Error:', error))
).subscribe();
```

---

## 📦 Crear Build para Producción

### Backend
```bash
cd pyreApi

# Build optimizado
dotnet publish -c Release -o ./bin/publish

# El contenedor Docker usa este output
```

### Frontend
```bash
cd pyre-front

# Build optimizado
npm run build

# Output en: dist/pyre/

# Servir localmente para verificar
npx http-server dist/pyre -p 8000
```

---

## 🚢 Deployment

### Backend en Render.com

1. **Conectar repositorio a Render**
   - Ir a https://render.com
   - New > Web Service
   - Conectar GitHub
   - Seleccionar `pyreApi`

2. **Variables de entorno**
   ```
   PORT=8080
   DATABASE_URL=<connection_string>
   JWT_SECRET_KEY=<clave_secreta>
   ASPNETCORE_ENVIRONMENT=Production
   ```

3. **Build & Deploy**
   - Render detecta `Dockerfile` automáticamente
   - Build: `docker build . -t pyre-api`
   - Deploy automático en cada push a `main`

### Frontend en Vercel/Netlify

**Vercel:**
```bash
npm install -g vercel
vercel

# Seleccionar framework: Angular
# Publicado automáticamente
```

**Netlify:**
1. Conectar GitHub a https://app.netlify.com
2. Seleccionar `pyre-front`
3. Build command: `npm run build`
4. Publish directory: `dist/pyre/`

---

## 🔧 Troubleshooting

### Backend

**Error: "Cannot connect to database"**
```bash
# Verificar que BD está corriendo
# SQL Server: Services > SQL Server (MSSQLSERVER)
# PostgreSQL: systemctl status postgresql

# Verificar connection string en appsettings.Development.json
```

**Error: "Migration cannot be applied"**
```bash
# Revertir migración última
dotnet ef database update <migración_anterior>

# Eliminar migración
dotnet ef migrations remove

# Crear nuevamente
dotnet ef migrations add NombreMigracion
dotnet ef database update
```

**Error: "Port 8080 already in use"**
```bash
# Cambiar puerto en Program.cs
var port = Environment.GetEnvironmentVariable("PORT") ?? "8081";

# O matar proceso
lsof -ti:8080 | xargs kill -9  # macOS/Linux
netstat -ano | findstr :8080   # Windows
```

### Frontend

**Error: "ng command not found"**
```bash
npm install -g @angular/cli@latest
```

**Error: "Module not found"**
```bash
# Limpiar node_modules
rm -rf node_modules package-lock.json
npm install
```

**Error: "CORS error from API"**
- Verificar que API está corriendo
- Verificar CORS habilitado en Program.cs
- Verificar URL correcta en `environment.ts`

---

## 📋 Checklist Pre-Deploy

- [ ] Tests pasan localmente
- [ ] Build sin errores (Frontend y Backend)
- [ ] Variables de entorno configuradas
- [ ] Base de datos migrada
- [ ] API responde en endpoints
- [ ] CORS configurado correctamente
- [ ] JWT tokens se generan correctamente
- [ ] Documentación actualizada

---

## 📚 Recursos Útiles

- [Documentación .NET 8](https://learn.microsoft.com/en-us/dotnet/fundamentals/)
- [Entity Framework Core Docs](https://learn.microsoft.com/en-us/ef/core/)
- [Angular Official Docs](https://angular.io/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [JWT.io](https://jwt.io/) - Decodificar tokens

---

**Última actualización:** 29 de abril, 2026  
**Maintainer:** Equipo de Desarrollo Pyre
