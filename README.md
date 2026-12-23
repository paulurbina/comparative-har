# Comparador de servicios HAR

**Guía de uso paso a paso**

Esta página compara, **a nivel de API**, lo que llama la web en el **workspace de prueba** contra lo que llama en **producción**. Sirve para validar un cambio **antes del pase** y saber qué servicios faltan, fallan o responden distinto.

**Abrir la página:** `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`

---

## Índice

1. [Qué necesitas](#1-qué-necesitas)
2. [La idea en 30 segundos](#2-la-idea-en-30-segundos)
3. [Paso a paso](#3-paso-a-paso)
4. [Qué significa cada estado](#4-qué-significa-cada-estado)
5. [Qué significa cada hallazgo](#5-qué-significa-cada-hallazgo)
6. [Opciones de la página](#6-opciones-de-la-página)
7. [Preguntas frecuentes](#7-preguntas-frecuentes)
8. [Para no tener falsos positivos](#8-para-no-tener-falsos-positivos)
9. [Lo que la herramienta no hace](#9-lo-que-la-herramienta-no-hace)
10. [Para quien mantiene el repositorio](#10-para-quien-mantiene-el-repositorio)

---

## 1. Qué necesitas

- **Google Chrome**, o un navegador basado en Chrome.
- Acceso a la web de **prueba** y a la de **producción**.
- Un **usuario equivalente** en los dos ambientes (los dos logueados, o los dos sin sesión).
- Saber qué **flujo** tocó el cambio (por ejemplo: login, home, checkout).

## 2. La idea en 30 segundos

```
Producción  (referencia estable) ──┐
                                   ├──►  Comparador  ──►  Qué falta, qué falla, qué cambió
Prueba      (con el cambio)      ──┘
```

1. Grabas lo que la web le pide al servidor en cada ambiente. Esa grabación es un archivo **HAR**.
2. Subes los dos archivos a la página.
3. La página empareja cada servicio de un ambiente con el del otro y te muestra solo lo que cambió.

---

## 3. Paso a paso

### Paso 1. Captura el HAR de producción

1. Abre la web de producción en Chrome e inicia sesión si hace falta.
2. Presiona **F12** (en Mac: **Cmd + Option + I**) y entra a la pestaña **Network**.
3. Marca **Keep log** (en versiones anteriores de Chrome se llama *Preserve log*) y **Disable cache**.
4. Haz clic en **⊘** para limpiar la lista.
5. Recarga la página (**Ctrl + R**, o **Cmd + R** en Mac) y recorre el flujo que tocó el cambio.
6. Exporta el archivo con el ícono de descarga **↓** de la barra de Network (**Export HAR**), o con clic derecho en la lista → **Save all as HAR (sanitized)**.

> [!TIP]
> Un HAR corto por flujo (`login.har`, `home.har`, `checkout.har`) es mejor que varios minutos de navegación: tiene menos ruido y los conteos salen más parejos.

### Paso 2. Captura el HAR de prueba

Repite el Paso 1 en el **workspace de prueba**, con el **mismo flujo**, los **mismos clics** y un **usuario equivalente**.

> [!IMPORTANT]
> Si en un ambiente recorres pantallas que en el otro no, sus servicios saldrán como “Falta” o “Nuevo” aunque no haya ningún problema.

### Paso 3. Abre la página y elige qué validas

![Selector “¿Qué estás validando?” y las tarjetas para subir los HAR de cada ambiente](guia-01-elegir-y-subir.png)

Arriba de todo eliges la dirección de la comparación:

| Opción | Cuándo usarla | Cuál es la referencia |
|---|---|---|
| **Prueba antes de desplegar** *(por defecto)* | El cambio está en prueba y todavía no pasa a producción. | Producción |
| **Producción tras el despliegue** | El cambio ya pasó a producción y quieres confirmar que quedó igual que en prueba. | Prueba |

Todo se marca respecto a la referencia. Por ejemplo, “Falta en prueba” significa que producción llama a ese servicio y prueba no.

### Paso 4. Sube los archivos

- Arrastra cada HAR a su tarjeta, o haz clic en la tarjeta para elegirlo.
- Puedes subir **varios archivos por lado**, juntos o de a uno, y se suman. Sube los mismos flujos en los dos lados.
- Si subes un archivo con un nombre que ya está, se agrega numerado: `archivo (1).har`. Si además es idéntico al anterior, la página te avisa para que no dupliques los conteos.
- Para quitar un archivo, usa la **×** que aparece al lado de su nombre.

> [!NOTE]
> Los archivos se leen **solo en tu navegador**: no se suben a ningún servidor.

¿Quieres probar antes de capturar? Pulsa **Ver ejemplo** y la página se llena con datos inventados.

### Paso 5. Lee el resumen

![Resumen: una frase con el veredicto, recuadros por estado, barra de colores y franja con las llamadas de cada ambiente](guia-03-resultado.png)

De arriba hacia abajo:

1. **La frase**: el veredicto en una línea. Por ejemplo, “2 servicios fallan o faltan en prueba, y 4 más cambiaron”.
2. **Los recuadros**: cuántos servicios hay en cada estado (Críticos, Revisar, Menores, Esperados, OK).
3. **La barra**: la misma información, en colores.
4. **La franja de llamadas**:
   - **Llamadas a servicios**: solo las llamadas a la API (XHR y Fetch) con respuesta, sin analítica. **Es la cifra que importa.**
   - **Solicitudes totales en cada HAR**: el mismo número que muestra el contador de Network. Es normal que no coincida entre ambientes.

### Paso 6. Revisa la tabla, en orden

![Tabla de servicios con filtros, buscador y botones para exportar](guia-04-tabla.png)

Por defecto la tabla muestra solo los servicios **con diferencias** (los OK quedan ocultos). Para ver todo, pulsa **Todos**; para encontrar un servicio, usa el buscador.

Revisa en este orden:

1. **Críticos**: cada uno necesita una explicación antes del pase.
2. **Revisar**: crúzalos con la lista de servicios que tocó desarrollo. Si el servicio está en la lista, es una diferencia esperada (Paso 7). Si no está, es un posible bug.
3. **Cantidad distinta**: importa si el servicio es parte del cambio o si se llama el doble (posible llamada duplicada).
4. **Lo demás**: el total del HAR y los Menores no deciden el pase.

**Toca una fila para ver su detalle:**

![Detalle de una fila: producción y prueba lado a lado, con el campo que falta en prueba](guia-05-detalle.png)

El detalle muestra los dos ambientes lado a lado: dominio, URL, status, llamadas, tiempos, los campos que faltan o sobran y, al final, la respuesta de cada lado. Todo eso sirve como evidencia para reportar un bug.

### Paso 7. Marca lo esperado

![Fila marcada como esperada, con su motivo escrito](guia-06-esperado.png)

Cuando una diferencia viene del cambio (por ejemplo, un servicio nuevo):

1. Pulsa **Marcar** en la última columna de la fila.
2. Escribe el **Motivo**. Por ejemplo: `HU-123: servicio nuevo del cambio de API`.

La fila pasa a **Esperados** y deja de contar como pendiente.

> [!WARNING]
> Las marcas no se guardan si cierras la página. Exporta la evidencia (Paso 8) antes de cerrarla.

### Paso 8. Exporta la evidencia

| Botón | Qué hace |
|---|---|
| **Descargar Excel** | Descarga un `.xlsx` con dos hojas: **Resumen** (totales y conteos) y **Servicios** (cada servicio, con filtros por columna). |
| **Copiar tabla (Excel)** | Copia la tabla que se ve para pegarla en una hoja de cálculo. |
| **Copiar resumen (Jira/Slack)** | Copia un texto con los pendientes y los esperados (con su motivo), listo para pegar. |

> [!IMPORTANT]
> **Listo para el pase = 0 Críticos y 0 por Revisar.**

---

## 4. Qué significa cada estado

| Estado | Qué significa | Qué hacer |
|---|---|---|
| **Crítico** | Algo se rompería con el pase. | Bloquea el pase hasta tener una explicación. |
| **Revisar** | Algo cambió y hay que confirmar si es intencional. | Cruzarlo con la lista de desarrollo y marcarlo como esperado o reportarlo. |
| **Menor** | Algo que puede ser ruido de la captura. | Solo reportarlo si se repite en otra captura. |
| **Esperado** | Una diferencia que ya confirmaste como parte del cambio. | Nada: ya tiene su motivo. |
| **OK** | Responde igual en los dos ambientes. | Nada. |

## 5. Qué significa cada hallazgo

Los ejemplos usan la opción **Prueba antes de desplegar**. Con la otra opción, “prueba” y “producción” se invierten.

| Hallazgo | Qué pasó | Qué hacer |
|---|---|---|
| **Falta en prueba** | Producción llama a este servicio y prueba no. | Confirmar si el cambio lo quitó a propósito. Si no, es bug. |
| **Error en prueba** | Prueba responde con error (4xx o 5xx) o no responde. | Reportarlo con la respuesta que muestra el detalle. |
| **Respuesta con errors** | Responde 200, pero el JSON trae una lista `errors`. Es típico de GraphQL (VTEX). | Tratarlo como un error. |
| **Sin Allow-Origin en prueba** | El OPTIONS no trae `Access-Control-Allow-Origin`, así que el navegador bloqueará la llamada real. | Revisar la configuración CORS. |
| **Status distinto** | Cambió el código de respuesta sin ser un error (por ejemplo, 200 → 204). | Confirmarlo con desarrollo. |
| **CORS distinto** | El servidor ya no permite métodos o cabeceras que antes aceptaba. | Confirmarlo con desarrollo. |
| **Bloqueado por el navegador** | Una extensión (Brave Shields, AdBlock) bloqueó la llamada. | Desactivar la extensión y capturar de nuevo. |
| **Respuesta distinta** | Faltan o sobran campos en el JSON de la respuesta. | Si **faltan** campos, es el mayor riesgo. Si son **nuevos**, casi nunca rompen nada. |
| **Request distinto** | Cambiaron los parámetros de la URL o los campos del body. | Confirmarlo con desarrollo. |
| **Nuevo en prueba** | Prueba llama a un servicio que producción no llama. | Suele ser parte del cambio: confirmarlo y marcarlo como esperado. |
| **Nº de llamadas distinto** | El servicio se llama más o menos veces. | Revisar si hay llamadas duplicadas. |
| **Falla también en producción** | El servicio ya fallaba antes del cambio. | No lo causó el cambio: reportarlo aparte si no está registrado. |
| **Más lento** | Prueba tarda más del doble y al menos 500 ms más. | Repetir la captura antes de reportarlo. |

## 6. Opciones de la página

![Opciones de la página](guia-02-opciones.png)

| Opción | Qué hace | Por defecto |
|---|---|---|
| **Solo servicios (XHR/Fetch)** / **Todo** | Compara solo las llamadas a la API, o todo lo que cargó la página (imágenes, scripts, estilos). | Solo servicios |
| **Ocultar analítica y terceros** | Deja fuera Google Analytics, Hotjar, OneSignal y similares. | Activado |
| **Incluir OPTIONS (preflight CORS)** | Compara también las consultas CORS que hace el navegador antes de algunas llamadas. | Activado |
| **Exigir el mismo nº de llamadas** | Si un servicio se llama distinto número de veces, sale como Revisar (si no, como Menor). | Activado |
| **Distinguir por dominio** | Trata como servicios distintos los que tienen la misma ruta en dominios diferentes. | Desactivado |
| **Ver ejemplo** | Carga datos inventados para probar la página. | — |
| **Limpiar** | Quita todos los archivos y las marcas. | — |

## 7. Preguntas frecuentes

**¿Por qué no coincide el número de solicitudes entre ambientes?**
El total del HAR incluye todo lo que cargó la página: imágenes, banners, analítica, el chat. Cambia con el scroll, el tiempo en la página y la caché. La cifra que importa es **Llamadas a servicios**.

**¿Se suben mis archivos a algún lado?**
No. La página los lee en tu navegador. Igual conviene exportar la versión *sanitized*, que quita cookies y tokens.

**Un servicio con IDs distintos en cada ambiente, ¿sale como dos servicios?**
No. La página reemplaza los IDs por `{n}`, así que `/customer/48213` y `/customer/90117` cuentan como `/customer/{n}`.

**¿Por qué un OPTIONS aparece en un solo ambiente?**
El navegador guarda los OPTIONS en caché y no siempre los repite. Por eso, si aparecen en un solo lado, salen solo como Menor y no se suman al conteo de llamadas.

**El botón Descargar Excel no hace nada.**
La primera vez necesita internet para cargar la librería de Excel. Si tu navegador bloquea la descarga, usa **Copiar tabla (Excel)** y pégala en una hoja.

**¿Compara los valores, como precios o textos?**
No. Compara la estructura: qué campos trae cada respuesta. Los valores se siguen validando en pantalla.

## 8. Para no tener falsos positivos

- **Mismo flujo, mismo tipo de usuario** en los dos ambientes.
- **Sin bloqueadores:** desactiva Brave Shields, AdBlock u otras extensiones en los dos sitios, o usa una ventana de incógnito sin extensiones.
- **Capturas cortas y limpias:** limpia Network con ⊘ antes de recargar y exporta apenas termines el flujo.
- **Confirma antes de reportar:** “Más lento” y “Nº de llamadas distinto” se confirman repitiendo la captura.

## 9. Lo que la herramienta no hace

- **No compara valores:** un precio o un texto equivocado con la misma estructura sale como OK.
- **No reemplaza las pruebas funcionales:** es un filtro rápido para saber dónde mirar.
- **Solo ve lo que capturaste:** un servicio de una pantalla que no recorriste no aparece.

---

## 10. Para quien mantiene el repositorio

**Archivos**

| Archivo | Qué es |
|---|---|
| `index.html` | La página completa. No necesita servidor ni instalación. |
| `README.md` | Esta guía. |
| `guia-01…06.png` | Las capturas que usa esta guía. Deben estar en la raíz, junto a `README.md`. |
| `.gitignore` | Evita que se suban archivos `.har` por error. |

**Publicar con GitHub Pages:** Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, carpeta `/ (root)` → Save. En uno o dos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

**¿No se ven las imágenes de esta guía?** Las capturas `guia-01…06.png` no están en la raíz del repositorio. Súbelas con **Add file → Upload files**, en la misma carpeta que `README.md`.

> [!CAUTION]
> Nunca subas archivos `.har` al repositorio: pueden traer tokens y datos de clientes.
