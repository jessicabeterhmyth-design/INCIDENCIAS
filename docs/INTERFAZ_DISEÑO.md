# Diseño de Interfaz - Tópico Ceturgh Perú

## 🎨 Paleta de Colores Recomendada

```
Color Primario: #1E88E5 (Azul)
Color Secundario: #43A047 (Verde)
Color Acento: #FB8C00 (Naranja)
Color de Fondo: #F5F5F5 (Gris claro)
Color de Texto: #212121 (Gris oscuro)
Color de Error: #E53935 (Rojo)
Color de Éxito: #43A047 (Verde)
```

## 📱 Estructura de Navegación Principal

```
┌─────────────────────────────────────────────────┐
│  🏥 TÓPICO CETURGH PERÚ          👤 Mi Perfil  │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ Dashboard    │  │ Ficha Médica │            │
│  └──────────────┘  └──────────────┘            │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ Ficha Psico  │  │ Atenciones   │            │
│  └──────────────┘  └──────────────┘            │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ Historial    │  │ Administración│            │
│  │              │  │ (Solo Admin)  │            │
│  └──────────────┘  └──────────────┘            │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 🔐 Pantalla 1: LOGIN

```
┌─────────────────────────────────────────┐
│                                         │
│         🏥 TÓPICO CETURGH PERÚ          │
│                                         │
│      ┌─────────────────────────┐        │
│      │  Iniciar Sesión         │        │
│      └─────────────────────────┘        │
│                                         │
│      Email:                             │
│      ┌─────────────────────────┐        │
│      │                         │        │
│      └─────────────────────────┘        │
│                                         │
│      Contraseña:                        │
│      ┌─────────────────────────┐        │
│      │ ••••••••••              │        │
│      └─────────────────────────┘        │
│                                         │
│      ┌─────────────────────────┐        │
│      │  INGRESAR               │        │
│      └─────────────────────────┘        │
│                                         │
│      ¿No tienes cuenta? Regístrate      │
│      ¿Olvidaste tu contraseña?          │
│                                         │
└─────────────────────────────────────────┘
```

---

## 📝 Pantalla 2: REGISTRO

```
┌─────────────────────────────────────────────┐
│         🏥 TÓPICO CETURGH PERÚ              │
│                                             │
│      Crear Nueva Cuenta                     │
│                                             │
│  Nombre Completo:                           │
│  ┌─────────────────────────────────────┐    │
│  │                                     │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  Email:                                     │
│  ┌─────────────────────────────────────┐    │
│  │                                     │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  Sede:  ◉ Piura  ○ Sullana                  │
│                                             │
│  Carrera:                                   │
│  ┌─────────────────────────────────────┐    │
│  │ Selecciona una carrera...     ▼    │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  Contraseña:                                │
│  ┌─────────────────────────────────────┐    │
│  │ ••••••••••                          │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  Confirmar Contraseña:                      │
│  ┌─────────────────────────────────────┐    │
│  │ ••••••••••                          │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌──────────────┐      ┌──────────────┐    │
│  │  CANCELAR    │      │  REGISTRAR   │    │
│  └──────────────┘      └──────────────┘    │
│                                             │
│  ¿Ya tienes cuenta? Inicia sesión           │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 📊 Pantalla 3: DASHBOARD

