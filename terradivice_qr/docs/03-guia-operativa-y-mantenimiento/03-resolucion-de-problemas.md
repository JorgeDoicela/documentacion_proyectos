# Resolucion de Problemas y Diagnostico

## 1. Matriz de Incidencias Operativas

| Incidencia Detectada | Causa Raiz Probable | Procedimiento de Mitigacion |
|---|---|---|
| El dispositivo movil sigue abriendo el destino antiguo tras desplegar un cambio. | Cache local persistente en Safari o Chrome movil debido a redireccion previa no invalidada. | 1. Verificar mediante `curl -I <URL>` si el servidor emite la cabecera correcta.<br>2. Probar la apertura en modo incognito en el telefono.<br>3. Confirmar que la directiva `Cache-Control: no-cache, s-maxage=0` este activa en `api/index.js`. |
| Error `ERR_TOO_MANY_REDIRECTS` (Bucle infinito de redirecciones). | La URL de destino configurada apunta de vuelta al propio dominio del QR o a un alias intermedio que redirige al origen. | 1. Inspeccionar `DESTINO_DINAMICO` en `api/index.js` y `vercel.json`.<br>2. Verificar que el destino final no tenga implementada una regla de rebote hacia este servicio. |
| Respuesta `404 Not Found` al acceder a la raiz del dominio. | Falta de archivo `index.html` estatico y ausencia de regla de reescritura que redirija `/` hacia `/api`. | 1. Si se accede a `https://<dominio>/`, Vercel busca archivos estaticos en la raiz o invoca `api/index.js` segun la version del framework.<br>2. Acceder especificamente a `/go` o `/api`.<br>3. Anadir regla de rewrite en `vercel.json` si se desea que `/` invoque siempre `api/index.js`. |
| Fallo de certificado SSL/TLS en dominio personalizado (`SSL_ERROR_BAD_CERT_DOMAIN`). | Registro DNS (CNAME o Registro A) desincronizado o pendiente de validacion en Vercel. | 1. Validar la resolucion DNS ejecutando `nslookup <tu-dominio>`.<br>2. Verificar en el panel de Vercel que el registro CNAME apunte a `cname.vercel-dns.com`. |
| Fallo en la construccion del despliegue en Vercel (Build Error). | Error de sintaxis JSON en `vercel.json` (por ejemplo, comas sobrantes) o sintaxis invalida en `api/index.js`. | 1. Validar `vercel.json` con un validador JSON estricto (`node -e "JSON.parse(require('fs').readFileSync('vercel.json'))"`).<br>2. Comprobar que `api/index.js` no tenga errores de importacion o sintaxis. |

---

## 2. Procedimiento de Depuracion en Terminal

Cuando se sospecha de un fallo en la cadena de redireccion, el desarrollador debe omitir cualquier navegador web y realizar una inspeccion directa de cabeceras mediante terminal:

```bash
# Inspeccion de cabeceras en endpoint Edge
curl -v -s -o /dev/null --stderr - https://terradivice-qr.vercel.app/go | grep -E "(< HTTP|< location|< cache-control)"
```

### Interpretacion de Resultados

* Si la salida contiene:
  ```http
  < HTTP/2 307
  < location: https://terradivice.com
  ```
  La capa perimetral Edge opera con normalidad.

* Si la salida contiene un codigo 404 o 500:
  Inspeccionar la consola de registros (Logs) en el panel de Vercel en la seccion **Deployments -> Function Logs**.

---

## 3. Aislamiento de Problemas de Cache en Clientes Moviles

Si un usuario reporta que su telefono abre una pagina antigua, aplique el siguiente arbol de decision:

```mermaid
flowchart TD
    A["Usuario reporta destino antiguo"] --> B{"¿curl -I devuelve el nuevo destino?"}
    B -->|"No"| C["Error de Despliegue: Revisar Git y Vercel Dashboard"]
    B -->|"Si"| D{"¿En ventana privada / incognito abre el nuevo?"}
    D -->|"Si"| E["Problema de Cache Local del Navegador Movil"]
    D -->|"No"| F{"¿El proveedor de red movil tiene cache proxy?"}
    E --> G["Explicar al usuario como borrar historial reciente o esperar expiracion"]
    F --> H["Verificar cabecera s-maxage=0 para invalidar caches intermedias"]
```
