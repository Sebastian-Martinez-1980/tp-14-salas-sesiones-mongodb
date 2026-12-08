# Trabajo práctico 14 - Reservas con autenticación y sesiones

Aplicación web y API REST para administrar reservas de salas. El proyecto continúa el Trabajo Práctico 13 e incorpora registro de usuarios, autenticación, inicio y cierre de sesión, persistencia de sesiones en MongoDB y protección de las operaciones de escritura.

## 1. Tecnologías utilizadas

- **Node.js** (versión `20.19.0` o superior).
- **Express 5** para el servidor web y la API.
- **EJS** y `express-ejs-layouts` para las vistas.
- **MongoDB Atlas** y **Mongoose** para la persistencia.
- **bcryptjs 3.0.3** para generar y comprobar hashes de contraseñas.
- **express-session 1.18.2** para administrar sesiones.
- **connect-mongo 5.1.0** para guardar las sesiones en MongoDB.
- **Morgan** para registrar las solicitudes HTTP.
- **ESLint** y **Prettier** para revisar el código y su formato.

## 2. Funcionalidades

### Reservas de salas

- Listar reservas y consultar el detalle de una reserva.
- Crear, editar y eliminar reservas.
- Modificar parcialmente el estado de una reserva.
- Buscar por fragmento del nombre del estudiante.
- Filtrar por sala, ordenar por estudiante o cantidad de personas y paginar resultados.
- Validar los datos antes de guardarlos.

Los campos de una reserva son: `estudiante`, `email`, `sala`, `fecha`, `turno`, `personas` y `estado`.

Valores admitidos en el proyecto:

- Salas: `Sala Norte`, `Sala Sur`, `Sala Multimedia`.
- Turnos: `Mañana`, `Tarde`, `Noche`.
- Estados: `Pendiente`, `Confirmada`, `Rechazada`.
- Cantidad de personas: número entero entre 1 y 6.

Al crear una reserva, el middleware asigna el estado inicial `Pendiente`.

### Usuarios y autenticación

- Registro de cuentas con email único.
- Normalización del email (eliminación de espacios externos y conversión a minúsculas).
- Contraseña de al menos 12 caracteres y con un máximo de 72 bytes.
- Almacenamiento de la contraseña como hash con `bcryptjs`; nunca se guarda la contraseña en texto plano.
- Inicio de sesión mediante comparación con `bcrypt.compare`.
- Cierre de la sesión actual.
- La respuesta pública del usuario contiene solamente `id` y `email`.
- El registro no inicia sesión automáticamente.

### Sesiones y protección

- Cookie de sesión `reservas.sid`.
- Sesiones persistidas en la colección `sesiones` de MongoDB, usando la conexión de Mongoose ya establecida.
- Cookie `HttpOnly`, `SameSite=Lax` y duración de una hora.
- La opción `Secure` se activa cuando `NODE_ENV=production`.
- La sesión se regenera al iniciar sesión y se guarda antes de responder.
- Las consultas de reservas permanecen públicas.
- Las operaciones de escritura requieren una sesión autenticada.

## 3. Requisitos previos

Antes de ejecutar el proyecto, instalar:

1. Node.js `20.19.0` o superior y npm.
2. Una cuenta de MongoDB Atlas con un clúster disponible.
3. Acceso de red configurado en Atlas para la dirección IP desde la que se ejecuta el proyecto.

## 4. Instalación

Clonar el repositorio o abrir la carpeta del proyecto en Visual Studio Code. Desde una terminal, ubicarse en la carpeta `tp-14-salas-sesiones-mongodb` y ejecutar:

```bash
npm ci
```

El comando instala las dependencias declaradas en `package-lock.json`.

## 5. Configuración del entorno

