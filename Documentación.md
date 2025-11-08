A continuación se encuentran la documentación de cada una de las APIs disponibles y utilizadas en el proyecto:
# Scoring - APIs del Backend
> **Servicio usado:** `src/services/scoring.service.js`  
> **Config por defecto:** `src/config/scoring.config.js`

---

## Calcular Score
### Llamado de API
**POST** `/api/score/compute`  
**Headers:** `Content-Type: application/json`

**Body (JSON) – validado por `validate(scoringInputSchema)`:** (ejemplo)
```json
{
  "ingresoMensual": 1200000,
  "cuotaEstimada": 150000,
  "mesesAntiguedadLaboral": 18,
  "deudasVigentes": 200000,
  "morosidad": false,
  "protestos": false,
  "edad": 29
}
```
Todos los campos deben ir en la raíz del body.
***
### Respuesta
**200 OK (JSON)**
```json
{
  "score": 79,
  "breakdown": {
    "capacidadPago": 28,
    "antiguedad": 16,
    "endeudamiento": 18,
    "historial": 10,
    "edad": 7
  },
  "usedConfig": {
    "totalMin": 1,
    "totalMax": 100,
    "weights": {
      "capacidadPago": 40,
      "antiguedad": 15,
      "endeudamiento": 20,
      "historial": 20,
      "edad": 5
    },
    "capacidadPago": { "ratioGood": 0.2, "ratioBad": 0.5 },
    "antiguedad": { "monthsFull": 24 },
    "endeudamiento": { "ratioGood": 0.2, "ratioBad": 1.0 },
    "historial": {
      "base": 20, "min": 0, "max": 20,
      "penalty": { "morosidad": 12, "protestos": 8 }
    },
    "edad": {
      "youngMin": 21, "idealMin": 25, "idealMax": 65,
      "ptsYoungBelow": 0, "ptsYoungBand": 2, "ptsIdeal": 5, "ptsSenior": 3
    }
  }
}
```
- `score`: entero dentro de [totalMin, totalMax] (por defecto 1..100).
- `breakdown`: puntaje por componente ya ponderado.
- `usedConfig`: config efectiva utilizada para ese cálculo (se eliminará en producción, utilizado para debug).
***
### Errores
- 400 / 422: body inválido o fuera de esquema.
- 500: error interno.
***
### Funcionamiento
Cuando llega la petición a `/api/score/compute`, primero pasa por el validador `validate(scoringInputSchema)`, que asegura que el cuerpo tenga la forma y los tipos esperados. Si la validación es correcta, el controlador `scoreController.compute` toma el cuerpo tal cual (`req.body`) como input y delega el trabajo en el servicio `computeScore`. El servicio arma la configuración efectiva combinando la configuración por defecto (`defaultConfig`) con cualquier override que exista en memoria (`runtimeOverride`); esas reglas determinan pesos, umbrales y tramos que guían el cálculo.

Con esa configuración, se computan cinco subpuntajes: capacidad de pago y endeudamiento se obtienen mapeando linealmente los ratios cuotaEstimada/ingresoMensual y deudasVigentes/ingresoMensual entre sus umbrales “bueno” (puntaje 1) y “malo” (puntaje 0); antiguedad normaliza los meses trabajados respecto de monthsFull hasta un máximo de 1; historial parte de un base, descuenta penalizaciones por morosidad y protestos, acota el resultado entre min y max y luego lo normaliza; y edad asigna puntos según el tramo (young, ideal, senior). Cada subpuntaje, ya acotado a [0,1], se multiplica por su peso correspondiente y se redondea.

Finalmente, el servicio suma los componentes, reescala la suma para que sea consistente con totalMax del modelo, limita el resultado al rango [totalMin, totalMax] y lo redondea. Devuelve un objeto con el score final, el breakdown por componente y la usedConfig aplicada. El controlador envía ese objeto como respuesta JSON.

# UserManagement
> **Servicio usado:** `src/services/userManagement.service.js`  

