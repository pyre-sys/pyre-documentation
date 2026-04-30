# Esquema de Base de Datos - Pyre

Documentación completa del modelo de datos, tablas, relaciones y restricciones.

---

## 📊 Diagrama Entidad-Relación (ER)

```
┌─────────────────┐
│   USUARIO       │
├─────────────────┤
│ Id (PK)         │◄──┐
│ Nombre          │   │
│ Apellido        │   │
│ Legajo (UQ)     │   │
│ Email (UQ)      │   │
│ PasswordHash    │   │ (1:M)
│ RolId (FK)      │   │
│ Activo          │   │
└─────────────────┘   │
        │             │
        │ (1:M)       │
        ▼             │
┌──────────────────────────────┐
│  MOVIMIENTO_HERRAMIENTA      │
├──────────────────────────────┤      ┌──────────────────────┐
│ IdMovimiento (PK)            │     │  HERRAMIENTA         │
│ IdHerramienta (FK)      ────►├────┤ IdHerramienta (PK)   │
│ IdUsuarioGenera (FK)   ──────┘     │ Codigo               │
│ IdUsuarioResponsable (FK)          │ NombreHerramienta    │
│ IdTipoMovimiento (FK)              │ IdFamilia (FK)       │
│ IdObra (FK)                        │ IdPlanta (FK)        │
│ IdProveedor (FK)                   │ IdEstadoFisico (FK)  │
│ IdEstadoAlDevolver (FK)      ─────►│ IdDisponibilidad (FK)│
│ Fecha                              │ Activo               │
│ FechaEstimadaDevolucion            │ Eliminado            │
│ Observaciones                      └──────────────────────┘
└──────────────────────────────┘
        │
        │ (1:M)
        ▼
┌────────────────┐
│   ALERTA       │
├────────────────┤
│ IdAlerta (PK)  │
│ IdMovimiento   │
│ IdTipoAlerta   │
│ FechaGeneracion│
│ Comentario     │
└────────────────┘
```

---

## 📋 Tablas y Columnas

### 1. **USUARIO**
Usuarios del sistema con sus roles y permisos.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador único |
| `Nombre` | VARCHAR(100) | NOT NULL | Nombre del usuario |
| `Apellido` | VARCHAR(100) | NULL | Apellido |
| `Legajo` | VARCHAR(MAX) | NOT NULL, UQ | Código único empleado |
| `Dni` | VARCHAR(20) | NULL | Número documento |
| `Email` | VARCHAR(150) | NULL, UQ | Email contacto |
| `Telefono` | VARCHAR(50) | NULL | Teléfono |
| `RolId` | INT | NOT NULL, FK | Referencia a Rol |
| `AccedeAlSistema` | BOOLEAN | DEFAULT: true | Acceso habilitado |
| `Avatar` | VARCHAR(45) | NULL | URL foto perfil |
| `PasswordHash` | VARCHAR(500) | NULL | Hash bcrypt contraseña |
| `Activo` | BOOLEAN | DEFAULT: true | Registro activo |
| `Eliminado` | BOOLEAN | DEFAULT: false | Borrado lógico |
| `FechaRegistro` | DATETIME | DEFAULT: NOW | Creación |
| `FechaModificacion` | DATETIME | NULL | Última actualización |
| `IdUsuarioCrea` | INT | NULL, FK | Quién creó registro |
| `IdUsuarioModifica` | INT | NULL, FK | Quién modificó |

**Índices:**
```sql
CREATE UNIQUE INDEX IX_Usuario_Legajo ON Usuario(Legajo);
CREATE UNIQUE INDEX IX_Usuario_Email ON Usuario(Email);
CREATE INDEX IX_Usuario_RolId ON Usuario(RolId);
```

---

### 2. **ROL**
Roles del sistema (Administrador, Supervisor, Usuario).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Administrador", "Supervisor", "Usuario" |
| `Descripcion` | VARCHAR(500) | NULL | Permisos incluidos |

---

