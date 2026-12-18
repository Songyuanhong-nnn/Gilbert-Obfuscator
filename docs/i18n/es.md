# Gilbert Obfuscator

<div align="center">

<img src="../banner.svg" alt="Gilbert Obfuscator" width="100%" />

**Desordena una imagen hasta hacerla irreconocible y restáurala en local con un clic.**
Curva de llenado de Gilbert · un solo archivo HTML · 1–100 pasadas · autodecodificación · decodificación de capturas · cero peticiones de red

[![License](https://img.shields.io/badge/license-MIT-FFC53D)](../../LICENSE)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](../ALGORITHM.md)

**Idiomas:**
[简体中文](../../README.md) · [English](../../README.en.md) · [日本語](../../README.ja.md) · [한국어](../../README.ko.md) ·
[Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Русский](ru.md) · [العربية](ar.md)

[Abrir la app](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [Sitio del proyecto](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [Manual (EN)](../USAGE.en.md) · [Algoritmo](../ALGORITHM.md)

</div>

---

## Qué es

Una herramienta **de un solo archivo HTML y totalmente local** para ofuscar y restaurar imágenes.

- Aplana los píxeles 2D en una secuencia 1D con una **curva de llenado de Gilbert** y aplica un desplazamiento fijo: la imagen parece destruida, pero es **reversible píxel a píxel**, sin contraseña ni red
- Ofuscar y restaurar son inversos exactos y se apilan **1–100 veces**: ofuscar k veces → restaurar k veces → original idéntico byte a byte
- Mismo algoritmo que [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/): a igual tamaño y sin recompresión, los resultados son **idénticos byte a byte y decodificables entre sí**
- **Autodecodificación**: ordena 201 candidatos (original + ofuscar 1–100 + restaurar 1–100) por nitidez y devuelve el más nítido
- **Decodificación de capturas**: localiza el bloque ofuscado dentro de una captura (ignora barras negras, texto, botones), lo recorta con los píxeles originales (sin escalar) y lo decodifica
- **Cero dependencias, cero peticiones de red**: toda la herramienta es un archivo HTML

## Funciones

| Módulo | Capacidad |
|---|---|
| Modo automático | Cadena 1 → 100 (ofuscar) y 1 → 100 (restaurar), 200 miniaturas; el paso inverso 100 restaura el 100 % |
| Autodecodificación | 201 candidatos ordenados por nitidez (MAD) |
| Decodificación de capturas | Detecta el bloque → recorta píxeles originales (sin escalar) → 1–100 pasadas → ajuste de bordes ±1/±2 px |
| Modo simple | Ofuscar N veces / restaurar N veces manualmente (N = 1–100) |
| Entrada | Arrastrar y soltar, selector de archivo, Ctrl+V; PNG / JPG / WebP |
| Salida | PNG sin pérdida: cuadro único, mejor resultado, bloque recortado, hoja de 4 columnas |
| Privacidad | Un archivo, cero dependencias, CSP bloquea toda conexión; la imagen nunca sale del equipo |

## Inicio rápido

1. Abre <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html> o clona el repositorio y haz doble clic en `index.html` (sin servidor, sin compilación, sin Internet).
2. Suelta una imagen (o pega una captura con Ctrl+V).
3. Elige: **Modo automático** / **Autodecodificación** / **Decodificación de capturas** / **Modo simple**.

> Por defecto «Original (sin escalar)»; solo se reduce si eliges manualmente 512 / 768 / 1024.

## Algoritmo (idéntico a xiaofanqiehunxiao.com)

```
u    = orden de visita de la curva de Gilbert (curva de Hilbert generalizada, longitud N = W × H)
L    = round((√5 − 1) / 2 × N)          # paso de la razón áurea ≈ 0,618 × N
ofuscar:   dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
restaurar: dst[u[s]] ← src[u[(s + L) mod N]]        # desplazamiento inverso
```

- Sin contraseña ni parámetros; cada pasada = un desplazamiento de L en la secuencia de la curva
- Inverso exacto píxel a píxel: k ofuscaciones → k restauraciones → idéntico byte a byte (verificado para k = 1…100)
- Nota: un bloque de Gilbert es una *imagen desplazada*, no ruido — los vecinos se conservan; por eso la nitidez usa MAD y la detección usa verificación por decodificación

## Índice de nitidez (MAD)

- MAD = diferencia absoluta media RGB entre píxeles adyacentes (horizontal + vertical), 0–255
- Puntuación = 100 × (1 − MAD / 255)
- Bloques > 250 000 píxeles se muestrean con paso 2 (mismo paso en ambos lados)
- La autodecodificación ordena los 201 candidatos por puntuación; una diferencia ≤ 0,01 se marca como «empatados»

## Decodificación de capturas

1. Color de fondo = mediana por canal de muestras de los cuatro bordes
2. Máscara de primer plano = |Δr| + |Δg| + |Δb| > 36
3. Proyección de filas segmentada a 0,35 × pico → proyección de columnas dentro de cada banda → rectángulos candidatos (6 mayores + imagen completa como reserva)
4. Cada candidato se **recorta con los píxeles originales (sin escalar)** y se prueba con 1–100 pasadas; gana el MAD más bajo
5. Éxito: k ≥ 1, MAD ≤ 70 y ≤ 80 % del MAD previo
6. Si no, ajuste ±1/±2 px en los bordes del mejor candidato

## Compatibilidad y límites

| Caso | Resultado |
|---|---|
| Imagen ofuscada a tamaño original (PNG sin pérdida) | ✅ restauración del 100 % |
| Salida de xiaofanqiehunxiao.com al mismo tamaño | ✅ decodificación mutua (ese sitio usa JPEG 0,95; posibles leves desviaciones de color) |
| Comprimida por WeChat / plataforma o escalada (incluidas capturas de una vista reducida) | ❌ correspondencia de píxeles destruida, irreversible |
| Captura con barras / texto / botones y bloque a 1:1 píxel | ✅ recorte + decodificación automáticos |
| Texto pegado a la imagen, fondo complejo | ⚠️ puede fallar la localización (la interfaz explica el motivo) |
| Imágenes enormes (sin escalar por defecto) | ⚠️ funciona pero es lento; elige un límite de 1024 si hace falta |

## Privacidad y sin conexión

- **Un archivo, cero dependencias**: sin CDN, sin fuentes externas, sin analítica
- CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'`
- Auditoría: 0 referencias http(s) externas; sin fetch / XHR / WebSocket / sendBeacon

## Autor y licencia

**Made by Banana (宋沅鸿)** · GitHub: <https://github.com/Songyuanhong-nnn> · Sitio: <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>

Licencia MIT, ver [LICENSE](../../LICENSE).
