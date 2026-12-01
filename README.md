# Encuesta: cambio de dólares online

Web estática (HTML, CSS y JavaScript, sin dependencias) para aplicar la encuesta de la tesis
*Factores que influyen en la intención de uso de recursos online en el mercado de cambio de
dólares de los millennials de Lima Moderna*.

Las respuestas se envían al **Google Form original**, así que llegan a la misma hoja de
respuestas que el formulario. No hay base de datos ni servidor propio.

## Archivos

| Archivo | Qué hace |
|---|---|
| `index.html` | Página de la encuesta |
| `app.js` | Flujo de preguntas, filtros y envío a Google Forms |
| `config.js` | IDs de los formularios, ítems, sorteo y Google Tag Manager |
| `styles.css` | Estilos (misma paleta de las piezas de LinkedIn e Instagram) |
| `bases.html` | Bases del sorteo |

## Antes de publicar

1. El registro del sorteo ya está conectado al Google Form "Sorteo US$ 100 – Encuesta dólares" (bloque `sorteo` de `config.js`). Aparece solo al terminar la encuesta y guarda los
   datos en ese formulario aparte, para que las respuestas sigan siendo anónimas.
2. Pega el ID de tu contenedor de Google Tag Manager en `gtmId` (`config.js`). El Pixel de
   Meta se configura dentro de GTM con estos eventos del `dataLayer` (ninguno incluye
   respuestas ni datos personales):

   | Evento | Cuándo ocurre | Evento sugerido en Meta |
   |---|---|---|
   | `survey_start` | Acepta el consentimiento y pulsa "Comenzar" | `ViewContent` |
   | `survey_screened_out` | Queda fuera por un filtro (`screen_reason`) | Evento personalizado `SurveyScreenedOut` |
   | `survey_complete` | Envía la encuesta completa | `Lead` |
   | `raffle_signup` | Se registra en el sorteo | `CompleteRegistration` |

   Todos los eventos incluyen `traffic_source`, tomado de `?utm_source=` en el enlace (por ejemplo,
   `?utm_source=whatsapp` en el enlace que se envía por WhatsApp). Sin parámetro, vale `directo`.

> Si cambias preguntas u opciones en el Google Form, actualiza `config.js`: los valores
> enviados deben coincidir exactamente con las opciones del formulario.

## Probar en local

```bash
python3 -m http.server 5173
```

Abre http://localhost:5173.

## Publicar en Vercel desde GitHub

1. Crea un repositorio en GitHub y sube esta carpeta:
   ```bash
   git init
   git add .
   git commit -m "Encuesta web"
   git branch -M main
   git remote add origin https://github.com/<tu-usuario>/<tu-repo>.git
   git push -u origin main
   ```
2. En vercel.com → **Add New… → Project** → importa el repositorio.
3. Framework Preset: **Other**. No necesita comando de build ni carpeta de salida.
4. **Deploy**. Cada `git push` a `main` vuelve a publicar la web.
