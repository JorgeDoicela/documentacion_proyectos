# Despliegue e Infraestructura en Vercel

## 1. Topologia de Infraestructura

El proyecto esta disenado para operar sobre la plataforma global de Vercel, aprovechando su red Anycast distribuida en mas de 100 puntos de presencia (PoPs) en todo el mundo.

```mermaid
flowchart LR
    A["Desarrollador / Operador"] -->|"git push origin main"| B["Repositorio GitHub\n(JorgeDoicela/terradivice_qr)"]
    B -->|"Webhook automatico"| C["Pipeline CI/CD Vercel"]
    C -->|"Optimizacion y empaquetado"| D["Red de Distribucion Global (Edge PoPs)"]
    D --> E["Servidores perimetrales Europa"]
    D --> F["Servidores perimetrales Americas"]
    D --> G["Servidores perimetrales Asia-Pacifico"]
```

---

## 2. Metodos de Despliegue

### Metodo 1: Despliegue Continuo Automatizado (Recomendado)

Cada cambio confirmado y enviado a la rama `main` del repositorio remoto desencadena una construccion y despliegue inmediato en produccion:

```bash
git add .
git commit -m "feat: ajuste de parametros de infraestructura"
git push origin main
```

1. Vercel detecta el evento de `push` a traves del webhook de GitHub.
2. Analiza el arbol de archivos: detecta `vercel.json` y la carpeta `api/`.
3. Provisiona la Serverless Function de forma aislada.
4. Despliega la configuracion de rutas en todos los nodos Edge de la red Anycast.
5. El estado del despliegue pasa a `Ready` en menos de 20 segundos.

### Metodo 2: Despliegue Manual mediante Vercel CLI

Para operadores que requieran desplegar directamente desde la linea de comandos local:

```bash
# 1. Instalacion de la herramienta Vercel CLI (si no esta presente)
npm install -g vercel

# 2. Inicio de sesion en la plataforma
vercel login

# 3. Despliegue en entorno de vista previa (Preview)
vercel

# 4. Promocion directa a produccion (Production)
vercel --prod
```

---

## 3. Asignacion de Dominio Personalizado y Configuracion DNS

Para maximizar la confianza del usuario final al escanear el codigo QR, se recomienda utilizar un dominio o subdominio corporativo propio (por ejemplo, `qr.terradivice.com` o `go.terradivice.com`) en lugar del subdominio generico `terradivice-qr.vercel.app`.

### Registros DNS Requeridos

Segun el tipo de dominio asignado, configure los siguientes registros en su proveedor DNS:

| Tipo de Registro | Host / Nombre | Valor de Destino | TTL |
|---|---|---|---|
| **CNAME** (Subdominio, ej: `qr`) | `qr` | `cname.vercel-dns.com.` | 60 seg / Automatico |
| **A** (Dominio Raiz Apex, ej: `terradivice.com`) | `@` | `76.76.21.21` | 60 seg / Automatico |

### Emision y Renovacion de Certificados SSL/TLS

Una vez propagados los registros DNS:
* Vercel genera automaticamente un certificado TLS x509 emitido por **Let's Encrypt** o **DigiCert**.
* La renovacion se gestiona de forma automatizada 30 dias antes del vencimiento sin intervencion humana.
* Todo el trafico HTTP plano entrante en el puerto 80 es redirigido obligatoriamente hacia el puerto 443 (HTTPS) mediante cabeceras HSTS.