---
## Crear sesión de invitado
### Llamado de API
**POST** `/api/userManagement/guest-session`  
**Headers:** `Content-Type: application/json` 
**Credentials:** `include`
**Body (JSON):**(ejemplo)
```json
{
  "rut": "12345678-9",
  "correo": "example@mail.com",
  "telefono": "923458765"
}
```
***
### Respuesta
**200 OK (JSON)**
```json
{
  "sessionId": "eyJhbGciOiJIUzI1...YlUpgu4",
  "userType": "noCliente",
  "rut": "12345678-9",
  "correo": "example@mail.com",
  "telefono": "923458765"
}
```
- `sessionId`: token con valor aleatorio el cual sirve como ID.
- `userType`: String determinando que el usuario es un `noCliente`.
- `rut`, `correo`, `telefono`: Datos ingresados anteriormente en el body.
***
### Errores
- 500: Error interno.
***
### Funcionamiento
Cuando llega la petición a `/api/userManagement/guest-session` se comienza generando una ID de sesión para el invitado. Luego, se recogen los datos enviados en el body del request, se crea el **Payload**, el cual junta todos los datos (ID creada, tipo de usuario y datos personales del invitado) en un solo objeto de *JavaScript*. Se crea un token, el cual se firma con una clave secreta y se entrega la cookie al browser del usuario.

## Registrar usuario
### Llamado de API
**POST** `/api/userManagement/register`  
**Headers:** `Content-Type: application/json` 
**Body (JSON):**(ejemplo)
```json
{
  "rut": "12345678-9",
  "nombre": "Name Lastname",
  "correo": "example@mail.com",
  "telefono": "923450987",
  "contrasena": "password",
  "ocupacion": "programador",
  "ingresoLiquido": 1500000,
  "direccion": "Puente Alto"
}
```
***
### Respuesta
**201 CREATED (Cookie)**: Código de éxito al crear usuario.
***
### Errores
409: Datos duplicados
500: Error interno
***
### Funcionamiento
Cuando llega la petición a `/api/userManagement/register` se busca el rut y el correo proporcionados en el body del request en la base de datos, en caso de encontrarse se retorna un código de error 409. En caso contrario, se hashea la contraseña dada en el request y se insertan los datos personales del usuario en la base de datos.

## Inicio de sesión
### Llamado de API
**POST** `/api/userManagement/login`
**Headers:** `Content-Type: application/json`
**Body (JSON):** (ejemplo)
```json
{
    "rut": "12345678-9",
    "password": "password"
}
```
***
### Respuesta
**200 OK (JSON)**
```json
{
    "message": "Login exitoso",
    "name": "<nombre del usuario>",
    "user": "payload"
}
```
- `message`: Mensaje de éxito.
- `name`: Nombre del usuario que inicia sesión.
- `user`: Payload con los datos relevantes del usuario.

Además se retorna una Cookie al browser del cliente para mantener su sesión iniciada.
***
### Errores
- 401: Credenciales de inicio de sesión incorrectas.
- 500: Error interno.
### Funcionamiento
Al llegar una petición a `/api/userManagement/login`, se busca el rut de la request en la base de datos, si no se encuentra se retorna un código de error 401. En caso contrario, se compara la contraseña proporcionada con la contraseña ya registrada anteriormente en la base de datos, si coinciden se crea la Cookie de sesión y se retorna un json, en caso contrario se retorna un código de error 401.

## Cerrar sesión del usuario
### Llamado de API
**POST** `/api/userManagement/logout`
**Headers:** `Content-Type: application/json`
**Body (JSON):** No se necesita Body.
***
### Respuesta
**200 OK (JSON)**
```json
{
    "message": "Sesión cerrada correctamente."
}
```
- `message`: Mensaje de éxito al cerrar sesión.
### Funcionamiento
Al ingresar el request en `/api/userManagement/logout`, se les establece tiempo de vida 0 a las Cookies `guest_session` y `token`, para que de esta manera estas dos Cookies expiren inmediatamente. Por último se retorna un código de éxito 200.

## Verificar sesión
### Llamado de API
**GET** `/api/userManagement/verify`
**credentials:** `include`
***
### Respuesta
**200 OK (JSON)**
Se retorna un JSON con los datos del usuario (el contenido del JSON variará dependiendo de si la verificación se realiza con un cliente o si se realiza con un no cliente).
***
### Errores
403: Acceso denegado por token invalido.
401: Acceso no autorizado por inexistencia de token.
***
### Funcionamiento
Cuando llega la request a `/api/userManagement/verify` se extrae el token del request y se verifica si dicho token pertenece a un cliente, si es asi, se define la variable del JSON de retorno "userType" como "cliente", en caso de no pertenecer a un cliente se realiza el mismo proceso pero para los no clientes. Por último, si no pertenece a ninguno de los dos posibles casos, se deniega el acceso.

# Simulador
> Servicio usado: `src/services/simulator.service.js`

---