Crear un archivo `.env` en la raíz del proyecto tomando como referencia `.env.example`.

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u14?retryWrites=true&w=majority
SESSION_SECRET=
```

Completar los valores de acuerdo con la configuración propia:

- `PORT`: puerto local del servidor. El valor utilizado por defecto en este trabajo es `3000`.
- `NODE_ENV`: utilizar `development` para las pruebas locales con HTTP.
- `MONGODB_URI`: cadena de conexión de MongoDB Atlas. La base de datos de esta unidad es `reservas_salas_u14`.
- `SESSION_SECRET`: secreto aleatorio de al menos 32 caracteres, estable entre reinicios.

### Generar SESSION_SECRET

Se puede generar un secreto aleatorio desde la terminal con Node.js:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copiar el resultado en `SESSION_SECRET` dentro del archivo `.env`. No compartirlo ni subirlo al repositorio.

**Importante:** mantener `.env` como archivo privado. No publicar la URI de MongoDB, contraseñas, secretos de sesión, cookies ni hashes. El repositorio debe incluir `.env.example`, nunca las credenciales reales.

### Preparación de MongoDB Atlas

1. Verificar que el clúster de Atlas esté activo.
2. Comprobar que el usuario de base de datos tenga permisos para acceder a la base.
3. Autorizar la dirección IP desde la sección de acceso de red de Atlas.
4. Copiar la URI de conexión y colocarla en `MONGODB_URI`, usando la base `reservas_salas_u14`.
5. No borrar ni reutilizar la base de datos de la Unidad 13: esta unidad utiliza una base independiente.

La aplicación conecta Mongoose antes de iniciar el servidor y prepara el índice del modelo `Usuario` mediante `Usuario.init()`.

## 6. Ejecución

Para iniciar la aplicación:

```bash
npm start
```

El script de inicio carga las variables desde `.env` y ejecuta `src/index.js`. Si la conexión se establece correctamente, la terminal informa que la aplicación está disponible en:

```text
http://localhost:3000
```

Si se modificó `PORT`, utilizar el puerto configurado.

Para detener el servidor, presionar `Ctrl + C`.

### Comprobación de conexión

El proyecto incluye un script de comprobación de conexión:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

Si no se logra conectar, revisar `MONGODB_URI`, usuario y contraseña de Atlas, acceso de red, conexión a Internet y que el archivo `.env` esté en la raíz del proyecto.

## 7. Estructura del proyecto

```text
tp-14-salas-sesiones-mongodb/
├── datos/
│   └── reservas.json
├── public/
│   ├── css/
│   │   └── estilos.css
│   ├── img/
│   └── js/
│       └── app.js
├── scripts/
│   ├── comprobar-conexion.js
│   ├── crear-reserva.js
│   ├── listar-reservas.js
│   └── validar-reserva.js
├── src/
│   ├── config/
│   │   ├── base-datos.js
│   │   ├── entorno.js
│   │   └── sesion.js
│   ├── controladores/
│   │   ├── auth.js
│   │   └── reservas.js
│   ├── middleware/
│   │   ├── autenticacion.js
│   │   ├── cambios-reservas.js
│   │   ├── errores.js
│   │   ├── reservas.js
│   │   └── solicitudes.js
│   ├── modelos/
│   │   ├── reserva.js
│   │   └── usuario.js
│   ├── rutas/
│   │   ├── auth.js
│   │   ├── reservas-api.js
│   │   └── reservas.js
│   ├── servicios/
│   │   ├── criterios-reservas.js
│   │   ├── reservas-mongo.js
│   │   ├── reservas.js
│   │   └── usuarios.js
│   ├── app.js
│   ├── archivos.js
│   └── index.js
├── views/
│   ├── auth/
│   │   ├── login.ejs
│   │   ├── registrado.ejs
│   │   └── registro.ejs
│   ├── layouts/
│   │   └── main.ejs
│   ├── partials/
│   │   ├── encabezado.ejs
│   │   └── pie.ejs
│   ├── reservas/
│   │   ├── detalle.ejs
│   │   ├── editar.ejs
│   │   ├── eliminar.ejs
│   │   ├── estado.ejs
│   │   ├── lista.ejs
│   │   └── nueva.ejs
│   ├── inicio.ejs
│   └── no-encontrado.ejs
├── .env.example
├── eslint.config.js
├── package.json
├── package-lock.json
└── README.md
```

### Responsabilidad de las carpetas principales

- `src/config/`: conexión con MongoDB y configuración de sesiones.
- `src/modelos/`: esquemas Mongoose de reservas y usuarios.
- `src/servicios/`: reglas de acceso y operaciones sobre reservas y usuarios.
- `src/controladores/`: coordinación entre solicitudes, servicios y respuestas.
- `src/rutas/`: definición de rutas web y API.
- `src/middleware/`: validación de datos, autenticación, manejo de errores y solicitudes.
- `views/`: páginas EJS para la aplicación web.
- `public/`: archivos estáticos, estilos y JavaScript del navegador.
- `scripts/`: utilidades de comprobación y trabajo con reservas.

## 8. Rutas de la aplicación web

La aplicación web se abre desde `http://localhost:3000`.

