# Publicación automática — instrucciones para la tarea programada

Esta tarea corre dos veces al día (mañana y tarde, hora del centro de México, la misma de Campeche) y publica en despiertacampeche.com.

## 1. Buscar las noticias
- Busca en la web las noticias más importantes de las últimas 12 horas en el estado de Campeche (San Francisco de Campeche, Ciudad del Carmen, Champotón, Escárcega, Calkiní, Hecelchakán, Hopelchén, Calakmul, Candelaria, Palizada, Tenabo, Seybaplaya y Dzitbalché), en México y en el mundo.
- Prioridad: Campeche > Carmen > Nacional > Política > Economía > Internacional > Deportes > Entretenimiento > Tecnología > Educación.
- Medios locales: Tribuna Campeche, Por Esto! Campeche, Novedades Campeche, Diario de Yucatán (sección Campeche), La Jornada Maya, Sur de Campeche, Expreso Campeche, Campeche HOY, Ciudad del Carmen.com.mx y los comunicados del Gobierno del Estado, la Fiscalía, la SEDUC, Protección Civil y los ayuntamientos. Para lo nacional e internacional: Uno TV, Infobae México, Milenio, El Universal, La Jornada, El Financiero, Expansión y EFE.
- Abre cada nota para confirmar los datos.
- Antes de escribir, lee los títulos de `content/notas/` de los últimos 2 días y **no repitas** una nota que ya existe. Si un tema avanzó, escribe una nota nueva con el dato nuevo.

## 2. Escribir 20 notas
Crea **exactamente 20** archivos nuevos en `content/notas/`, uno por nota, con nombre `AAAA-MM-DD-titular-en-minusculas-con-guiones.json` (máximo 70 caracteres después de la fecha) y este formato:

```json
{
  "titulo": "Titular claro, en tus palabras",
  "seccion": "campeche",
  "fecha": "2026-10-21T06:20",
  "resumen": "Dos o tres frases con los hechos: qué pasó, dónde, cifras y quién lo dijo.",
  "cuerpo": "",
  "imagen_tema": "catedral",
  "imagen": "",
  "credito": "",
  "fuentes": [{ "medio": "Tribuna Campeche", "enlace": "https://..." }],
  "destacada": false,
  "autor": "Redacción"
}
```

Reglas:
- `seccion`: campeche, carmen, nacional, politica, economia, internacional, entretenimiento, tecnologia, educacion o deportes. **Al menos 8 de las 20 deben ser de Campeche** (secciones `campeche` o `carmen`, o temas del estado en `politica`, `economia`, `educacion` o `deportes`), y al menos 2 de `carmen`.
- Usa `carmen` para el municipio de Carmen: Ciudad del Carmen, Isla Aguada, Sabancuy, Atasta, la Laguna de Términos y la actividad petrolera de Pemex en la isla.
- `fecha`: la hora de la ejecución en Campeche (tiempo del centro). Usa minutos distintos para conservar el orden de importancia (la más importante con la hora más reciente).
- Marca `"destacada": true` en las 4 más importantes. Al menos 2 de ellas deben ser de Campeche.
- `imagen_tema`: una de las claves de `assets/imagenes.js` que corresponda al tema (lugar o asunto). Si ninguna encaja, usa `catedral` para la capital, `carmen` para Ciudad del Carmen o `zocalo` para el país.
- **Redacta todo con tus propias palabras.** No copies frases de los medios; como máximo, una cita breve (menos de 15 palabras) entre comillas si la frase exacta importa.
- **No inventes datos.** Cada cifra, nombre o fecha debe estar en la fuente enlazada. Si una fuente solo da el titular, escribe una nota breve con eso.
- Cada nota lleva al menos una fuente con su enlace real.
- Temas delicados (violencia, salud, política): tono neutral, sin adjetivos ni opiniones. En notas policiacas no publiques nombres de víctimas menores de edad.

## 3. Actualizar los datos del día
Edita `content/hoy.json` (mismo formato que ya tiene):
- `fecha` ("Miércoles 21 de octubre de 2026") y `actualizado` (hora).
- `clima`: máxima, mínima y pronóstico de San Francisco de Campeche (SMN / Conagua, o la nota del clima de los medios locales). `ahora` solo si encuentras la temperatura actual; si no, déjalo vacío y se muestra la máxima. `carmen_max` y `carmen_min` para Ciudad del Carmen si hay dato. En `filas`, datos útiles como probabilidad de lluvia, viento, frente frío o norte, oleaje, puertos cerrados a la navegación menor (Capitanía de Puerto) o temporada de huracanes (`ok` verde, `warn` amarillo, `bad` rojo).
- `carreteras`: solo tramos o puentes con reporte del día (Guardia Nacional Carreteras, Capufe, SICT, Protección Civil): cierres, obras, accidentes o bancos de niebla en la Campeche-Mérida, Campeche-Champotón, Champotón-Escárcega, Escárcega-Chetumal, Ciudad del Carmen-Villahermosa, Puente de la Unidad o Puente El Zacatal. Si no hay reportes, deja la lista vacía y el panel no aparece.
- `indicadores`: dólar (cierre o cotización del día) y precio promedio de Magna, Premium y Diésel en Campeche.
- `agenda`: eventos, trámites o actividades del día o de los próximos días en el estado.
- Si no encuentras un dato, deja el anterior o quita la fila; no lo inventes.

## 4. Revisar y publicar
1. Ejecuta `node scripts/build.mjs`. Si marca errores, corrígelos.
2. Confirma que hay 20 archivos nuevos y que ninguno repite una nota anterior.
3. Haz commit en `main` con el mensaje `Noticias del AAAA-MM-DD (mañana|tarde)` y push. Netlify publica solo.
4. Envía al usuario un mensaje corto: cuántas notas se publicaron, los 4 titulares destacados y cualquier problema.