### 3. **HERRAMIENTA**
Inventario de herramientas disponibles.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `IdHerramienta` | INT | PK, AUTO | Identificador |
| `Codigo` | VARCHAR(50) | NOT NULL, UQ | Código único (ej: H-001) |
| `NombreHerramienta` | VARCHAR(150) | NOT NULL | Nombre descriptivo |
| `IdFamilia` | INT | NOT NULL, FK | Tipo/categoría |
| `Tipo` | VARCHAR(100) | NULL | Subtipo específico |
| `Marca` | VARCHAR(100) | NULL | Fabricante |
| `Serie` | VARCHAR(100) | NULL | Número de serie |
| `FechaDeIngreso` | DATETIME | NOT NULL | Cuándo ingresó |
| `CostoDolares` | DECIMAL(12,2) | NULL | Costo USD |
| `UbicacionFisica` | VARCHAR(150) | NULL | Dónde está guardada |
| `Ubicacion` | VARCHAR(50) | NULL | Ubicación resumida |
| `IdEstadoFisico` | INT | NOT NULL, FK | Estado físico actual |
| `IdPlanta` | INT | NOT NULL, FK | Planta asignada |
| `IdDisponibilidad` | INT | NOT NULL, FK | Disponible/Prestada/etc |
| `DiasAlerta` | INT | DEFAULT: 5 | Días para alerta de devolución |
| `Activo` | BOOLEAN | DEFAULT: true | Activa en inventario |
| `Eliminado` | BOOLEAN | DEFAULT: false | Borrado lógico |

**Índices:**
```sql
CREATE UNIQUE INDEX IX_Herramienta_Codigo ON Herramienta(Codigo);
CREATE INDEX IX_Herramienta_IdFamilia ON Herramienta(IdFamilia);
CREATE INDEX IX_Herramienta_IdDisponibilidad ON Herramienta(IdDisponibilidad);
CREATE INDEX IX_Herramienta_IdPlanta ON Herramienta(IdPlanta);
```

---

### 4. **FAMILIA_HERRAMIENTAS**
Categorías de herramientas (Manuales, Eléctricas, Hidráulicas, etc.).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Manuales", "Eléctricas", etc |
| `Descripcion` | VARCHAR(500) | NULL | Detalles de la familia |

---

### 5. **ESTADO_DISPONIBILIDAD_HERRAMIENTA**
Estados de disponibilidad (Disponible, Prestada, Mantenimiento, etc.).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Disponible", "Prestada", "Mantenimiento", "Fuera de Servicio" |

---

### 6. **ESTADO_FISICO_HERRAMIENTA**
Condiciones físicas (Bueno, Dañado, Requiere Mantenimiento, etc.).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Bueno", "Dañado", "Requiere Mantenimiento" |

---

### 7. **PLANTA**
Ubicaciones físicas (plantas, almacenes, etc.).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Planta A", "Almacén Central" |
| `Ubicacion` | VARCHAR(200) | NULL | Dirección/zona |

---

### 8. **MOVIMIENTO_HERRAMIENTA**
Registro de todos los movimientos (préstamos, devoluciones, mantenimiento).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `IdMovimiento` | INT | PK, AUTO | Identificador |
| `IdHerramienta` | INT | NOT NULL, FK | Herramienta involucrada |
| `IdUsuarioGenera` | INT | NOT NULL, FK | Usuario que genera mov |
| `IdUsuarioResponsable` | INT | NULL, FK | Responsable de la herramienta |
| `IdTipoMovimiento` | INT | NOT NULL, FK | Tipo de movimiento |
| `IdObra` | INT | NULL, FK | Obra relacionada |
| `IdProveedor` | INT | NULL, FK | Proveedor (mantenimiento) |
| `Fecha` | DATETIME | NOT NULL | Cuándo sucedió |
| `FechaEstimadaDevolucion` | DATETIME | NULL | Cuándo retornar (préstamo) |
| `EstadoHerramientaAlDevolver` | INT | NULL, FK | Estado físico al devolver |
| `Observaciones` | TEXT | NULL | Notas adicionales |

**Tipos de Movimiento (IdTipoMovimiento):**
```
1 → Préstamo
2 → Devolución
3 → Envío a Reparación
4 → Baja del inventario
5 → Alta al inventario
```

**Índices:**
```sql
CREATE INDEX IX_Movimiento_IdHerramienta ON Movimiento_Herramienta(IdHerramienta);
CREATE INDEX IX_Movimiento_IdUsuarioGenera ON Movimiento_Herramienta(IdUsuarioGenera);
CREATE INDEX IX_Movimiento_Fecha ON Movimiento_Herramienta(Fecha);
CREATE INDEX IX_Movimiento_FechaEstimada ON Movimiento_Herramienta(FechaEstimadaDevolucion);
```

---