| Método | Ruta | Acceso | Función |
|---|---|---|---|
| GET | `/` | Público | Página de inicio. |
| GET | `/estado` | Público | Estado del servicio. |
| GET | `/auth/registro` | Público | Formulario de registro. |
| POST | `/auth/registro` | Público | Crear una cuenta. |
| GET | `/auth/login` | Público | Formulario de inicio de sesión. |
| POST | `/auth/login` | Público | Iniciar sesión. |
| POST | `/auth/salir` | Autenticado | Cerrar la sesión actual. |
| GET | `/reservas` | Público | Listar, buscar, filtrar y paginar reservas. |
| GET | `/reservas/:id` | Público | Ver el detalle de una reserva. |
| GET | `/reservas/nueva` | Autenticado | Mostrar el formulario de alta. |
| POST | `/reservas` | Autenticado | Crear una reserva. |
| GET | `/reservas/:id/editar` | Autenticado | Mostrar el formulario de edición. |
| POST | `/reservas/:id/editar` | Autenticado | Guardar la edición. |
| GET | `/reservas/:id/estado` | Autenticado | Mostrar el formulario de cambio de estado. |
| POST | `/reservas/:id/estado` | Autenticado | Actualizar el estado. |
| GET | `/reservas/:id/eliminar` | Autenticado | Mostrar la confirmación de eliminación. |
| POST | `/reservas/:id/eliminar` | Autenticado | Eliminar con confirmación. |

Si una persona no autenticada intenta acceder a un formulario o enviar una operación de escritura desde la web, la aplicación responde con una redirección HTTP `303` a `/auth/login`. Luego de ingresar, debe volver a enviar el formulario; la aplicación no reenvía automáticamente la operación pendiente.

## 9. Rutas de la API REST

Todas las rutas de la API utilizan el prefijo `http://localhost:3000/api`.

### Autenticación

| Método | Ruta | Acceso | Respuesta esperada |
|---|---|---|---|
| POST | `/auth/registro` | Público | `201` y datos públicos del usuario. |
| POST | `/auth/login` | Público | `200` y datos públicos del usuario; establece la cookie de sesión. |
| GET | `/auth/sesion` | Con sesión | `200` con usuario; `401` si no hay sesión. |
| POST | `/auth/salir` | Con sesión | `204` sin cuerpo y eliminación de la cookie. |

Ejemplo de cuerpo JSON para registro e inicio de sesión:

```json
{
  "email": "estudiante@example.com",
  "clave": "Aula-14-clave-demo"
}
```

La clave del ejemplo es ficticia y sirve solamente para las pruebas. No utilizar contraseñas reales en capturas ni exportaciones de Postman.

### Reservas

| Método | Ruta | Acceso | Función |
|---|---|---|---|
| GET | `/reservas` | Público | Listar reservas; admite `sala` y `orden`. |
| GET | `/reservas/consultar` | Público | Buscar, filtrar, ordenar y paginar resultados. |
| GET | `/reservas/:id` | Público | Consultar una reserva por identificador. |
| POST | `/reservas` | Con sesión | Crear una reserva. |
| PUT | `/reservas/:id` | Con sesión | Reemplazar los datos editables de una reserva. |
| PATCH | `/reservas/:id` | Con sesión | Actualizar parcialmente `personas` o `estado`. |
| DELETE | `/reservas/:id` | Con sesión | Eliminar una reserva. |

