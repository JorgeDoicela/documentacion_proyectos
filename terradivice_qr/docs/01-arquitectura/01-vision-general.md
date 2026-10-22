# Vision General del Sistema

## 1. Proposito del Proyecto

El proyecto `terradivice_qr` constituye un servicio de intermediacion y enrutamiento dinamico disenado para actuar como puente desacoplado entre soportes fisicos (codigos QR impresos) y destinos digitales en constante evolucion.

En despliegues convencionales, un codigo QR codifica directamente una direccion URL estatica hacia una pagina web, recurso o aplicacion. Este modelo introduce una restriccion fisica insalvable: si el destino digital cambia (por migracion de dominio, reestructuracion de rutas, sustitucion de campanas comerciales o actualizacion de plataformas), todos los materiales impresos (tarjetas de presentacion, empaques, folletos, senalizacion o stands) quedan inservibles de manera irreversible, demandando costosas reimpresiones.

`terradivice_qr` mitiga este acoplamiento rigido implementando un punto de entrada centralizado bajo el control del operador. El codigo QR fisico almacena una URL permanente correspondiente al dominio del servicio (por ejemplo, `https://terradivice-qr.vercel.app/` o un dominio personalizado vinculado). Al ser escaneado por un dispositivo cliente, el servicio intercepta la solicitud y ejecuta una redireccion HTTP temporal (302) hacia la URL de destino configurada en tiempo real.

```mermaid
flowchart TD
    subgraph Soporte_Fisico["Soporte Fisico"]
        A["Codigo QR Impreso\n(URL Fija de Intermediacion)"]
    end

    subgraph Dispositivo_Usuario["Dispositivo del Usuario"]
        B["Camara / Lector QR"]
        C["Navegador Web Movil"]
    end

    subgraph Infraestructura_Vercel["Infraestructura Vercel"]
        D["Vercel Edge Network\n(Rutas / y /go en vercel.json)"]
        E["Vercel Serverless Function\n(Ruta /api en api/index.js)"]
    end

    subgraph Destino_Final["Destino Final Externo"]
        F["Plataforma Terradivice\n(https://terradivice.com)"]
    end

    A -->|"Escaneo optico"| B
    B -->|"Apertura de URL"| C
    C -->|"Peticion HTTP GET / o /go"| D
    C -->|"Peticion HTTP GET /api"| E
    D -->|"HTTP 307 Redirect"| C
    E -->|"HTTP 302 Redirect + No-Cache"| C
    C -->|"Peticion HTTP GET final"| F
```

---

## 2. Principios de Diseno Arquitectonico

El diseno del sistema se fundamenta en cuatro pilares de ingenieria de software:

1. **Desacoplamiento Fisico-Logico:** Separar de forma absoluta la representacion bidimensional impresa del destino web final. La URL impresa es inmutable; la URL destino es mutable bajo demanda.
2. **Latencia Minima en el Borde (Edge Performance):** La resolucion del salto de redireccion debe ejecutarse en el menor tiempo posible (Time to First Byte - TTFB inferior a 50 ms), aprovechando la red de distribucion global de Vercel.
3. **Control Estricto de Cache en Clientes:** La redireccion debe garantizar que ningun dispositivo cliente ni intermediario de red almacene en cache de forma persistente la respuesta, posibilitando actualizaciones inmediatas y sincronas para la totalidad de usuarios.
4. **Mantenibilidad Cero-Dependencias:** El servicio prescinde de dependencias externas en el entorno de ejecucion (`node_modules` de produccion vacio), reduciendo la superficie de ataque, tiempos de compilacion e incidencias por dependencias desactualizadas.

---

## 3. Pila Tecnologica

| Componente | Tecnologia | Version / Especificacion | Justificacion Tecnica |
|---|---|---|---|
| Runtime del Servidor | Node.js | Standard Vercel Serverless (LTS) | Compatibilidad nativa con funciones sin servidor de Vercel con arranque en frio (cold start) casi nulo. |
| Plataforma de Hospedaje | Vercel Edge / Serverless Network | Global Anycast Edge Network | Distribucion global automatica, integracion continua con GitHub y provision de certificados TLS automatizados. |
| Enrutamiento Declarativo | Vercel Configuration (`vercel.json`) | Esquema de especificacion Vercel v2 | Redirecciones resueltas en capa de proxy inverso (Edge Routing) sin invocar recursos computacionales de Node.js. |
| Controlador Dinamico | JavaScript ESM / CommonJS | ECMAScript 2020+ | Funcion handler unitaria con firma estandar para control granular de cabeceras HTTP de respuesta. |
| Gestor de Paquetes | npm | Version estandar Node.js | Declaracion minima de manifiesto de proyecto en `package.json`. |

---

## 4. Topologia y Componentes del Repositorio

La estructura del repositorio se mantiene intencionalmente minimalista para maximizar la velocidad de despliegue y simplificar la operacion:

```
terradivice_qr/
├── .git/                      # Directorio de control de versiones Git
├── api/                       # Directorio de funciones sin servidor (Serverless Functions)
│   └── index.js               # Handler principal de redireccion dinamica con control de cabeceras
├── package.json               # Manifiesto de metadatos y configuracion base del proyecto
└── vercel.json                # Configuracion declarativa de rutas y redirecciones en capa Edge
```

### Funciones Especificas de cada Componente

* **`api/index.js`:** Expone un microcontrolador que se compila como una Serverless Function de Vercel. Maneja solicitudes directas al endpoint `/api` o a la raiz (segun el enrutamiento por defecto de Vercel) y aplica cabeceras explicitas para evitar el almacenamiento en cache en clientes moviles.
* **`vercel.json`:** Define directivas de redireccion a nivel de infraestructura para la raiz `/` y la ruta `/go`. Esta directiva es procesada directamente por los servidores perimetrales de Vercel antes de que la peticion llegue al runtime de Node.js.
* **`package.json`:** Establece el identificador formal del paquete, la version actual y la configuracion modular para el ecosistema Node.js.
