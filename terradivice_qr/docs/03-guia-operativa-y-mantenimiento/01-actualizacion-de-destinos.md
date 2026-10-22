# Guia Operativa: Actualizacion de Destinos

## 1. Procedimiento de Actualizacion

El destino final de redireccion puede actualizarse en dos puntos segun la ruta utilizada por el material impreso:

1. **Ruta Serverless (`api/index.js`):** Destino controlado para accesos a `/api` o la raiz del servicio.
2. **Ruta Edge (`vercel.json`):** Destino controlado para accesos directos a `/go`.

> [!IMPORTANT]
> Si el material impreso o los enlaces publicos utilizan indistintamente la ruta raiz (`/`) y la ruta `/go`, se recomienda actualizar **ambos archivos simultaneamente** para mantener la coherencia del sistema.

---

## 2. Paso a Paso: Actualizacion en Codigo Fuente

### Metodo A: Actualizacion de la Serverless Function (`api/index.js`)

1. Abrir el archivo `api/index.js`.
2. Localizar la definicion de la constante `DESTINO_DINAMICO`:
   ```javascript
   const DESTINO_DINAMICO = "https://terradivice.com";
   ```
3. Reemplazar la URL entre comillas por el nuevo destino deseado, asegurandose de incluir el protocolo `https://`:
   ```javascript
   const DESTINO_DINAMICO = "https://nueva-campana.terradivice.com/registro";
   ```
4. Guardar los cambios en el archivo.

### Metodo B: Actualizacion en la Regla Edge (`vercel.json`)

1. Abrir el archivo `vercel.json`.
2. Localizar el bloque de redirecciones:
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
3. Modificar el valor de `"destination"` en ambas entradas con la nueva URL:
   ```json
   {
       "redirects": [
           {
               "source": "/",
               "destination": "https://nueva-campana.terradivice.com/registro",
               "permanent": false
           },
           {
               "source": "/go",
               "destination": "https://nueva-campana.terradivice.com/registro",
               "permanent": false
           }
       ]
   }
   ```
4. Asegurarse de que `"permanent"` permanezca en `false`.
5. Guardar el archivo.

---

## 3. Despliegue de Cambios mediante Git

Una vez editados los archivos, los cambios deben enviarse a la rama principal del repositorio para que el pipeline de Vercel compile y publique la nueva version:

```bash
# 1. Comprobar los archivos modificados
git status

# 2. Agregar los cambios al area de preparacion (stage)
git add api/index.js vercel.json

# 3. Registrar el commit con un mensaje descriptivo
git commit -m "Actualizacion de URL de destino a campana 2026"

# 4. Enviar los cambios al repositorio remoto
git push origin main
```

El despliegue en Vercel toma entre 10 y 25 segundos en propagarse a nivel mundial.

---

## 4. Protocolo de Verificacion Post-Despliegue

Para confirmar que la redireccion se aplico con exito sin depender del cache de un navegador personal, ejecute los siguientes comandos en terminal mediante `curl`:

### Verificacion de las rutas Edge (`/` y `/go`)

```bash
# Verificacion en la raiz
curl -I https://terradivice-qr.vercel.app/

# Verificacion en la ruta /go
curl -I https://terradivice-qr.vercel.app/go
```

**Salida esperada (en ambos casos):**
```http
HTTP/2 307
location: https://nueva-campana.terradivice.com/registro
x-vercel-cache: BYPASS
```

### Verificacion de la ruta Serverless (`/api`)

```bash
curl -I https://terradivice-qr.vercel.app/api
```

**Salida esperada:**
```http
HTTP/2 302
cache-control: no-cache, s-maxage=0
location: https://nueva-campana.terradivice.com/registro
```

Si el encabezado `location` refleja la nueva URL y el codigo de respuesta es `307` o `302`, el cambio se encuentra 100% operativo a nivel global.
