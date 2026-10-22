# Especificacion de Rutas y Endpoints

## 1. Inventario de Endpoints

El sistema expone dos rutas publicas orientadas al cliente final. Ambas operan bajo protocolo seguro `HTTPS` y estan disenadas para aceptar peticiones originadas por lectores de codigos QR y navegadores web.

```
/
├── / (Raiz) y /go          -> Enrutamiento Edge Declarativo (vercel.json)
└── /api                    -> Ejecucion Serverless Handler (api/index.js)
```

---

## 2. Endpoints: `/` y `/go` (Redireccion Perimetral Edge)

Puntos de entrada rapidos gestionados por el motor de enrutamiento perimetral de Vercel.

### Ficha Tecnica

| Parametro | Detalle |
|---|---|
| Rutas | `/` (Raiz) y `/go` |
| Metodos Permitidos | `GET`, `HEAD` |
| Autenticacion | Ninguna (Publico) |
| Mecanismo de Resolucion | Vercel Edge Proxy |
| Codigo de Respuesta HTTP | `307 Temporary Redirect` |
| Archivo de Definicion | `vercel.json` |

### Parametros de Entrada
* **Query Params:** No requeridos. Cualquier parametro de consulta anadido al final de la URL se descarta o pasa segun la regla estandar de Vercel.
* **Payload:** Vacio (metodos de lectura).

### Cabeceras de Respuesta Significativas

```http
HTTP/1.1 307 Temporary Redirect
Location: https://terradivice.com
Server: Vercel
X-Vercel-Cache: BYPASS
```

---

## 3. Endpoint: `/api` (Handler Serverless Programatico)

Punto de entrada dinamico gobernado por el codigo fuente de Node.js. Provee control explicito sobre las cabeceras de cache enviadas al cliente.

### Ficha Tecnica

| Parametro | Detalle |
|---|---|
| Ruta | `/api` |
| Metodos Permitidos | `GET`, `HEAD` (Acepta cualquier metodo HTTP estandar) |
| Autenticacion | Ninguna (Publico) |
| Mecanismo de Resolucion | Vercel Serverless Function |
| Codigo de Respuesta HTTP | `302 Found` |
| Archivo de Definicion | `api/index.js` |

### Cabeceras de Solicitud Aceptadas
Acepta cualquier cabecera estandar de navegacion web enviada por agentes de usuario moviles (`User-Agent`, `Accept`, `Accept-Language`, `Host`).

### Cabeceras de Respuesta Generadas

| Cabecera | Valor | Proposito |
|---|---|---|
| `Location` | `https://terradivice.com` | Especifica la URI absoluta hacia donde debe desplazarse el cliente. |
| `Cache-Control` | `no-cache, s-maxage=0` | Instruye a navegadores y proxies a no almacenar la respuesta de redireccion sin revalidacion previa. |
| `Content-Type` | `text/plain; charset=utf-8` | Formato basico generado por la implementacion interna de redireccion. |

### Ejemplo de Respuesta HTTP Completa

```http
HTTP/1.1 302 Found
Date: Mon, 09 Feb 2026 20:21:40 GMT
Content-Type: text/plain; charset=utf-8
Location: https://terradivice.com
Cache-Control: no-cache, s-maxage=0
Connection: keep-alive
Server: Vercel
```

---

## 4. Matriz de Errores y Comportamientos Anomalos

| Escenario | Causa Probable | Codigo HTTP Resultante | Mitigacion Tecnica |
|---|---|---|---|
| Destino final inaccesible | Caida del servidor externo en `terradivice.com` | El redirect devuelve `302`/`307`, pero el navegador muestra error de conexion en el destino. | Monitorear el tiempo de actividad del dominio de destino de forma externa. |
| URL malformada | Error tipografico en `DESTINO_DINAMICO` (ej. falta de protocolo `https://`) | `302` relativo o fallo en navegador | Validar la sintaxis de la URL antes de desplegar a produccion. |
| Ruta no existente (ej. `/test`) | Peticion a un path no definido en `vercel.json` ni en `api/` | `404 Not Found` | Configurar reglas de reescritura de reserva (fallback rewrites) si se requiere abarcar cualquier subruta. |
