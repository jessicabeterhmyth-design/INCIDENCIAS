# Guía de Desarrollo - Tópico Ceturgh Perú

## 🎯 Objetivos del Proyecto

Crear un sistema web integral para la gestión de atención médica y psicológica de estudiantes en Ceturgh Perú con interfaces amigables y seguridad de datos garantizada.

## 📋 Módulos a Desarrollar

### Fase 1: Autenticación y Base (Semana 1-2)
- [x] Sistema de login/registro
- [x] Validación de roles
- [x] JWT authentication
- [x] Base de datos configurada

### Fase 2: Fichas Básicas (Semana 3-4)
- [ ] Módulo de Ficha Médica
- [ ] Módulo de Ficha Psicológica
- [ ] CRUD completo

### Fase 3: Atenciones y Historial (Semana 5-6)
- [ ] Registro de atenciones diarias
- [ ] Visualización de historial
- [ ] Filtros y búsqueda

### Fase 4: Administración (Semana 7)
- [ ] Módulo de gestión de usuarios
- [ ] Asignación de roles
- [ ] Logging de acciones

### Fase 5: Optimización (Semana 8)
- [ ] Testing
- [ ] Optimización de rendimiento
- [ ] Deploy

## 🛠️ Stack Tecnológico Recomendado

### Backend
```
- Runtime: Node.js 16+
- Framework: Express.js
- Database: MongoDB
- Auth: JWT + bcryptjs
- Validation: express-validator
- File Upload: Multer
```

### Frontend
```
- Framework: React 18+
- Routing: React Router v6
- HTTP Client: Axios
- State: Context API o Redux
- Styling: Tailwind CSS o Bootstrap
- UI Components: Material-UI (opcional)
```

## 📁 Estructura de Directorios Recomendada

```
backend/
├── config/
│   └── database.js
├── models/
│   ├── User.js
│   ├── FichaMedica.js
│   ├── FichaPsicologica.js
│   └── Atencion.js
├── controllers/
│   ├── authController.js
│   ├── userController.js
│   ├── fichaMedicaController.js
│   ├── fichaPsicologicaController.js
│   └── atencionController.js
├── routes/
│   ├── auth.js
│   ├── users.js
│   ├── fichas-medicas.js
│   ├── fichas-psicologicas.js
│   └── atenciones.js
├── middleware/
│   ├── auth.js
│   ├── validation.js
│   └── errorHandler.js
├── utils/
│   ├── jwt.js
│   └── logger.js
└── server.js

frontend/
├── src/
│   ├── components/
│   │   ├── Auth/
│   │   │   ├── Login.js
│   │   │   └── Register.js
│   │   ├── Dashboard/
│   │   ├── FichaMedica/
│   │   ├── FichaPsicologica/
│   │   ├── Atenciones/
│   │   ├── Historial/
│   │   ├── Admin/
│   │   └── Common/
│   ├── pages/
│   ├── services/
│   │   └── api.js
│   ├── context/
│   │   └── AuthContext.js
│   ├── styles/
│   └── App.js
└── public/
    └── index.html
```

## 🚀 Pasos para Iniciar el Desarrollo

### 1. Setup Inicial

```bash
# Clonar repositorio
git clone https://github.com/jessicabeterhmyth-design/INCIDENCIAS.git
cd INCIDENCIAS

# Instalar dependencias
npm install

# Crear archivo .env
cp .env.example .env
# Editar .env con tus credenciales
```

### 2. Configurar Base de Datos

```bash
# MongoDB debe estar ejecutándose
mongod

# En otra terminal, crear base de datos
mongo
> use topico-ceturgh
```

### 3. Iniciar Servidor

```bash
npm run dev
```

### 4. En otra terminal, iniciar Frontend

```bash
npm run client
```

## 💻 Convenciones de Código

### Nombres de Variables
```javascript
// ✅ Bueno
const nombreUsuario = "Juan";
const esAdmin = true;
const obtenerUsuarios = () => {};

// ❌ Malo
const nombre_usuario = "Juan";
const user = true;
const get_users = () => {};
```

