# Servidor Serverless (Runtime Node.js)

## 1. Arquitectura de Ejecucion sin Servidor

El archivo `api/index.js` constituye la unidad computacional activa del sistema. Se ejecuta dentro de la infraestructura Serverless Functions de Vercel, la cual provisiona contenedores efimeros bajo demanda en respuesta a eventos de trafico HTTP entrante.

```mermaid
flowchart LR
    A["Peticion HTTP Entrante"] --> B["Vercel Gateway Router"]
    B --> C{"¿Instancia Activa?"}
    C -->|"Si (Instancia Caliente)"| D["Ejecutar handler(req, res)\n(< 5 ms)"]
    C -->|"No (Arranque en Frio)"| E["Inicializar Contenedor Node.js\n(~50-150 ms)"]
    E --> D
    D --> F["Emision de HTTP 302"]
```

---

## 2. Analisis Detallado del Codigo Fuente

El codigo fuente implementado en `api/index.js` es conciso y carece de dependencias pesadas:

```javascript
export default function handler(req, res) {
  // --- Configuración para otros usuarios ---
  // Solo deben cambiar la URL de abajo para actualizar el QR
  const DESTINO_DINAMICO = "https://terradivice.com";

  // Redirección 302 (Temporal) para que el navegador no guarde el caché
  // y el cambio sea instantáneo para todos.
  res.setHeader('Cache-Control', 'no-cache, s-maxage=0');

  res.redirect(302, DESTINO_DINAMICO);
}
```

### Desglose Tecnico por Instruccion

1. **`export default function handler(req, res)`:**
   - Define el punto de entrada exportado conforme al estandar ESM / CommonJS de Vercel Functions.
   - Recibe dos argumentos: `req` (instancia de `http.IncomingMessage` extendida con utilidades de Vercel como `req.query`, `req.cookies`) y `res` (instancia de `http.ServerResponse` enriquecida con helpers como `res.status()`, `res.json()`, `res.redirect()`).
2. **`const DESTINO_DINAMICO = "https://terradivice.com";`:**
   - Constante inmutable a nivel de ejecucion de la peticion que define el destino absoluto de redireccion.
   - Requiere inclusion explicita del esquema de red (`https://`) para prevenir interpretaciones de ruta relativa por parte de los navegadores.
3. **`res.setHeader('Cache-Control', 'no-cache, s-maxage=0');`:**
   - Escribe en los encabezados HTTP salientes la directiva de invalidacion de cache.
   - Debe ejecutarse antes de cerrar o enviar el cuerpo de la respuesta con `res.redirect()`.
4. **`res.redirect(302, DESTINO_DINAMICO);`:**
   - Metodo auxiliar propio del entorno Vercel.
   - Setea internamente el codigo de estado HTTP a 302 (`Found`) y establece la cabecera `Location: https://terradivice.com`.
   - Concluye el ciclo de vida de la peticion HTTP enviando una respuesta al socket de conexion.

---

## 3. Parametros de Rendimiento y Recursos

Por defecto, Vercel aplica las siguientes restricciones y caracteristicas operacionales al runtime de Serverless Functions:

| Parametro Operativo | Valor Predeterminado | Impacto en terradivice_qr |
|---|---|---|
| Tiempo Limite de Ejecucion (Timeout) | 10 segundos (Hobby) / 15-60s (Pro) | Inapreciable. La redireccion tarda menos de 10 ms en ejecutarse. |
| Memoria Asignada | 1024 MB (Configurable) | Se utiliza menos de 40 MB de memoria durante el procesamiento. |
| Region de Despliegue | Auto / Washington D.C. (`iad1`) | Configurable via `vercel.json` si se desea proximidad con una audiencia especifica. |
| Escalamiento Horizontal | Automatico | Escala de 0 a miles de peticiones por segundo sin necesidad de administracion de servidores. |
| Frecuencia de Cold Start | Baja | Debido a la ausencia de librerias de terceros, el cold start es de aproximadamente 50 a 120 ms. |

---

## 4. Evolucion Arquitectonica Hacia Variables de Entorno

En su estado actual, la variable `DESTINO_DINAMICO` reside directamente como un valor en codigo fuente (hardcoded). Para entornos de integracion continua o gestion desacoplada sin necesidad de crear commits para cada cambio de URL, el diseno admite la siguiente transicion tecnica:

```javascript
const DESTINO_DINAMICO = process.env.QR_DESTINATION_URL || "https://terradivice.com";
```

Esta mejora opcional permite que un operador modifique el destino directamente desde el panel de control web de Vercel en la seccion **Environment Variables**, disparando una re-propagacion automatica sin alterar el repositorio Git.