Para la búsqueda y paginación se admiten los parámetros `q`, `sala`, `orden`, `pagina` y `limite`. Los valores permitidos para `orden` son `estudiante`, `personas-asc` y `personas-desc`.

**Nota sobre la ruta de consulta:** en el código entregado, la ruta implementada es `/api/reservas/consultar` (plural verbal), tal como figura en `src/rutas/reservas-api.js`. El enunciado PDF de la Unidad 14 menciona `/api/reservas/consulta`. Este README documenta la ruta que efectivamente está definida en el proyecto; si la cátedra exige literalmente la ruta del enunciado, habrá que ajustar el router y actualizar esta documentación.

Ejemplo:

```text
GET http://localhost:3000/api/reservas/consultar?q=ana&sala=Sala%20Norte&orden=personas-asc&pagina=1&limite=2
```

Ejemplo de cuerpo JSON para crear o reemplazar una reserva:

```json
{
  "estudiante": "Ana Pérez",
  "email": "ana@example.com",
  "sala": "Sala Norte",
  "fecha": "2026-12-15",
  "turno": "Mañana",
  "personas": 3,
  "estado": "Pendiente"
}
```

Para `PATCH`, enviar únicamente el campo que se desea modificar, por ejemplo:

```json
{
  "estado": "Confirmada"
}
```

Las rutas de consulta son públicas. Las operaciones `POST`, `PUT`, `PATCH` y `DELETE` requieren la cookie de sesión obtenida al iniciar sesión. Sin cookie válida, la API responde `401` en formato JSON.

## 10. Pruebas con Postman

Crear una colección llamada **TP 14 - Reservas con sesiones**. Utilizar `http://localhost:3000` como dirección base. En las solicitudes de autenticación, seleccionar `Body > raw > JSON`. No utilizar Bearer Token: la autenticación de este trabajo se realiza mediante la cookie de sesión.

1. **Registrar una cuenta:** enviar `POST /api/auth/registro` con el JSON de ejemplo. Resultado esperado: `201`. Repetir el registro con el mismo email: resultado esperado `409`.
2. **Iniciar sesión:** enviar `POST /api/auth/login` con el mismo email y clave. Resultado esperado: `200` y recepción de la cookie `reservas.sid`.
3. **Consultar la sesión:** enviar `GET /api/auth/sesion`. Resultado esperado: `200` con `id` y `email`. No deben aparecer `clave` ni `claveHash`.
4. **Crear una reserva:** enviar `POST /api/reservas` con un cuerpo válido. Resultado esperado: `201`. Guardar el identificador devuelto.
5. **Consultar y modificar:** usar `GET /api/reservas/:id`, realizar una modificación permitida con `PUT` o `PATCH` y verificar el resultado con otra consulta.
6. **Probar la protección:** cerrar sesión con `POST /api/auth/salir`. Resultado esperado: `204`. Luego, `GET /api/auth/sesion` debe responder `401`. Intentar `POST`, `PUT`, `PATCH` y `DELETE` sin cookie: cada operación debe responder `401` y no modificar los datos.
7. **Volver a ingresar:** repetir el login y comprobar que se puede operar nuevamente. Probar también datos inválidos (`400`) y un identificador con formato válido que no exista (`404`).

Postman y el navegador administran sus propias cookies. Iniciar sesión en uno no significa que el otro tenga una sesión iniciada. Verificar que Postman conserve y envíe la cookie `reservas.sid` entre solicitudes.

## 11. Pruebas desde el navegador

1. Abrir `http://localhost:3000/auth/registro` y registrar una cuenta ficticia.
2. Comprobar que se muestre la confirmación y que el registro no inicie sesión automáticamente.
3. Ingresar desde `http://localhost:3000/auth/login`.
4. Verificar que el encabezado muestre el email y las acciones disponibles para una sesión autenticada.
5. Crear una reserva, editarla, cambiar su estado y consultar el detalle.
6. Comprobar que las mismas modificaciones se reflejen en la API.
7. Probar el acceso sin sesión a los formularios de escritura. Debe producirse una redirección `303` al login y no debe modificarse ninguna reserva.
8. Eliminar una reserva de prueba utilizando el formulario de confirmación.
9. Cerrar sesión y comprobar que desaparezcan las acciones protegidas.
10. Reiniciar Node.js manteniendo el mismo `SESSION_SECRET` y la misma base de datos. Una sesión no vencida debe continuar vigente; después del logout, la sesión debe quedar invalidada.

