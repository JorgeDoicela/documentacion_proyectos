# Guia de Generacion y Gestion de Codigos QR Fisicos

## 1. Fundamentos Tecnicos del Estandar QR (ISO/IEC 18004)

Un codigo Quick Response (QR) es una matriz bidimensional de modulos cuadrados organizada en patrones especificos de busqueda, alineacion, temporizacion y datos.

Al disenar codigos QR dinamicos para impresion comercial o industrial, la durabilidad y legibilidad optica dependen de la correcta seleccion de parametros de codificacion.

---

## 2. Niveles de Correccion de Errores (ECC)

El algoritmo Reed-Solomon incorporado en el estandar permite reconstruir informacion destruida, manchada o tapada del codigo. Existen cuatro niveles estandarizados:

| Nivel ECC | Capacidad de Recuperacion | Densidad de Modulos | Escenario Recomendado |
|---|---|---|---|
| **L** (Low) | ~7% de los datos danados | Minima (Modulos mas grandes) | Codigos planos pequenos sin alteraciones graficas, leidos en condiciones opticas optimas. |
| **M** (Medium) | ~15% de los datos danados | Media-Baja | **Estandar recomendado** para material impreso general (folletos, tarjetas) sin logotipo incrustado. |
| **Q** (Quartile) | ~25% de los datos danados | Media-Alta | Materiales expuestos a roce, plegado o desgaste fisico moderado. |
| **H** (High) | ~30% de los datos danados | Maxima (Modulos mas densos) | **Obligatorio si se inserta un logotipo** o isotipo corporativo en el centro del codigo. |

```mermaid
pie title Distribucion de Superficie en Nivel H con Logotipo
    "Datos Utiles" : 50
    "Redundancia Reed-Solomon" : 30
    "Area de Logotipo Central" : 20
```

> [!CAUTION]
> Si se coloca un isotipo o logotipo en el centro del codigo QR sin configurar el nivel de correccion en **Q** o **H**, los sensores de camara no podran decodificar la informacion y el escaneo fallara de forma masiva.

---

## 3. Zona de Silencio (Quiet Zone)

La zona de silencio es el margen perimetral sin imprimir que rodea al codigo QR.

* **Requisito Normativo:** Un margen libre de al menos **4 modulos de ancho** en los cuatro lados del codigo.
* **Proposito:** Permite que el algoritmo de vision por computador del lector distinga donde termina el diseno grafico circundante y donde comienza el patron de busqueda del QR.
* **Error comun:** Colocar textos, marcos decorativos, degradados o texturas pegadas a los bordes exteriores del QR.

---

## 4. Calculo de Dimensiones Minimas de Impresion

La dimension fisica del codigo impreso debe calcularse en funcion de la distancia promedio a la que el usuario sostendra la camara o el telefono.

### Regla Proporcional de Distancia Óptica

$$\text{Tamano Minimo del QR} \approx \frac{\text{Distancia de Escaneo Estimada}}{10}$$

| Aplicacion / Soporte | Distancia de Lectura Estimada | Dimension Minima Recomendada |
|---|---|---|
| Tarjeta de presentacion personal | 15 - 20 cm | 2.0 cm x 2.0 cm |
| Folleto de mano / Flyer A5 | 25 - 35 cm | 2.5 cm x 2.5 cm |
| Menu de mesa / Porta-menu | 30 - 45 cm | 3.5 cm x 3.5 cm |
| Cartel o Poster en pared (A3 / A2) | 1.0 - 1.5 metros | 10.0 cm x 10.0 cm |
| Banner publicitario / Roll-up | 2.0 - 3.0 metros | 25.0 cm x 25.0 cm |
| Valla publicitaria exterior | > 10 metros | > 100.0 cm x 100.0 cm |

> [!WARNING]
> Nunca imprimir codigos QR con dimensiones inferiores a 1.5 cm x 1.5 cm. La resolucion focal minima de camaras de gamas baja y media en dispositivos moviles suele ser incapaz de enfocar a distancias tan cortas.

---

## 5. Contraste Cromatoscopico y Acabados de Material

1. **Polaridad Optica:**
   - **Recomendado:** Modulos oscuros (negro o azul marino) sobre fondo claro (blanco solido).
   - **Desaconsejado:** Codigos invertidos (modulos blancos sobre fondo oscuro). Numerosas aplicaciones de camara nativas en sistemas Android antiguos no implementan el algoritmo de inversion de matriz.
2. **Relacion de Contraste:**
   - La relacion de contraste entre modulos y fondo debe ser superior a **4:1** (idealmente **10:1**).
3. **Acabado del Sustrato:**
   - **Material Mate:** Ideal para evitar reflejos de iluminacion ambiental o luces de techo.
   - **Material Brillante / Plastificado:** Si se plastifica, los reflejos especulares pueden saturar el sensor CMOS de la camara, anulando la lectura.
