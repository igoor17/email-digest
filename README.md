# 📧 Email Digest — Resumen de correo con IA

Automatización que revisa mi bandeja de entrada cada pocas horas, decide qué correos
merecen mi atención y me envía un resumen por email y por Telegram.

Construida sobre **n8n** autoalojado con Docker. En producción desde 2026, ejecutándose
cada 5 horas.

---

## El problema

La mayoría de lo que llega al correo es ruido: newsletters, promociones, notificaciones
automáticas. Lo importante se mezcla con lo irrelevante y hay que abrir la bandeja para
saber si ha pasado algo.

Además, los filtros de Gmail se equivocan: correos que sí importan acaban en spam sin que
te enteres.

Quería que el correo me avisara a mí, y no al revés.

---

## Qué hace

Cada 5 horas:

1. **Recoge** hasta 100 correos recientes de Gmail, incluyendo spam y papelera
2. **Clasifica** cada uno con GPT-4o-mini: decide si es importante y en qué categoría encaja
   (Personal, Finanzas, Trabajo, Seguridad, Comercio, Otro)
3. **Filtra** quedándose solo con los importantes
4. **Corta la ejecución** si no hay nada relevante — no envía digests vacíos
5. **Genera** un digest en HTML con los correos agrupados por categoría y un resumen de cada uno
6. **Envía** el digest al correo y un resumen compacto a Telegram

---

## Arquitectura

```
┌──────────────────┐
│  Trigger diario  │  Cada 5 horas
└────────┬─────────┘
         │
┌────────▼─────────┐
│  Calcular fecha  │  Code · construye la query de Gmail
└────────┬─────────┘
         │
┌────────▼─────────┐
│  Obtener emails  │  Gmail · máx. 100 · includeSpamTrash
└────────┬─────────┘
         │
┌────────▼──────────┐
│ Formatear emails  │  Code · normaliza y detecta flag de spam
└────────┬──────────┘
         │
┌────────▼──────────┐
│  Preparar prompt  │  Code · monta el prompt de clasificación
└────────┬──────────┘
         │
┌────────▼───────────┐
│ Clasificar emails  │  GPT-4o-mini · temp 0.1 · JSON mode
└────────┬───────────┘
         │
┌────────▼────────────┐
│ Filtrar importantes │  Code · cruza clasificación con originales
└────────┬────────────┘
         │
┌────────▼──────────┐
│ ¿Hay importantes? │  IF · corta si total = 0
└────────┬──────────┘
         │
┌────────▼──────────┐
│  Preparar digest  │  Code · inyecta plantilla HTML en el prompt
└────────┬──────────┘
         │
┌────────▼──────────┐
│  Generar digest   │  GPT-4o-mini · redacta resúmenes + HTML
└────────┬──────────┘
         │
┌────────▼──────────┐
│   Extraer HTML    │  Code · limpia fences de markdown
└────────┬──────────┘
         │
    ┌────┴────┐
    │         │
┌───▼───┐ ┌───▼──────────────┐
│ Gmail │ │ Code → Telegram  │
└───────┘ └──────────────────┘

              ⚠️ Error Workflow → Telegram
```

---

## Stack

| Componente | Tecnología |
|---|---|
| Orquestación | n8n (self-hosted, Docker) |
| Correo | Gmail API (OAuth2) |
| Clasificación y redacción | OpenAI GPT-4o-mini |
| Lógica | JavaScript (nodos Code) |
| Notificaciones | Telegram Bot API |
| Salida | HTML con estilos inline |
| Despliegue | Docker Compose · HTTPS |

---

## Decisiones técnicas

### Incluir spam y papelera en la búsqueda

Los filtros de Gmail no son infalibles. El nodo usa `includeSpamTrash: true` y el prompt
de clasificación incluye una instrucción explícita:

> *Si el email está en spam puede seguir siendo importante, evalúa el contenido no el folder.*

Cada correo lleva un flag `en_spam` que se propaga hasta el digest final.

### Excluir los propios digests de la búsqueda

La query es `newer_than:5h -subject:"Digest" -in:sent`. Sin el `-subject:"Digest"` el
workflow acabaría clasificando sus propios envíos en la siguiente ejecución.

### Dos llamadas al LLM en lugar de una

Clasificar y redactar son tareas distintas y se benefician de prompts distintos:

- **Clasificación**: `temperature: 0.1` y `response_format: json_object`, porque quiero
  una salida determinista y parseable, no creatividad.
- **Generación**: temperatura por defecto, porque aquí sí quiero que redacte resúmenes
  con naturalidad.

Pedir ambas cosas en una sola llamada daba resultados menos consistentes.

### Construir la plantilla HTML en un nodo Code

El nodo `Preparar digest` construye la plantilla completa y la inyecta dentro del system
prompt, junto con los bloques repetibles de categoría y de email. El modelo solo rellena
huecos.

Así el diseño es determinista entre ejecuciones: si dejara que el modelo inventara el
HTML, cada digest tendría un aspecto distinto.

### Estilos inline en el HTML

Los clientes de correo ignoran hojas de estilo externas y buena parte del CSS en `<head>`.
Los estilos inline son la única forma fiable de que el digest se vea igual en Gmail,
Outlook y móvil.

### Nodo IF antes de generar el digest

Si no hay correos importantes, la ejecución se corta ahí. Evita gastar tokens y, sobre
todo, evita mandar digests vacíos que acabarían siendo ruido.

### Limpiar los fences de markdown

Aunque el prompt pide HTML puro, el modelo a veces envuelve la respuesta en ```` ```html ````.
El nodo `Extraer HTML` los elimina antes de enviar. Es defensivo, pero barato.

### Doble canal de salida

El email lleva el digest completo con formato. Telegram lleva una versión compacta con
asuntos y enlaces, que es lo que miro cuando estoy fuera.

### Workflow de error independiente

Si el digest falla en silencio, no me entero hasta que echo de menos el correo. Un
workflow de error separado recibe el evento de fallo y me manda un mensaje de Telegram
con el detalle.

> El *Error Workflow* global es una función de pago en n8n. En el plan gratuito se asigna
> por workflow, desde sus ajustes individuales.

### Reintentos en los nodos de OpenAI

La API devuelve errores 500 puntuales. Ambos nodos de LLM tienen `retryOnFail` con 3
intentos y 1 segundo de espera, de forma que los picos transitorios se resuelven solos
sin generar una alerta falsa.

---

## Limitaciones conocidas

- El resumen se genera a partir del **snippet de Gmail**, limitado a 300 caracteres.
  En correos largos el resumen refleja solo el inicio del mensaje.
- La clasificación depende del criterio del modelo y falla ocasionalmente con correos
  ambiguos.
- La ventana temporal está escrita a mano en dos sitios (el intervalo del trigger y el
  `newer_than:5h` de la query). Cambiar la frecuencia obliga a tocar ambos.
- El coste por ejecución escala con el volumen diario de correo.

---

## Posibles mejoras

- Recuperar el cuerpo completo del correo en lugar del snippet
- Parametrizar la ventana temporal vía variable de entorno
- Marcar como leídos los correos ya incluidos en un digest
- Métricas de volumen por categoría a lo largo del tiempo

---

## Instalación

**Requisitos:** Docker, Docker Compose, un dominio con HTTPS, cuenta de Google, API key de
OpenAI y un bot de Telegram.

```bash
git clone https://github.com/igoor17/email-digest.git
cd email-digest
cp .env.example .env
```

Rellena el `.env`:

```env
DOMAIN=tu-dominio.com
OPENAI_API_KEY=sk-...
N8N_ENCRYPTION_KEY=<cadena aleatoria larga>
TIMEZONE=Europe/Madrid
TELEGRAM_CHAT_ID=<tu chat id>
DIGEST_EMAIL=tu-correo@gmail.com
```

Levanta el servicio:

```bash
docker compose up -d
```

Después, desde la interfaz de n8n:

1. Importa `workflows/Error workflow.json` y anota su ID
2. Importa `workflows/Email Digest.json`
3. Configura las credenciales de Gmail (OAuth2), OpenAI y Telegram
4. En **Settings** del workflow principal, asigna el workflow de error
5. Activa el workflow

El destinatario del digest y el chat de Telegram salen del `.env` vía `$env`, así que no
hay que tocar los nodos. Esto requiere `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, que ya viene
puesto en el `docker-compose.yml`.

> El `.env` está en `.gitignore`. Los JSON de los workflows contienen referencias a
> credenciales, no las credenciales en sí.

---

## Autor

**Igor Ostyak** — [igoor17.github.io](https://igoor17.github.io) · [GitHub](https://github.com/igoor17)