```
┌──────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ          👤 Juan Pérez  📤   │
├──────────────────────────────────────────────��───────┤
│                                                      │
│  DASHBOARD - Bienvenido Juan                         │
│                                                      │
│  ┌────────────────┐  ┌────────────────┐             │
│  │ 📋 MIS FICHAS  │  │ 📅 PRÓXIMAS    │             │
│  │                │  │ ATENCIONES     │             │
│  │ • Médica       │  │                │             │
│  │ • Psicológica  │  │ • 21/05 10:00  │             │
│  └────────────────┘  │ • 23/05 14:30  │             │
│                      │ • 25/05 09:00  │             │
│  ┌────────────────┐  └────────────────┘             │
│  │ 📈 ESTADÍSTICAS│                                 │
│  │                │  ┌────────────────┐             │
│  │ Atenciones:    │  │ ⚠️  ALERTAS     │             │
│  │ • Este mes: 8  │  │                │             │
│  │ • Totales: 24  │  │ • Revisar ficha│             │
│  │                │  │   psicológica  │             │
│  └────────────────┘  └────────────────┘             │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 🏥 Pantalla 4: FICHA MÉDICA

```
┌────────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ                           👤    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  📋 FICHA MÉDICA - Juan Pérez                          │
│                                                        │
│  Información Personal                                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Nombre: Juan Pérez García                        │  │
│  │ Sede: Piura          Carrera: Gastronomía        │  │
│  │ Edad: 20             Teléfono: 999-123-456       │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Antecedentes Médicos                                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ □ Hipertensión    □ Diabetes    □ Asma           │  │
│  │ □ Cardiopatías    □ Otros:                       │  │
│  │ ┌──────────────────────────────────────────────┐ │  │
│  │ │                                              │ │  │
│  │ └──────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Alergias Conocidas                                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │ • Penicilina        • Lactosa                    │  │
│  │ • Gluten            • Otros: ___________         │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Medicamentos Actuales                                 │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Medicamento  | Dosis  | Frecuencia | Indicación  │  │
│  │ ────────────────────────────────────────────────│  │
│  │ Ibuprofeno   | 400mg  | Cada 8h    | Dolor      │  │
│  │              |        |            |             │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Última Consulta: 15/05/2026                           │
│  Próxima Consulta: 29/05/2026                          │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │ NOTAS:                                           │  │
│  │ ┌──────────────────────────────────────────────┐ │  │
│  │ │ Paciente en buen estado general. Continuar  │ │  │
│  │ │ con medicación prescrita. Próximo control   │ │  │
│  │ │ en 2 semanas.                               │ │  │
│  │ └──────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  ┌────────┐      ┌────────┐      ┌────────┐           │
│  │ EDITAR │      │ GUARDAR│      │ VOLVER │           │
│  └────────┘      └────────┘      └────────┘           │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 🧠 Pantalla 5: FICHA PSICOLÓGICA

```
┌────────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ                           👤    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  🧠 FICHA PSICOLÓGICA - Juan Pérez                     │
│                                                        │
│  Datos del Estudiante                                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Nombre: Juan Pérez García                        │  │
│  │ ID: 12345         Semestre: III                  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Evaluaciones Psicológicas                             │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Fecha: 10/05/2026                               │  │
│  │ Psicólogo: Dra. María López                      │  │
│  │                                                   │  │
│  │ Diagnóstico:                                     │  │
│  │ ┌──────────────────────────────────────────────┐ │  │
│  │ │ Ansiedad moderada relacionada con exámenes  │ │  │
│  │ └──────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Plan de Intervención                                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ ✓ Sesiones semanales de terapia cognitivo-      │  │
│  │   conductual                                     │  │
│  │ ✓ Técnicas de relajación y meditación           │  │
│  │ ✓ Manejo del estrés académico                   │  │
│  │ ✓ Seguimiento: Próxima sesión 28/05/2026       │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Historial de Sesiones                                 │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 10/05/2026 - Evaluación Inicial - Dra. López    │  │
│  │ 17/05/2026 - Sesión 1 (Seguimiento) - Dra López │  │
│  │ 24/05/2026 - Sesión 2 (Prevista)                │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Observaciones del Psicólogo                           │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Paciente muestra mejora en técnicas de          │  │
│  │ relajación. Recomienda continuar con sesiones.  │  │
│  │ Apoya positivamente el tratamiento.             │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  ┌────────────┐      ┌────────┐      ┌────────┐       │
│  │ AGREGAR    │      │ EDITAR │      │ VOLVER │       │
│  │ SESIÓN     │      └────────┘      └────────┘       │
│  └────────────┘                                        │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 📅 Pantalla 6: ATENCIONES DIARIAS

```
┌────────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ                           👤    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  📅 ATENCIONES DIARIAS                                 │
│                                                        │
│  ┌─────────────────┐  ┌─────────────────┐             │
│  │ < Mayo 2026   > │  │ Filtrar por:    │             │
│  │                 │  │ ○ Todas         │             │
│  │ Do Lu Ma Mi Ju  │  │ ○ Médica        │             │
│  │ Vi Sa            │  │ ○ Psicológica   │             │
│  │    1  2  3  4 5 │  └─────────────────┘             │
│  │  6  7  8  9 10  │                                   │
│  │ 11 12 13 14 15  │  Hoy: 21/05/2026                 │
│  │ 16 17 18 19 20  │                                   │
│  │ 21 22 23 24 25  │  ┌──────────────────────────────┐ │
│  │ 26 27 28 29 30  │  │ ATENCIONES HOY               │ │
│  │ 31              │  │                              │ │
│  └─────────────────┘  │ 10:00 - MÉDICA               │ │
│                       │ Juan Pérez - Chequeo general │ │
│                       │ Dr. Carlos Ruiz              │ │
│                       │                              │ │
│                       │ 14:30 - PSICOLÓGICA          │ │
│                       │ María García - Seguimiento   │ │
│                       │ Dra. María López             │ │
│                       │                              │ │
│                       │ ┌──────────────┐             │ │
│                       │ │ NUEVA ATENCIÓN│             │ │
│                       │ └──────────────┘             │ │
│                       └──────────────────────────────┘ │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 📊 Pantalla 7: HISTORIAL DE ATENCIÓN