## Calcular crédito
### Llamado de API
**POST** `/api/simulator/calculateCredit`
**Headers:** `Content-Type: application/json`
**Body (JSON):** (ejemplo)
```json
{
    "montoSimulacion": "<monto a simular>",
    "plazoCredito": "<cantidad de cuotas seleccionadas>",
    "seguroDeDegravamen": "true/false",
    "seguroDeCesantia": "true/false",
    "userType": "<cliente/noCliente>",
    "userID": "<IDGuestSession/rutCliente>"
}
```
***
### Respuesta
**200 OK (JSON)**
```json
{
    "cuotaMensual": "<monto de la cuota mensual>",
    "ctc": "<CTC calculado>",
    "tasaInteres": "<tasa de interes del crédito>",
    "cae": "<Crédito Anual Equivalente calculado>",
    "costoSeguros": "<Costo de seguros total calculado>"
}
```
***
### Errores
500: Error interno.
***
### Funcionamiento
Cuando llega la petición a `/api/simulator/calculateCredit`, se comienza calculando el costo total de los seguros, el principal total financiado y el monto de las cuotas mensuales. Una vez teniendo estos calculados se calcula el CTC, la tasa mensual real y el CAE. Luego se ingresan los datos de la request en la base de datos y finalmente se entregan los distintos parámetros del préstamo simulado.
## Historial de simulaciones
### Llamado de API
**GET** `/api/simulator/simulationHistory`
**credentials:** `include`
***
### Respuesta
**200 OK (JSON)**
Se retorna un JSON todos los campos registrados de las últimas 10 simulaciones realizadas.
### Errores
500: Error interno.
### Funcionamiento

Cuando llega la request a `/api/simulator/simulationHistory` se realiza una consulta a la base de datos en donde se solicitan todos los campos de los últimos 10 registros que correspondan al rut indicado (si es que en la request el `userType` es "cliente") o al Guest Session ID (si es que en la request el `userType` es "noCliente").

---
# Analizar sueldo líquido desde PDF (iaHelper)
### Llamado de API
**POST** `/api/pdfParser/`  
**Headers:** `Content-Type: multipart/form-data`  
**Body (form-data):**
- **pdfFile**: archivo **PDF** con la liquidación de sueldo (campo **file**).

**Ejemplo (cURL):**
```bash
curl -X POST http://localhost:5000/api/pdfParser/ \
  -H "Accept: application/json" \
  -F "pdfFile=@/ruta/a/liquidacion.pdf;type=application/pdf"
```
### Respuesta
**200 OK (JSON)**
```
{ "answer": "650000" }
```
- `answer` es un string con el sueldo líquido detectado sin puntos ni comas.
- Si el modelo no encuentra un monto válido, debería retornar "-1" como texto.

### Errores
**400 Bad Request**
```
{ "error": "Falta el archivo PDF." }
```
**500 Internal Server Error**
```
{ "error": "Error al analizar PDF." }
```
### Funcionamiento
Al recibir la petición, **Multer** procesa el formulario `multipart/form-data` y guarda temporalmente el archivo subido en la carpeta `src/uploads`. El controlador (`getSalaryPDF`) valida que exista `req.file`; si falta, responde con **400**. Si el archivo está presente, construye un prompt fijo en español, especializado en analizar liquidaciones de sueldo: le pide a la IA que lea el PDF y devuelva solo el sueldo líquido como un número (sin separadores) o -1 si no hay un monto válido.

Con ese prompt y el req (que contiene la ruta del PDF temporal), el controlador llama al servicio `iaCall`. Dentro del servicio, el archivo se convierte a una “parte generativa” (`fileToGenerativePart`) y se elimina inmediatamente del disco con `fs.unlinkSync` para no acumular archivos. Luego se arma el contenido para el modelo como una lista con el texto del prompt y el PDF, y se invoca a Gemini 2.5 Flash mediante `@google/genai (ai.models.generateContent({ model: "gemini-2.5-flash", contents: parts }))`. Si la llamada es exitosa, se extrae `response.text` (el texto devuelto por la IA) y se regresa al controlador. Si ocurre cualquier excepción, el servicio devuelve -1.

De vuelta en el controlador, si el servicio entregó -1, se responde con **500** y un mensaje de error; de lo contrario, se retorna **200** con {"answer": <texto devuelto por la IA>}. En condiciones normales, ese texto será el monto del sueldo líquido sin puntos ni comas, tal como lo exige el prompt.