Para observar el código `303` original en Postman, desactivar temporalmente el seguimiento automático de redirecciones.

## 12. Matriz de comprobaciones

Completar esta tabla con los resultados efectivamente obtenidos al ejecutar las pruebas. No registrar como comprobada una operación que todavía no se haya probado.

| Comprobación | Resultado esperado | Resultado observado |
|---|---|---|
| Conexión con MongoDB Atlas | Conexión establecida. | Completar luego de ejecutar. |
| Registro de usuario | `201`; devuelve solamente `id` y `email`. | Completar luego de probar. |
| Registro con email duplicado | `409`. | Completar luego de probar. |
| Login correcto | `200`; se establece `reservas.sid`. | Completar luego de probar. |
| Consulta de sesión autenticada | `200` con usuario público. | Completar luego de probar. |
| Consulta de sesión sin autenticar | `401`. | Completar luego de probar. |
| Logout de API | `204`; cookie eliminada. | Completar luego de probar. |
| Escrituras de API sin sesión | `401`; no modifica reservas. | Completar luego de probar. |
| Formularios y escrituras web sin sesión | Redirección `303` al login. | Completar luego de probar. |
| Consultas públicas | Listado, filtros y detalle disponibles sin sesión. | Completar luego de probar. |
| Persistencia de sesión tras reinicio | La sesión vigente continúa disponible con el mismo secreto y base. | Completar luego de probar. |
| Validación de datos | `400` ante datos inválidos. | Completar luego de probar. |
| Identificador válido inexistente | `404`. | Completar luego de probar. |

## 13. Comprobaciones de código

El proyecto incorpora los siguientes scripts:

```bash
npm run check
```

Este comando ejecuta la comprobación de formato con Prettier y el análisis estático con ESLint.

También se pueden ejecutar por separado:

```bash
npm run format:check
npm run lint
```

Para aplicar el formato automáticamente:

```bash
npm run format
```

## 14. Conceptos de autenticación y sesiones

- **¿Qué se guarda en usuarios y en sesiones?** En la colección de usuarios se guarda el email y el hash de la contraseña. En la colección `sesiones` se almacena la información de la sesión del servidor, incluido el usuario público asociado.
- **¿Por qué no se comparan dos hashes nuevos?** Porque bcrypt genera hashes con salt; para verificar una contraseña se utiliza `bcrypt.compare` con la contraseña ingresada y el hash almacenado.
- **¿Qué envía la cookie?** El navegador envía el identificador de sesión en la cookie `reservas.sid`. El identificador permite al servidor recuperar la sesión guardada; no contiene la contraseña.
- **¿Por qué registrar no inicia sesión?** El registro crea la cuenta, pero el ingreso es una operación independiente que verifica las credenciales y genera una sesión nueva.
- **¿Qué se invalida al salir?** Se destruye la sesión actual almacenada en el servidor y se elimina la cookie del navegador. La cuenta de usuario permanece disponible para volver a iniciar sesión.

## 15. Seguridad y entrega

- No subir `.env`, secretos, URI con credenciales, contraseñas reales, cookies ni hashes.
- Mantener `.env.example` con valores de ejemplo y `SESSION_SECRET` vacío o como marcador.
- Utilizar datos ficticios en las pruebas y evidencias.
- No incluir `node_modules` en la entrega.
- Conservar `package.json` y `package-lock.json`.
- Entregar el enlace al repositorio GitHub con las fuentes, vistas, configuración de ejemplo y este README.

## 16. Alcance de esta unidad

Este trabajo implementa registro, autenticación, sesiones persistidas y protección de escrituras para la aplicación web y la API. Las consultas de reservas continúan siendo públicas. No se implementan roles, permisos por propiedad de los recursos, JWT, recuperación de contraseña ni cierre de todas las sesiones de una cuenta. La protección CSRF y los límites de intentos corresponden a la unidad siguiente.