```
┌────────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ                           👤    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  📊 HISTORIAL DE ATENCIÓN - Juan Pérez                 │
│                                                        │
│  Búsqueda Avanzada                                     │
│  ┌───────────────────┬───────────────────────────────┐ │
│  │ Desde: 01/01/2026 │ Hasta: 21/05/2026            │ │
│  │ Tipo: ○ Todas ○ Médica ○ Psicológica            │ │
│  │ Buscar... ┌──────────────────────┐ [BUSCAR]     │ │
│  │           │                      │              │ │
│  │           └──────────────────────┘              │ │
│  └───────────────────┬───────────────────────────────┘ │
│                      │                                  │
│  Total: 24 atenciones registradas                       │
│                                                        │
│  ┌────────────────────────────────────────────────────┐ │
│  │ FECHA       TIPO        PROFESIONAL  NOTAS         │ │
│  │ ────────────────────────────────────────────────── │ │
│  │ 21/05/2026  Médica      Dr. Carlos  Chequeo gral  │ │
│  │             10:00 - 10:30                         │ │
│  │                                                   │ │
│  │ 19/05/2026  Psicológica Dra. María  Seguimiento   │ │
│  │             14:00 - 14:45                         │ │
│  │                                                   │ │
│  │ 15/05/2026  Médica      Dr. Carlos  Presión alta  │ │
│  │             09:30 - 10:00                         │ │
│  │                                                   │ │
│  │ 12/05/2026  Ambas       Dr. Carlos  Evaluación    │ │
│  │ Psicológica Dra. María  completa                  │ │
│  │             15:00 - 16:30                         │ │
│  │                                                   │ │
│  │ [Ver más...]                                      │ │
│  └────────────────────────────────────────────────────┘ │
│                                                        │
│  ┌──────────────┐  ┌──────────────┐                   │
│  │ EXPORTAR PDF │  │ VOLVER       │                   │
│  └──────────────┘  └──────────────┘                   │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 👥 Pantalla 8: ADMINISTRACIÓN DE USUARIOS (Solo Admin)

```
┌────────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ                           👤    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  👥 ADMINISTRACIÓN DE USUARIOS                         │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │ BUSCAR:          [_________________]  [BUSCAR]   │  │
│  │ FILTRAR POR ROL: ◉ Todos ○ Admin ○ Usuario     │  │
│  │ ESTADO: ◉ Activos ○ Inactivos ○ Todos           │  │
│  │ [+ NUEVO USUARIO]                                │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Total: 45 usuarios (40 Activos | 5 Inactivos)        │
│                                                        │
│  ┌────────────────────────────────────────────────────┐ │
│  │ NOMBRE         EMAIL          ROL      ESTADO   ⚙️ │
│  │ ────────────────────────────────────────────────── │ │
│  │ Juan Pérez     juan@ceturgh   Usuario  Activo   [•]│ │
│  │ María García   maria@ceturgh  Usuario  Activo   [•]│ │
│  │ Carlos Ruiz    carlos@ceturgh Admin    Activo   [•]│ │
│  │ Ana López      ana@ceturgh    Usuario  Activo   [•]│ │
│  │ Pedro Martín   pedro@ceturgh  Usuario  Inactivo [•]│ │
│  │                                                    │ │
│  │ [Mostrar más...]                                   │ │
│  └────────────────────────────────────────────────────┘ │
│                                                        │
│  Menú Contextual (al hacer clic en ⚙️):               │
│  ┌────────────────────────────┐                       │
│  │ ✏️  Editar Usuario           │                       │
│  │ 🔄 Cambiar Rol             │                       │
│  │ 🔐 Resetear Contraseña      │                       │
│  │ ⛔ Desactivar/Activar       │                       │
│  │ 🗑️  Eliminar                │                       │
│  │ 📜 Ver Log de Acciones      │                       │
│  └────────────────────────────┘                       │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## ➕ Pantalla 9: CREAR/EDITAR USUARIO (Admin)

