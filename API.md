# Referencia de API REST - Pyre

Documentación técnica de todos los endpoints disponibles en la API de Pyre.

**URL Base:** `https://pyre-backend.onrender.com`  
**Versión API:** 1.0  
**Formato:** JSON  
**Autenticación:** JWT Bearer Token

---

## 📋 Tabla de Contenidos

1. [Autenticación](#autenticación)
2. [Herramientas](#herramientas)
3. [Movimientos](#movimientos)
4. [Usuarios](#usuarios)
5. [Alertas](#alertas)
6. [Códigos de Error](#códigos-de-error)
7. [Ejemplos](#ejemplos)

---

## 🔐 Autenticación

Todos los endpoints (excepto login) requieren un JWT Token válido en el header `Authorization`.

### Login
Obtener token JWT para acceder a recursos protegidos.

```
POST /api/auth/login
Content-Type: application/json
```

**Parámetros:**
```json
{
  "legajo": "string - Identificador único del usuario (requerido)",
  "password": "string - Contraseña del usuario (requerido)"
}
```

**Respuesta 200 OK:**
```json
{
  "status": 200,
  "message": "Login exitoso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": 1,
    "nombre": "Juan Pérez",
    "legajo": "001",
    "email": "juan@empresa.com",
    "rolId": 1
  }
}
```

**Respuesta 401 Unauthorized:**
```json
{
  "status": 401,
  "message": "Credenciales inválidas"
}
```

**Nota del Token:**
- Expira después de 24 horas
- Se envía en cada request: `Authorization: Bearer {token}`
- Si expira: realizar nuevo login
- Almacenar en `localStorage` (navegador) o `Keychain/Keystore` (móvil)

---

## 🔧 Herramientas

Gestión completa del inventario de herramientas.

### Listar todas las herramientas
```
GET /api/herramientas
Authorization: Bearer {token}
```

**Parámetros Query (opcionales):**
- `page` (int) - Número de página (defecto: 1)
- `pageSize` (int) - Registros por página (defecto: 50)
- `estado` (string) - Filtrar por estado: "Disponible", "Prestada", "Mantenimiento", "Fuera de Servicio"
- `familia` (string) - Filtrar por familia
- `search` (string) - Búsqueda por nombre

**Respuesta 200 OK:**
```json
[
  {
    "id": 1,
    "nombre": "Martillo",
    "descripcion": "Martillo de acero forjado",
    "estado": "Disponible",
    "familia": "Herramientas manuales",
    "proveedor": "Acme Corp",
    "ubicacion": "Almacén A",
    "estadoFisico": "Bueno",
    "fechaCreacion": "2026-01-15T10:30:00",
    "ultimaModificacion": "2026-04-29T14:22:00"
  }
]
```

---

### Obtener herramienta específica
```
GET /api/herramientas/{id}
Authorization: Bearer {token}
```

**Parámetros:**
- `id` (int, path) - ID de la herramienta (requerido)

**Respuesta 200 OK:** [Ver estructura arriba]

**Respuesta 404 Not Found:**
```json
{
  "status": 404,
  "message": "Herramienta no encontrada"
}
```

---

### Crear herramienta
```
POST /api/herramientas
Authorization: Bearer {token}
Content-Type: application/json
```

**Body (JSON):**
```json
{
  "nombre": "string - Nombre de herramienta (requerido, max 100 chars)",
  "descripcion": "string - Descripción (opcional, max 500 chars)",
  "familia": "string - Familia/categoría (requerido)",
  "proveedor": "string - Proveedor (opcional)",
  "ubicacion": "string - Ubicación actual (opcional)"
}
```

**Respuesta 201 Created:**
```json
{
  "id": 3,
  "nombre": "Destornillador",
  "estado": "Disponible",
  "fechaCreacion": "2026-04-29T15:45:00"
}
```

**Respuesta 400 Bad Request:**
```json
{
  "status": 400,
  "message": "El nombre es requerido",
  "errors": ["nombre"]
}
```

---

### Actualizar herramienta
```
PUT /api/herramientas/{id}
Authorization: Bearer {token}
Content-Type: application/json
```

**Parámetros:**
- `id` (int, path) - ID de la herramienta (requerido)

**Body:** [Ver estructura en Crear]

**Respuesta 200 OK:**
```json
{
  "status": 200,
  "message": "Herramienta actualizada correctamente",
  "data": { /* herramienta actualizada */ }
}
```

---

### Eliminar herramienta
```
DELETE /api/herramientas/{id}
Authorization: Bearer {token}
```

**Parámetros:**
- `id` (int, path) - ID de la herramienta (requerido)

**Respuesta 200 OK:**
```json
{
  "status": 200,
  "message": "Herramienta eliminada correctamente"
}
```

**Respuesta 400 Bad Request:**
```json
{
  "status": 400,
  "message": "No puede eliminar una herramienta con movimientos activos"
}
```

---

## 📦 Movimientos

Registro de préstamos, devoluciones, mantenimiento e inspecciones.

### Listar movimientos
```
GET /api/movimientos
Authorization: Bearer {token}
```

**Parámetros Query (opcionales):**
- `herramientaId` (int) - Filtrar por ID de herramienta
- `tipo` (string) - "Préstamo", "Devolución", "Mantenimiento", "Inspección"
- `estado` (string) - "Pendiente", "Completado", "Cancelado"
- `desde` (date) - Fecha inicial (YYYY-MM-DD)
- `hasta` (date) - Fecha final (YYYY-MM-DD)

**Respuesta 200 OK:**
```json
[
  {
    "id": 1,
    "herramientaId": 1,
    "herramientaNombre": "Martillo",
    "tipo": "Préstamo",
    "fechaMovimiento": "2026-04-29T10:30:00",
    "usuarioId": 1,
    "usuarioNombre": "Juan Pérez",
    "estado": "Completado",
    "descripcion": "Préstamo para obra en Planta A",
    "fechaLimiteDevolucion": "2026-05-05T23:59:59",
    "fechaDevolucion": "2026-05-04T16:20:00"
  }
]
```

---

### Crear movimiento (Préstamo/Mantenimiento)
```
POST /api/movimientos
Authorization: Bearer {token}
Content-Type: application/json
```

**Body:**
```json
{
  "herramientaId": 1,
  "tipo": "Préstamo | Mantenimiento | Inspección",
  "descripcion": "string (opcional, max 500 chars)",
  "fechaLimiteDevolucion": "2026-05-05T23:59:59 (ISO 8601, para Préstamo)"
}
```

**Respuesta 201 Created:**
```json
{
  "id": 5,
  "herramientaId": 1,
  "tipo": "Préstamo",
  "estado": "Pendiente",
  "fechaCreacion": "2026-04-29T15:45:00"
}
```

---

### Completar movimiento (Devolución)
```
POST /api/movimientos/{id}/completar
Authorization: Bearer {token}
```

**Parámetros:**
- `id` (int, path) - ID del movimiento

**Body (opcional):**
```json
{
  "observaciones": "Estado de la herramienta al devolver"
}
```

**Respuesta 200 OK:**
```json
{
  "status": 200,
  "message": "Movimiento completado",
  "movimiento": {
    "id": 1,
    "estado": "Completado",
    "fechaDevolucion": "2026-04-29T16:00:00"
  }
}
```

---

## 👥 Usuarios

Gestión de usuarios del sistema.

### Listar usuarios
```
GET /api/usuarios
Authorization: Bearer {token}
```

**Parámetros Query (opcionales):**
- `rolId` (int) - Filtrar por rol
- `estado` (string) - "Activo", "Inactivo"
- `search` (string) - Búsqueda por nombre o legajo

**Respuesta 200 OK:**
```json
[
  {
    "id": 1,
    "nombre": "Juan Pérez",
    "legajo": "001",
    "email": "juan@empresa.com",
    "rol": "Administrador",
    "estado": "Activo",
    "fechaCreacion": "2026-01-10T09:00:00"
  }
]
```

---

### Crear usuario
```
POST /api/usuarios
Authorization: Bearer {token}
Content-Type: application/json
```

**Body:**
```json
{
  "nombre": "string (requerido, max 100 chars)",
  "legajo": "string (requerido, único, max 20 chars)",
  "email": "string (requerido, formato email, único)",
  "password": "string (requerido, min 8 chars)",
  "rolId": 1
}
```

**Respuesta 201 Created:**
```json
{
  "id": 10,
  "nombre": "Carlos López",
  "legajo": "010",
  "email": "carlos@empresa.com",
  "rol": "Usuario"
}
```

---

## 🚨 Alertas

Alertas automáticas generadas por el sistema.

### Listar alertas
```
GET /api/alertas
Authorization: Bearer {token}
```

**Parámetros Query (opcionales):**
- `estado` (string) - "Pendiente", "Resuelta"
- `tipo` (string) - "Movimiento vencido", "Mantenimiento pendiente", "Herramienta dañada"
- `desde` (date) - Fecha inicial

**Respuesta 200 OK:**
```json
[
  {
    "id": 1,
    "herramientaId": 17,
    "herramientaNombre": "Taladro Industrial",
    "tipo": "Movimiento vencido",
    "descripcion": "Préstamo vencido hace 3 días",
    "fechaAlerta": "2026-04-29",
    "estado": "Pendiente",
    "severidad": "Alta"
  }
]
```

---

### Marcar alerta como resuelta
```
PUT /api/alertas/{id}/resolver
Authorization: Bearer {token}
```

**Respuesta 200 OK:**
```json
{
  "status": 200,
  "message": "Alerta resuelta"
}
```

---

## 📊 Auditoría General

Registro de todas las acciones en el sistema.

### Obtener auditoría
```
GET /api/auditor-general
Authorization: Bearer {token}
```

**Parámetros Query (opcionales):**
- `usuarioId` (int) - Filtrar por usuario
- `tipo` (string) - Tipo de acción
- `desde` (date) - Fecha inicial
- `hasta` (date) - Fecha final
- `page` (int) - Número de página

**Respuesta 200 OK:**
```json
[
  {
    "id": 1,
    "usuarioId": 1,
    "usuarioNombre": "Juan Pérez",
    "accion": "CREATE",
    "entidad": "Herramienta",
    "entityId": 5,
    "detalles": "Se creó herramienta: Martillo",
    "timestamp": "2026-04-29T15:45:00"
  }
]
```

---

## ✅ Códigos de Error

| Código | Significado | Descripción |
|--------|-----------|------------|
| **200** | OK | Solicitud exitosa |
| **201** | Created | Recurso creado exitosamente |
| **204** | No Content | Solicitud exitosa pero sin contenido |
| **400** | Bad Request | Datos inválidos o incompletos |
| **401** | Unauthorized | Token no válido o expirado |
| **403** | Forbidden | Permiso insuficiente (rol no autorizado) |
| **404** | Not Found | Recurso no existe |
| **409** | Conflict | Violación de integridad (ej: legajo duplicado) |
| **500** | Server Error | Error interno del servidor |

**Respuesta de Error (ejemplo):**
```json
{
  "status": 400,
  "message": "Validación fallida",
  "errors": {
    "nombre": "El nombre es requerido",
    "email": "Email inválido"
  }
}
```

---

## 📝 Ejemplos

### Ejemplo 1: Login completo (cURL)
```bash
curl -X POST https://pyre-backend.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "legajo": "001",
    "password": "miPassword123"
  }'

# Respuesta:
# {
#   "status": 200,
#   "message": "Login exitoso",
#   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
#   "usuario": {...}
# }
```

### Ejemplo 2: Obtener herramientas con token
```bash
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl https://pyre-backend.onrender.com/api/herramientas \
  -H "Authorization: Bearer $TOKEN"
```

### Ejemplo 3: Crear herramienta
```bash
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl -X POST https://pyre-backend.onrender.com/api/herramientas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Sierra Circular",
    "descripcion": "Para cortes precisos de madera",
    "familia": "Herramientas eléctricas",
    "proveedor": "Bosch"
  }'
```

### Ejemplo 4: Registrar préstamo (JavaScript/Fetch)
```javascript
const token = localStorage.getItem('authToken');

fetch('https://pyre-backend.onrender.com/api/movimientos', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    herramientaId: 1,
    tipo: 'Préstamo',
    fechaLimiteDevolucion: '2026-05-05T23:59:59',
    descripcion: 'Préstamo para mantenimiento'
  })
})
.then(res => res.json())
.then(data => console.log(data));
```

### Ejemplo 5: Filtrar herramientas por estado
```bash
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# Obtener solo herramientas disponibles
curl "https://pyre-backend.onrender.com/api/herramientas?estado=Disponible&familia=Herramientas%20manuales" \
  -H "Authorization: Bearer $TOKEN"
```

---

## 🔒 Consideraciones de Seguridad

1. **HTTPS Obligatorio:** Todos los requests deben ser HTTPS en producción
2. **Token en Header:** El token debe enviarse en el header `Authorization: Bearer {token}`, **nunca en query params**
3. **Expiración:** Los tokens expiran después de 24 horas
4. **Rotación de Secretos:** Cambiar la clave secreta JWT regularmente
5. **Rate Limiting:** (Por implementar) Limitar requests por IP/usuario
6. **CORS:** Verificar que solo dominios autorizados accedan

---

**Última actualización:** 29 de abril, 2026  
**Siguiente revisión:** 29 de mayo, 2026
