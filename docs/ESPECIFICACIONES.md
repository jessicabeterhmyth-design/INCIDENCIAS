# Especificaciones del Proyecto - Tópico Ceturgh Perú

## 1. Requisitos Funcionales

### 1.1 Autenticación y Autorización

#### Registro de Usuarios
- El usuario puede registrarse seleccionando:
  - **Sede**: Piura / Sullana
  - **Carrera**: Gastronomía, Administración, Cocina, Panadería y Pastelería, Aviación Comercial, Bar
- El registro requiere datos básicos: nombre, email, contraseña, sede, carrera

#### Login
- Sistema de autenticación con email y contraseña
- Tokens JWT para gestión de sesiones
- Recuperación de contraseña

#### Gestión de Roles
- **Solo el Administrador** puede:
  - Crear nuevos usuarios
  - Asignar roles (Administrador / Usuario Normal)
  - Editar información de usuarios
  - Desactivar/Eliminar usuarios
  
- **Usuario Normal** no puede:
  - Acceder al módulo de administración de usuarios
  - Crear ni modificar otros usuarios
  - Ver datos administrativos sensibles

### 1.2 Módulo de Ficha Médica

**Acceso**: Administrador + Usuario Normal

#### Campos de Ficha Médica
- Datos personales del estudiante
- Antecedentes médicos
- Alergias conocidas
- Medicamentos actuales
- Condiciones preexistentes
- Fecha de última consulta
- Notas médicas
- Estado de salud actual

#### Funcionalidades
- Crear nueva ficha médica
- Editar ficha médica existente
- Visualizar ficha completa
- Registro de consultas médicas
- Historial de cambios

### 1.3 Módulo de Ficha Psicológica

**Acceso**: Administrador + Usuario Normal

#### Campos de Ficha Psicológica
- Datos del estudiante
- Historial de evaluaciones psicológicas
- Diagnóstico psicológico
- Plan de intervención
- Notas de sesiones
- Observaciones del psicólogo
- Seguimiento y evolución

#### Funcionalidades
- Crear evaluación psicológica
- Registrar sesiones de seguimiento
- Documentar diagnósticos y recomendaciones
- Visualizar evolución del estudiante

### 1.4 Módulo de Atenciones Diarias

**Acceso**: Administrador + Usuario Normal

#### Funcionalidades
- Registrar atención diaria brindada
- Tipo de atención: Médica / Psicológica / Ambas
- Fecha y hora de atención
- Personal responsable
- Descripción de la atención
- Seguimiento recomendado

#### Características
- Calendario de atenciones
- Búsqueda de atenciones por fecha/estudiante
- Filtrado por tipo de atención
- Notificaciones de atenciones pendientes

### 1.5 Módulo de Historial de Atención

**Acceso**: Administrador + Usuario Normal

#### Funcionalidades
- Visualizar cronología completa de atenciones
- Filtrar por:
  - Estudiante
  - Fecha (rango)
  - Tipo de atención
  - Personal responsable
- Exportar historial en PDF
- Visualización de gráficos/estadísticas
- Búsqueda avanzada

### 1.6 Módulo de Administración de Usuarios

**Acceso**: Solo Administrador

#### Funcionalidades
- Listar todos los usuarios
- Crear nuevo usuario
- Editar información de usuario
- Cambiar rol de usuario (Admin ↔ Usuario Normal)
- Desactivar/Activar usuario
- Eliminar usuario
- Visualizar log de acciones de usuario
- Resetear contraseña

#### Datos a Gestionar
- Nombre completo
- Email
- Teléfono (opcional)
- Sede asignada
- Carrera asignada
- Rol (Administrador / Usuario Normal)
- Estado (Activo / Inactivo)
- Fecha de creación
- Última sesión

## 2. Requisitos No Funcionales

### 2.1 Seguridad
- Contraseñas encriptadas (bcrypt)
- Autenticación JWT
- HTTPS obligatorio
- Validación de permisos en cada acción
- Logging de acciones administrativas

### 2.2 Rendimiento
- Carga de páginas < 2 segundos
- Búsquedas en historial < 1 segundo
- Soporte para 1000+ usuarios simultáneos

### 2.3 Usabilidad
- Interfaz intuitiva y responsiva
- Disponible en desktop, tablet y móvil
- Navegación clara entre módulos
- Confirmación de acciones críticas

### 2.4 Disponibilidad
- Uptime 99%
- Backups diarios
- Recuperación ante fallos

## 3. Estructura de Base de Datos

### Tablas Principales

#### users
```
- id (PK)
- nombre_completo
- email (UNIQUE)
- password_hash
- telefono
- sede (Piura / Sullana)
- carrera (enum)
- rol (ENUM: 'admin', 'usuario')
- estado (ENUM: 'activo', 'inactivo')
- fecha_creacion
- fecha_actualizacion
- ultimo_login
```

#### ficha_medica
```
- id (PK)
- usuario_id (FK)
- fecha_creacion
- antecedentes_medicos
- alergias
- medicamentos_actuales
- condiciones_preexistentes
- estado_salud
- ultima_consulta
- notas
- fecha_actualizacion
```

#### ficha_psicologica
```
- id (PK)
- usuario_id (FK)
- fecha_creacion
- evaluacion_psicologica
- diagnostico
- plan_intervencion
- observaciones
- fecha_actualizacion
```

#### atenciones_diarias
```
- id (PK)
- usuario_id (FK)
- personal_responsable_id (FK)
- tipo_atencion (ENUM: 'medica', 'psicologica', 'ambas')
- fecha_atencion
- hora_atencion
- descripcion
- seguimiento_recomendado
- fecha_creacion
```

#### historial_acciones
```
- id (PK)
- usuario_id (FK)
- accion (texto)
- tabla_afectada
- fecha_accion
- ip_address
```

## 4. Flujos de Usuario

### 4.1 Flujo de Registro
1. Usuario accede a pantalla de registro
2. Ingresa datos básicos
3. Selecciona sede (Piura / Sullana)
4. Selecciona carrera
5. Crea contraseña
6. Sistema envía email de confirmación
7. Usuario queda con rol "Usuario Normal"

### 4.2 Flujo de Administrador Creando Usuario
1. Admin accede a módulo de administración
2. Click en "Nuevo Usuario"
3. Completa formulario con datos del usuario
4. Asigna sede y carrera
5. Define rol inicial (Admin / Usuario Normal)
6. Sistema genera contraseña temporal y la envía por email
7. Usuario puede cambiar contraseña en primer login

### 4.3 Flujo de Consulta de Historial
1. Usuario accede a módulo de historial
2. Sistema carga todas las atenciones del usuario
3. Usuario puede filtrar por fecha, tipo, etc.
4. Selecciona una atención para ver detalles
5. Puede exportar el historial completo

## 5. Pantallas Principales

- **Login**
- **Registro**
- **Dashboard/Home**
- **Ficha Médica**
- **Ficha Psicológica**
- **Atenciones Diarias**
- **Historial de Atención**
- **Administración de Usuarios** (solo admin)
- **Mi Perfil**
- **Configuración**

## 6. Consideraciones Especiales

- El logo "Tópico Ceturgh Perú" debe estar visible en header
- Colores corporativos de la institución
- Accesibilidad WCAG 2.1 nivel AA
- Multi-idioma (Español / Inglés) - opcional
- Impresión de reportes en PDF