```
┌────────────────────────────────────────────────────────┐
│ 🏥 TÓPICO CETURGH PERÚ                           👤    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ➕ NUEVO USUARIO                                      │
│                                                        │
│  Nombre Completo: *                                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │                                                  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Email: *                                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │                                                  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Teléfono:                                             │
│  ┌──────────────────────────────────────────────────┐  │
│  │                                                  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Sede: * ○ Piura  ○ Sullana                            │
│                                                        │
│  Carrera: *                                            │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Selecciona una carrera...              ▼        │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Rol: * ◉ Usuario Normal  ○ Administrador             │
│                                                        │
│  Estado: ◉ Activo  ○ Inactivo                          │
│                                                        │
│  ⚠️ La contraseña temporal será enviada por email      │
│                                                        │
│  ┌────────────┐      ┌──────────┐      ┌────────────┐ │
│  │ CANCELAR   │      │ GUARDAR  │      │ ENVIAR SMS │ │
│  └────────────┘      └──────────┘      └────────────┘ │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 📱 Diseño Responsivo (Mobile)

```
Versión Desktop: 1920px
Versión Tablet: 768px - 1024px
Versión Mobile: < 768px

Navegación Mobile:
┌──────────────────────────┐
│ ☰ 🏥 TÓPICO              │
├──────────────────────────┤
│                          │
│  [Contenido adaptado]    │
│                          │
│  [Contenido adaptado]    │
│                          │
├──────────────────────────┤
│ 🏠 📋 👤 👥 ⚙️            │  (Menu inferior)
└──────────────────────────┘
```

---

## 🎨 Componentes Reutilizables

- **Botones**: Primarios, Secundarios, Destructivos
- **Formularios**: Inputs, Selects, Checkboxes, Radio Buttons
- **Cards**: Para mostrar información de manera organizada
- **Modales**: Para confirmaciones y formularios emergentes
- **Alerts**: Éxito, Error, Advertencia, Info
- **Tables**: Para listados de datos
- **Breadcrumbs**: Para navegación
- **Badges**: Para estados y etiquetas
- **Avatares**: Para perfil de usuarios

---

## 📋 Archivos Necesarios para Implementar

- `index.html` - Página de login
- `register.html` - Página de registro
- `dashboard.html` - Panel principal
- `ficha-medica.html` - Ficha médica
- `ficha-psicologica.html` - Ficha psicológica
- `atenciones-diarias.html` - Atenciones
- `historial.html` - Historial de atención
- `admin-usuarios.html` - Gestión de usuarios
- `perfil.html` - Perfil de usuario
- `css/styles.css` - Estilos principales
- `css/responsive.css` - Estilos responsivos
- `js/main.js` - Lógica principal
- `js/auth.js` - Autenticación
- `js/admin.js` - Lógica de administración

---

Todas estas pantallas están diseñadas con:
✅ Accesibilidad
✅ Navegación intuitiva
✅ Responsividad
✅ Seguridad
✅ Usabilidad