### 9. **TIPO_MOVIMIENTO_HERRAMIENTA**
Tipos de movimiento disponibles.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Préstamo", "Devolución", etc |

---

### 10. **ALERTA**
Alertas automáticas generadas por el sistema (préstamos vencidos, etc.).

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `IdAlerta` | INT | PK, AUTO | Identificador |
| `IdMovimiento` | INT | NOT NULL, FK | Movimiento que generó alerta |
| `IdTipoAlerta` | INT | NOT NULL, FK | Tipo de alerta |
| `FechaGeneracion` | DATETIME | NOT NULL | Cuándo se creó |
| `Comentario` | TEXT | NULL | Detalles adicionales |
| `IdModifica` | INT | NULL, FK | Usuario que resolvió |
| `Activo` | BOOLEAN | DEFAULT: true | Alerta pendiente |

**Índices:**
```sql
CREATE INDEX IX_Alerta_IdMovimiento ON Alerta(IdMovimiento);
CREATE INDEX IX_Alerta_IdTipoAlerta ON Alerta(IdTipoAlerta);
CREATE INDEX IX_Alerta_Activo ON Alerta(Activo);
```

---

### 11. **TIPO_ALERTA**
Tipos de alertas disponibles.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(100) | NOT NULL | "Préstamo vencido", "Mantenimiento pendiente" |

---

### 12. **OBRA**
Obras/proyectos donde se utilizan herramientas.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(150) | NOT NULL | Nombre del proyecto |
| `Ubicacion` | VARCHAR(200) | NULL | Dónde se ubica |
| `FechaInicio` | DATETIME | NULL | Inicio proyecto |
| `FechaFin` | DATETIME | NULL | Fin proyecto |
| `Activa` | BOOLEAN | DEFAULT: true | Obra en activo |

---

### 13. **PROVEEDOR**
Proveedores para mantenimiento y reparación.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `Nombre` | VARCHAR(150) | NOT NULL | Nombre empresa |
| `Contacto` | VARCHAR(100) | NULL | Persona contacto |
| `Telefono` | VARCHAR(20) | NULL | Teléfono |
| `Email` | VARCHAR(150) | NULL | Email |
| `Activo` | BOOLEAN | DEFAULT: true | Proveedor activo |

---

### 14. **AUDITOR_GENERAL**
Registro de auditoría: todas las acciones en el sistema.

| Columna | Tipo | Restricción | Descripción |
|---------|------|------------|-------------|
| `Id` | INT | PK, AUTO | Identificador |
| `UsuarioId` | INT | NULL, FK | Quién realizó acción |
| `Accion` | VARCHAR(20) | NOT NULL | "CREATE", "UPDATE", "DELETE" |
| `Entidad` | VARCHAR(100) | NOT NULL | "Herramienta", "Usuario", etc |
| `EntityId` | INT | NULL | ID del registro afectado |
| `Detalles` | TEXT | NULL | Descripción cambios |
| `Timestamp` | DATETIME | NOT NULL, DEFAULT: NOW | Cuándo sucedió |

**Índices:**
```sql
CREATE INDEX IX_Auditor_UsuarioId ON Auditor_General(UsuarioId);
CREATE INDEX IX_Auditor_Timestamp ON Auditor_General(Timestamp);
CREATE INDEX IX_Auditor_Entidad ON Auditor_General(Entidad);
```

---

## 🔑 Relaciones Clave

### Usuario → Rol
```
1 Usuario : M Roles
- Usuario.RolId → Rol.Id
```

### Herramienta → Familia
```
1 FamiliaHerramientas : M Herramientas
- Herramienta.IdFamilia → FamiliaHerramientas.Id
```

### Herramienta → EstadoDisponibilidad
```
1 EstadoDisponibilidad : M Herramientas
- Herramienta.IdDisponibilidad → EstadoDisponibilidad.Id
```

### Herramienta → MovimientoHerramienta
```
1 Herramienta : M Movimientos
- MovimientoHerramienta.IdHerramienta → Herramienta.IdHerramienta
```

### MovimientoHerramienta → Usuario (Genera)
```
1 Usuario : M Movimientos (como generador)
- MovimientoHerramienta.IdUsuarioGenera → Usuario.Id
```

### MovimientoHerramienta → Usuario (Responsable)
```
1 Usuario : M Movimientos (como responsable)
- MovimientoHerramienta.IdUsuarioResponsable → Usuario.Id
```