### Estructura de Componentes React
```javascript
// Estructura básica recomendada
import React, { useState, useEffect } from 'react';

const MiComponente = ({ prop1, prop2 }) => {
  const [estado, setEstado] = useState(null);

  useEffect(() => {
    // Lógica de efectos
  }, []);

  const manejarAccion = () => {
    // Lógica
  };

  return (
    <div>
      {/* JSX */}
    </div>
  );
};

export default MiComponente;
```

### Estructura de Controladores Express
```javascript
// Patrón recomendado
exports.miAccion = async (req, res) => {
  try {
    // Validar entrada
    // Procesar lógica
    // Enviar respuesta
    res.status(200).json({
      success: true,
      data: resultado
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
};
```

## 🧪 Testing

```bash
# Ejecutar tests
npm test

# Cobertura
npm run test:coverage

# Watch mode
npm run test:watch
```

### Ejemplo de Test
```javascript
describe('Auth Controller', () => {
  test('Debe registrar un usuario correctamente', async () => {
    const usuario = {
      nombre_completo: 'Juan Pérez',
      email: 'juan@test.com',
      password: 'password123'
    };
    
    const resultado = await registrarUsuario(usuario);
    expect(resultado.success).toBe(true);
  });
});
```

## 📝 Commits y Versionado

### Formato de Commits
```
feat: Agregar nueva funcionalidad
fix: Corregir bug
docs: Cambios en documentación
style: Cambios de formato/estilo
refactor: Refactorización de código
test: Agregar tests
chore: Cambios en build/dependencias
```

### Ejemplo
```bash
git commit -m "feat: Agregar módulo de ficha médica"
git commit -m "fix: Corregir validación de email"
```

## 🔍 Code Review Checklist

Antes de hacer merge a main:

- [ ] Código sigue convenciones del proyecto
- [ ] Tests pasan correctamente
- [ ] No hay errores de linting
- [ ] Documentación actualizada
- [ ] Sin código comentado o debug
- [ ] Variables bien nombradas
- [ ] Manejo de errores adecuado
- [ ] Validación de entrada
- [ ] Sin secrets hardcodeados

## 🐛 Debugging

### Backend
```javascript
// Usar logger en lugar de console.log
const logger = require('./utils/logger');
logger.info('Mensaje de info');
logger.error('Mensaje de error');
```

### Frontend
```javascript
// React DevTools
// Redux DevTools (si usa Redux)
// Network tab en DevTools para API calls
```

## 📚 Recursos Útiles

- [Express.js Docs](https://expressjs.com/)
- [MongoDB Docs](https://docs.mongodb.com/)
- [React Docs](https://react.dev/)
- [JWT.io](https://jwt.io/)
- [MDN Web Docs](https://developer.mozilla.org/)

## 🚨 Consideraciones de Seguridad

- ✅ Siempre encriptar contraseñas
- ✅ Validar y sanitizar entrada
- ✅ Usar HTTPS en producción
- ✅ Implementar rate limiting
- ✅ No almacenar datos sensibles en localStorage
- ✅ Usar variables de entorno
- ✅ CORS configurado correctamente
- ✅ SQL Injection prevention (si usa BD SQL)
- ✅ XSS prevention
- ✅ CSRF tokens

## 📞 Contacto y Soporte

- **Email**: jessica.beterhmyth@ceturghperu.edu.pe
- **Issues**: Crear issue en GitHub
- **Wiki**: Consultar documentación en GitHub

## 📊 Roadmap Futuro

- [ ] Aplicación móvil (React Native)
- [ ] Notificaciones por email/SMS
- [ ] Integración con Google Calendar
- [ ] Reportes avanzados
- [ ] Chat en tiempo real
- [ ] Multi-lenguaje
- [ ] Dark mode
- [ ] Backup automático

---

¡Listo para empezar! 🚀
