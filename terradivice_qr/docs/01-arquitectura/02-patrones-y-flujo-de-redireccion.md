# Patrones y Flujo de Redireccion

## 1. Ciclo de Vida de la Peticion HTTP

El servicio procesa las solicitudes de los clientes a traves de dos mecanismos complementarios: resolucion perimetral (Edge Routing) y ejecucion computacional sin servidor (Serverless Function).

El siguiente diagrama detalla la interaccion cronologica entre el agente de usuario (navegador movil o lector de codigos QR), los servidores perimetrales de Vercel y la funcion de procesamiento:

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Dispositivo Movil (Lector / Navegador)
    participant Edge as Vercel Edge Network (Anycast CDN)
    participant Function as Serverless Function (api/index.js)
    participant Destino as Servidor Destino (terradivice.com)

    Usuario->>Edge: GET / o GET /go (o GET /api)
    alt Rutas declarativas en vercel.json (/ o /go)
        Edge-->>Usuario: HTTP 307 Temporary Redirect (Location: https://terradivice.com)
    else Ruta gestionada por funcion (/api)
        Edge->>Function: Invocar handler(req, res)
        Note over Function: Fijar Cache-Control: no-cache, s-maxage=0
        Function-->>Edge: HTTP 302 Found (Location: https://terradivice.com)
        Edge-->>Usuario: HTTP 302 Found + Cabeceras No-Cache
    end
    Usuario->>Destino: GET / (Seguimiento automatico de Location)
    Destino-->>Usuario: HTTP 200 OK (Renderizado de interfaz de usuario)
```

---

## 2. Analisis Comparativo de Codigos de Estado HTTP

La eleccion del codigo de estado HTTP en un servicio de codigos QR dinamicos es critica. Una eleccion inadecuada puede bloquear de manera permanente la capacidad de redirigir a los usuarios hacia una nueva direccion.

| Codigo HTTP | Denominacion RFC 9110 | Cacheable por Defecto | Idempotente | Apto para QR Dinamico | Justificacion Tecnica |
|---|---|---|---|---|---|
| **301** | Moved Permanently | Si (Extremadamente agresivo) | Si | **No** | Los navegadores moviles recuerdan la respuesta de por vida en cache local. Modificar el destino en el servidor no tendra efecto en usuarios que ya hayan escaneado el codigo. |
| **302** | Found (Temporary Redirect) | No (Salvo indicacion explicita) | No | **Si (Recomendado)** | Indica una redireccion transitoria. El cliente debe volver a consultar el servidor de origen en cada escaneo subsiguiente. Es el estandar de la industria para enrutadores QR. |
| **307** | Temporary Redirect | No (Salvo indicacion explicita) | Si | **Si** | Garantiza que el metodo HTTP original (GET, POST) no sea alterado por el cliente durante el salto. Es el codigo emitido por Vercel para directivas declarativas temporales. |
| **308** | Permanent Redirect | Si (Persistente) | Si | **No** | Equivalente estricto de 301 preservando el metodo HTTP. Invalida la dinamicidad del enlace para clientes recurrentes. |

> [!WARNING]
> Nunca debe emplearse el codigo HTTP 301 ni HTTP 308 en este servicio. Si un dispositivo movil almacena una redireccion permanente en su almacenamiento interno de navegacion, requerira un vaciado manual del cache de Safari o Chrome por parte del usuario final para detectar cambios.

---

## 3. Estrategia de Gestion de Cache y Cabeceras

Los sistemas operativos moviles (iOS y Android) implementan politicas heurísticas de cache optimizadas para reducir el consumo de datos celulares. En ausencia de directivas explicitas, algunos navegadores moviles pueden inferir una politica de almacenamiento local para respuestas 302.

Para neutralizar este comportamiento y asegurar la propagacion instantanea de cambios en `DESTINO_DINAMICO`, el handler en `api/index.js` define:

```javascript
res.setHeader('Cache-Control', 'no-cache, s-maxage=0');
```

### Desglose de Directivas de Cabecera

1. **`no-cache`:**
   - No significa "no almacenar", sino que obliga al navegador a revalidar la respuesta con el servidor de origen antes de reutilizarla.
   - Si la respuesta ha cambiado, el servidor entrega el nuevo encabezado `Location` inmediatamente.
2. **`s-maxage=0`:**
   - Aplica de forma exclusiva a proxies compartidos y redes de entrega de contenido (CDNs como Cloudflare o Vercel Edge Cache).
   - El valor `0` instruye a la CDN a no almacenar en cache la respuesta intermedia, forzando la evaluacion directa de la funcion serverless en cada solicitud.

> [!NOTE]
> La directiva `no-store` podria ser considerada aun mas restrictiva que `no-cache`. Sin embargo, `no-cache, s-maxage=0` ofrece compatibilidad comprobada en motores WebKit (iOS) y Chromium sin generar fallos en el historial de navegacion hacia atras.

---

## 4. Comparativa: Edge Routing vs. Serverless Execution

El repositorio presenta dos puntos de entrada para la redireccion. La siguiente matriz detalla las diferencias operativas entre ambas rutas:

| Criterio | Edge Routing (`vercel.json` en `/` y `/go`) | Serverless Function (`api/index.js`) |
|---|---|---|
| Punto de Procesamiento | Capa de Enrutamiento perimetral Vercel | Contenedor Node.js Serverless bajo demanda |
| Consumo de Computo | Cero ejecuciones de Serverless Functions | Consume invocaciones del plan Vercel |
| Codigo de Estado | 307 Temporary Redirect | 302 Found |
| Cabeceras Personalizadas | Predefinidas por la infraestructura | Granularmente configurables via codigo |
| Tiempo de Respuesta (TTFB) | 10 - 30 ms a nivel global | 50 - 250 ms (segun si ocurre arranque en frio) |
| Caso de Uso Principal | Redirecciones de ultra alta velocidad | Redirecciones con logica o validacion personalizada |
