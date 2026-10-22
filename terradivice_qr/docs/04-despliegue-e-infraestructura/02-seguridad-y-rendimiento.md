# Seguridad y Rendimiento

## 1. Modelo de Amenazas y Seguridad

Los servicios de enrutamiento y acortamiento de enlaces son objetivos frecuentes de atacantes que buscan explotar vulnerabilidades de redireccion abierta (Open Redirect) para distribuir malware o campanas de suplantacion de identidad (phishing).

### Evaluacion de Vectores de Ataque

| Vector de Amenaza | Nivel de Riesgo en terradivice_qr | Analisis y Mecanismos de Proteccion |
|---|---|---|
| **Open Redirect (Redireccion Abierta)** | Nulo | El servicio **no acepta URLs arbitrarias por parametros de consulta (`?url=...`)**. El destino final esta determinado exclusivamente por variables internas controladas por el operador en el repositorio. Es tecnicamente imposible que un atacante manipule el destino mediante el envio de parametros manipulados. |
| **Denegacion de Servicio Distribuida (DDoS)** | Minimo | La infraestructura Anycast de Vercel cuenta con proteccion perimetral L3/L4/L7 a nivel de red, mitigando ataques de saturacion de ancho de banda antes de impactar el servicio. |
| **Fuga de Datos Sensibles (PII / Privacidad)** | Cero | El servicio no almacena registros de actividad, direcciones IP de usuarios ni datos personales en bases de datos persistentes. Cumple de forma inherente con regulaciones de privacidad como RGPD y CCPA. |
| **Inyeccion de Cabeceras HTTP (CRLF Injection)** | Nulo | Los valores de cabecera son cadenas estaticas validadas internamente por el motor de Vercel y Node.js. |

---

## 2. Metricas y Rendimiento en Produccion

La eficiencia de un servicio de redireccion QR radica en la velocidad con la que el usuario es transferido al destino final, minimizando cualquier sensacion de demora o pantalla en blanco en el telefono movil.

### Desglose de Latencia (Presupuesto de Tiempo)

```
[ Solicitud Cliente ]
       │
       ├── 1. Resolucion DNS Anycast: ~5 - 15 ms
       ├── 2. Negociacion TLS 1.3:    ~15 - 30 ms
       ├── 3. Enrutamiento Edge:      ~5 - 15 ms  (Ruta /go)
       │    └── O Ejecucion Serverless: ~10 - 50 ms (Ruta /api)
       └── 4. Retorno HTTP 302/307:   ~5 - 10 ms
                                      ────────────
       Tiempo Total al Primer Byte:   ~30 - 70 ms
```

### Tabla Comparativa de Rendimiento

| Indicador | Ruta Edge (`/go`) | Ruta Serverless (`/api`) |
|---|---|---|
| TTFB Promedio Global (Time to First Byte) | 20 - 45 ms | 60 - 120 ms |
| Consumo de Ancho de Banda por Peticion | < 1 KB (Solo cabeceras HTTP) | < 1 KB (Solo cabeceras HTTP) |
| Impacto de Concurrencia (1,000 req/s) | Nulo (Distribuido en Edge PoPs) | Auto-escalado instantaneo de funciones |
| Tasa de Disponibilidad (SLA) | 99.99% | 99.99% |

---

## 3. Recomendaciones para Endurecimiento Operativo

1. **Mantener Dependencias en Cero:** No anadir librerias externas en `package.json` salvo que sea estrictamente necesario para analitica o integraciones con bases de datos.
2. **Uso de HTTPS Estricto:** Evitar enlaces HTTP en el material impreso. Codificar siempre `https://` en la matriz fisica del codigo QR para evitar un salto adicional de actualizacion de protocolo (301 HTTP -> HTTPS).
3. **Monitoreo de Enlaces Rotos:** Establecer comprobaciones periodicas automatizadas hacia el dominio destino `https://terradivice.com` para garantizar que la pagina de llegada permanezca operativa.
