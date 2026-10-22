# Configuracion de Vercel (vercel.json)

## 1. Esquema y Estructura del Archivo

El archivo `vercel.json` define el comportamiento declarativo de la red de distribucion perimetral de Vercel antes de que las solicitudes alcancen la capa de computo de funciones.

Contenido del archivo:

```json
{
    "redirects": [
        {
            "source": "/",
            "destination": "https://terradivice.com",
            "permanent": false
        },
        {
            "source": "/go",
            "destination": "https://terradivice.com",
            "permanent": false
        }
    ]
}
```

---

## 2. Diccionario de Campos de la Matriz `redirects`

Cada elemento dentro de la lista `redirects` especifica una regla de reenvio procesada directamente por el Edge Network de Vercel.

| Propiedad | Tipo | Obligatorio | Descripcion Tecnica |
|---|---|---|---|
| `source` | String (Regex/Glob) | Si | Expresion de coincidencia contra la ruta relativa solicitada por el cliente. En este proyecto `/go` coincide de forma exacta con `https://<dominio>/go`. |
| `destination` | String (URI) | Si | URI de destino final (absoluta o relativa) hacia donde sera enviado el cliente en la cabecera `Location`. |
| `permanent` | Boolean | Si | Si se establece en `true`, emite un codigo `HTTP 308 Permanent Redirect`. Si se establece en `false`, emite un codigo `HTTP 307 Temporary Redirect`. |

> [!IMPORTANT]
> El parametro `"permanent": false` es indispensable en este archivo. Establecer `"permanent": true` emitiria un estado 308 que quedaria indexado de forma permanente por motores de busqueda y navegadores web moviles, destruyendo el dinamismo del codigo QR.

---

## 3. Orden de Precedencia en el Motor de Enrutamiento de Vercel

Cuando una peticion arriba a los servidores perimetrales de Vercel, el motor evalua las reglas en un orden jerarquico predefinido:

```mermaid
flowchart TD
    A["Peticion HTTP Entrante"] --> B["1. Reglas de Cabeceras (headers)"]
    B --> C["2. Reglas de Redireccion (redirects en vercel.json)"]
    C -->|Coincide con / o /go| D["Retornar HTTP 307 de inmediato\n(Sin invocar funcion)"]
    C -->|No coincide con reglas| E["3. Reglas de Reescritura (rewrites)"]
    E --> F["4. Archivos Estaticos (public/)"]
    F --> G["5. Funciones Serverless (api/index.js)"]
    G --> H["Retornar HTTP 302 desde Node.js"]
```

### Consecuencias del Orden de Precedencia
* Las solicitudes tanto a la raiz `/` como a `/go` son interceptadas en el **Paso 2**, resolviendose con la maxima velocidad posible (tiempo de respuesta tipico entre 10 ms y 25 ms).
* Las solicitudes a `/api` llegan al **Paso 5**, ejecutando el runtime Node.js de `api/index.js`.

---

## 4. Opciones de Expansion de Configuracion

El archivo `vercel.json` admite directivas avanzadas para proyectos con requisitos adicionales:

### Inyeccion de Cabeceras Globales de Seguridad
Es posible anadir politicas de cabecera HTTP adicionales para endurecer la seguridad del endpoint:

```json
{
    "headers": [
        {
            "source": "/(.*)",
            "headers": [
                { "key": "X-Content-Type-Options", "value": "nosniff" },
                { "key": "X-Frame-Options", "value": "DENY" },
                { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }
            ]
        }
    ],
    "redirects": [
        {
            "source": "/go",
            "destination": "https://terradivice.com",
            "permanent": false
        }
    ]
}
```