### MovimientoHerramienta → Alerta
```
1 MovimientoHerramienta : M Alertas
- Alerta.IdMovimiento → MovimientoHerramienta.IdMovimiento
```

---

## 📈 Cambios Recientes (Migraciones)

**Consultar migraciones aplicadas:**
```bash
cd pyreApi
dotnet ef migrations list
```

**Migraciones principales:**
```
- Initial: Creación de tablas base
- AddTipoAlerta: Tabla de tipos de alertas
- AddAuditoria: Sistema de auditoría general
- AddPlanta: Gestión de plantas/ubicaciones
```

---

## 🔐 Restricciones de Integridad

### Unicidad (UNIQUE)
- `Usuario.Legajo` - Cada empleado tiene legajo único
- `Usuario.Email` - Cada email es único
- `Herramienta.Codigo` - Cada herramienta tiene código único

### Claves Foráneas (FOREIGN KEY)
```sql
-- Herramienta → FamiliaHerramientas
ALTER TABLE Herramienta 
ADD CONSTRAINT FK_Herramienta_Familia 
FOREIGN KEY (IdFamilia) REFERENCES FamiliaHerramientas(Id);

-- MovimientoHerramienta → Usuario (Responsable)
ALTER TABLE MovimientoHerramienta 
ADD CONSTRAINT FK_Movimiento_UsuarioResponsable 
FOREIGN KEY (IdUsuarioResponsable) REFERENCES Usuario(Id);

-- Y más...
```

### ON DELETE Behavior
- `CASCADE` en relaciones 1:M (si se borra herramienta, borrar movimientos)
- `SET NULL` en referencias opcionales
- `RESTRICT` en datos críticos (no permitir borrar usuario si tiene movimientos)

---

## 📊 Datos de Ejemplo (Seed)

**Roles iniciales:**
```sql
INSERT INTO Rol (Id, Nombre) VALUES 
(1, 'Administrador'),
(2, 'Supervisor'),
(3, 'Usuario');
```

**Estados de disponibilidad:**
```sql
INSERT INTO EstadoDisponibilidadHerramienta VALUES
(1, 'Disponible'),
(2, 'Prestada'),
(3, 'Mantenimiento'),
(4, 'Fuera de Servicio');
```

**Estados físicos:**
```sql
INSERT INTO EstadoFisicoHerramienta VALUES
(1, 'Bueno'),
(2, 'Desgastado'),
(3, 'Dañado'),
(4, 'Requiere Mantenimiento');
```

---

## 🔍 Queries Útiles

### Herramientas prestadas vencidas
```sql
SELECT h.NombreHerramienta, m.FechaEstimadaDevolucion, u.Nombre
FROM MovimientoHerramienta m
JOIN Herramienta h ON m.IdHerramienta = h.IdHerramienta
JOIN Usuario u ON m.IdUsuarioResponsable = u.Id
JOIN TipoMovimientoHerramienta t ON m.IdTipoMovimiento = t.Id
WHERE t.Nombre = 'Préstamo' 
  AND m.FechaEstimadaDevolucion < GETDATE()
  AND m.Fecha IS NULL;
```

### Auditoría de un usuario específico
```sql
SELECT * FROM AuditorGeneral
WHERE UsuarioId = @usuarioId
ORDER BY Timestamp DESC;
```

### Herramientas por planta
```sql
SELECT h.NombreHerramienta, p.Nombre as Planta, ed.Nombre as Disponibilidad
FROM Herramienta h
JOIN Planta p ON h.IdPlanta = p.Id
JOIN EstadoDisponibilidadHerramienta ed ON h.IdDisponibilidad = ed.Id
WHERE h.IdPlanta = @plantaId;
```

---

## 🛠️ Mantenimiento de BD

### Respaldar base de datos
```bash
# SQL Server
BACKUP DATABASE PyreDb TO DISK = 'C:\Backups\PyreDb.bak';

# PostgreSQL
pg_dump pyredb > pyredb_backup.sql
```

### Restaurar base de datos
```bash
# SQL Server
RESTORE DATABASE PyreDb FROM DISK = 'C:\Backups\PyreDb.bak';

# PostgreSQL
psql pyredb < pyredb_backup.sql
```

---

**Última actualización:** 29 de abril, 2026  
**Versión Schema:** 1.0  
**Compatibility:** .NET 8 + EF Core 8
