# terradivice_qr

Servicio serverless de intermediacion y enrutamiento dinamico para codigos QR fisicos, alojado sobre la infraestructura perimetral de Vercel.

---

## 1. Descripcion General

`terradivice_qr` desacopla la representacion fisica de un codigo QR (impreso en folletos, credenciales, productos, senaletica o vallas) del destino web final.

Al imprimir un codigo QR con la URL de este servicio intermediario (por ejemplo `https://terradivice-qr.vercel.app/go` o un dominio corporativo personalizado), el operador adquiere la capacidad de alterar el destino digital en cualquier momento actualizando la configuracion del repositorio, sin requerir la reimpresion de los materiales fisicos.

El servicio implementa politicas estrictas de cabeceras de cache (`Cache-Control: no-cache, s-maxage=0`) y redirecciones temporales (`HTTP 302` y `HTTP 307`) para garantizar que los navegadores moviles no almacenen en cache los saltos de enrutamiento y reflejen cualquier cambio de forma instantanea.

```mermaid
flowchart LR
    A["Escaneo QR Fisico\n(Camara Movil)"] --> B["Peticion HTTP GET\n(terradivice-qr)"]
    B --> C{"Capa de Resolucion"}
    C -->|"Rutas Edge / y /go"| D["Vercel Edge Proxy\n(HTTP 307)"]
    C -->|"Ruta Serverless /api"| E["Node.js Handler\n(HTTP 302 + No-Cache)"]
    D --> F["Destino Final\n(https://terradivice.com)"]
    E --> F
```

---

## 2. Indice de Documentacion Tecnica Modular

La documentacion completa del sistema se organiza bajo el paradigma Docs-as-Code en el directorio `docs/`:

### 01. Arquitectura y Diseno del Sistema
* [01. Vision General del Sistema](docs/01-arquitectura/01-vision-general.md): Proposito, problema de acoplamiento fisico-logico, principios de diseno y pila tecnologica.
* [02. Patrones y Flujo de Redireccion](docs/01-arquitectura/02-patrones-y-flujo-de-redireccion.md): Ciclo de vida HTTP, analisis de estados (301 vs 302 vs 307 vs 308) y control de cache en navegadores moviles.

### 02. Especificacion Tecnica
* [01. Rutas y Endpoints](docs/02-especificacion-tecnica/01-rutas-y-endpoints.md): Ficha tecnica de `/go` y `/api`, cabeceras de solicitud y respuesta, y codigos de estado.
* [02. Servidor Serverless (Node.js)](docs/02-especificacion-tecnica/02-servidor-serverless.md): Analisis linea por linea de `api/index.js`, runtime de ejecucion, cold starts y parametros de memoria.
* [03. Configuracion de Vercel](docs/02-especificacion-tecnica/03-configuracion-vercel.md): Esquema de `vercel.json`, directivas de enrutamiento Edge y orden de precedencia.

### 03. Guia Operativa y Mantenimiento
* [01. Actualizacion de Destinos](docs/03-guia-operativa-y-mantenimiento/01-actualizacion-de-destinos.md): Procedimiento paso a paso para cambiar la URL de destino y comandos de verificacion.
* [02. Generacion y Gestion de Codigos QR](docs/03-guia-operativa-y-mantenimiento/02-generacion-y-gestion-qr.md): Estandar ISO/IEC 18004, niveles de correccion de errores (ECC L/M/Q/H), dimensionamiento optico y contraste.
* [03. Resolucion de Problemas y Diagnostico](docs/03-guia-operativa-y-mantenimiento/03-resolucion-de-problemas.md): Matriz de incidencias operativas, bucles de redireccion y arbol de depuracion de cache.

### 04. Despliegue e Infraestructura
* [01. Despliegue en Vercel](docs/04-despliegue-e-infraestructura/01-despliegue-vercel.md): Pipeline CI/CD con GitHub, despliegue mediante CLI, vinculacion de dominio y certificados TLS.
* [02. Seguridad y Rendimiento](docs/04-despliegue-e-infraestructura/02-seguridad-y-rendimiento.md): Mitigacion de ataques de Open Redirect, modelo de privacidad y presupuesto de latencia (TTFB).

---

## 3. Estructura del Repositorio

```
terradivice_qr/
├── api/
│   └── index.js              # Controlador Serverless (HTTP 302 + Cache-Control)
├── docs/                     # Documentacion tecnica modular jerarquica
│   ├── 01-arquitectura/
│   ├── 02-especificacion-tecnica/
│   ├── 03-guia-operativa-y-mantenimiento/
│   └── 04-despliegue-e-infraestructura/
├── package.json              # Metadatos del proyecto Node.js
├── vercel.json               # Directiva Edge de redireccion para /go (HTTP 307)
└── README.md                 # Indice maestro y documentacion principal
```

---

## 4. Guia Rapida de Actualizacion de Destino

Para cambiar la pagina a la que redirige el codigo QR:

1. Editar `api/index.js` y actualizar la constante `DESTINO_DINAMICO`:
   ```javascript
   const DESTINO_DINAMICO = "https://nueva-url.com";
   ```
2. Editar `vercel.json` y actualizar la propiedad `destination` en ambas rutas:
   ```json
   {
       "redirects": [
           {
               "source": "/",
               "destination": "https://nueva-url.com",
               "permanent": false
           },
           {
               "source": "/go",
               "destination": "https://nueva-url.com",
               "permanent": false
           }
       ]
   }
   ```
3. Enviar los cambios a produccion:
   ```bash
   git add api/index.js vercel.json
   git commit -m "Actualizar URL de destino del QR"
   git push origin main
   ```

---

## 5. Verificacion en Terminal

Comprobar el funcionamiento del servicio mediante `curl` sin interferencia de cache local:

```bash
# Verificacion de las rutas Edge
curl -I https://terradivice-qr.vercel.app/
curl -I https://terradivice-qr.vercel.app/go

# Verificacion de la ruta Serverless
curl -I https://terradivice-qr.vercel.app/api
```
