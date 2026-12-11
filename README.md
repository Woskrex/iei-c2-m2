# Módulo 2: Operativos de esterilización y chipeo (ES4)

Sistema municipal de tenencia responsable de mascotas, Antofagasta.
Sección IEI-C1.

El módulo permite gestionar operativos de esterilización y microchip, inscribir animales, administrar cupos, confirmar y cancelar inscripciones y registrar atenciones veterinarias.

## Enlaces

- Prototipo: https://iei-c2-m2.onrender.com
- Repositorio: https://github.com/Woskrex/iei-c2-m2
- Taiga: https://tree.taiga.io/project/yonah-ti3043-iei-c1-m2
- Video demostrativo: https://youtu.be/hfTltZhDYz0?si=gfH0jmGXdwDInPJz
- Diapositivas: Pendiente
- SHA del commit demostrado: 1cb34f6003e42f20a89189e6154aabee6caf4a92

## Tecnologías

- Node.js 20.19 o superior.
- Express.
- MongoDB Atlas.
- HTML, CSS y JavaScript.
- Render.
- Autenticación mediante el núcleo del docente.

## Instrucciones de ejecución

Clonar el repositorio e instalar las dependencias:

```bash
git clone https://github.com/Woskrex/iei-c2-m2.git
cd iei-c2-m2
npm install
```

Crear un archivo .env copiando .env.example y configurar las siguientes variables:

```env
PORT=3000
NUCLEO_URL=https://nucleo-tr.onrender.com
M1_URL=https://nucleo-tr.onrender.com
MONGODB_URI=<cadena de conexión propia>
```

Utilizar una base de datos de prueba independiente.

Cargar los datos iniciales:

```bash
node scripts/sembrar.js
```

Advertencia: este comando elimina los datos existentes de las colecciones del módulo.

Iniciar el servidor:

```bash
npm start
```

Abrir http://localhost:3000 en el navegador.

## Usuarios de prueba

Contraseña común: tenencia2026

| Perfil | RUT |
|---|---|
| Funcionario | 17777777-3 |
| Vecino | 11111111-1 |
| Veterinario | 15555555-6 |
| Comunitario | 13333333-9 |

## Historias de usuario

| ID | Historia | Responsable GitHub | Estado |
|---|---|---|---|
| HU-01 | Como funcionario quiero crear operativos para organizar las jornadas de esterilización y chipeo. | Nafe2001 | Funciona |
| HU-03 | Como vecino quiero consultar los operativos disponibles para encontrar una jornada adecuada para mi mascota. | Woskrex | Funciona |
| HU-04 | Como vecino quiero inscribir a mi animal para acceder a los servicios del operativo. | ProfeZ7z | Funciona |
| HU-06 | Como vecino quiero cancelar mi inscripción para liberar el cupo cuando no pueda asistir. | RodrigoZepeda2480 | Funciona |
| HU-08 | Como funcionario quiero confirmar inscripciones para organizar la asistencia al operativo. | RodrigoZepeda2480 | Funciona |
| HU-09 | Como veterinario quiero registrar la asistencia y el resultado de la atención para mantener un registro del procedimiento. | axelmtapia-cloud | Funciona |

Los estados corresponden al README de la ES3 y están sujetos a verificación final.

## Endpoints

| Método | Ruta | Historia |
|---|---|---|
| POST | /api/operativos/operativos | HU-01 |
| GET | /api/operativos/operativos | HU-03 |
| POST | /api/operativos/inscripciones | HU-04 |
| PATCH | /api/operativos/inscripciones/{id} | HU-06 y HU-08 |
| POST | /api/operativos/atenciones | HU-09 |

## Seguridad

- Autenticación mediante token.
- Control de acceso según el perfil del usuario.
- Validación de datos de entrada.
- Control de propiedad de las inscripciones.
- Validación de las transiciones de estado.
- Variables de entorno para proteger las credenciales.
