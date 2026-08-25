# 📧 Email Digest

**Clasificación y resumen automático de correo con IA.**

Workflow autoalojado que revisa la bandeja de entrada cada 5 horas, decide qué correos
merecen atención y envía un único resumen por email y por Telegram.

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![OpenAI](https://img.shields.io/badge/GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Gmail](https://img.shields.io/badge/Gmail_API-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

---

## Contexto

La mayor parte del correo que llega a diario es ruido: newsletters, promociones y
notificaciones automáticas. Lo relevante queda mezclado con lo irrelevante, y detectarlo
obliga a abrir la bandeja varias veces al día.

A esto se suma que los filtros de Gmail fallan: correos legítimos acaban en spam sin
ningún aviso.

Este proyecto invierte la relación. En lugar de revisar el correo, el correo avisa.

---

## Qué hace

Cada 5 horas, el workflow:

1. **Recoge** hasta 100 correos recientes de Gmail, incluyendo spam y papelera
2. **Clasifica** cada uno con GPT-4o-mini: importancia y categoría
   (Personal, Finanzas, Trabajo, Seguridad, Comercio, Otro)
3. **Filtra** los que no son relevantes
4. **Corta la ejecución** si no queda ninguno, evitando digests vacíos
5. **Genera** un digest HTML con los correos agrupados por categoría y resumidos
6. **Envía** el digest por correo y una versión compacta a Telegram

Los correos urgentes se destacan visualmente y los recuperados de spam llevan etiqueta.

---

## Arquitectura

14 nodos encadenados en n8n:

```
┌────────────────────┐
│ Trigger programado │  Cada 5 horas
└────────┬───────────┘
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
│ Formatear emails  │  Code · normaliza y marca los de spam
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
│  Preparar digest  │  Code · inyecta la plantilla HTML en el prompt
└────────┬──────────┘
         │
┌────────▼──────────┐
│  Generar digest   │  GPT-4o-mini · resúmenes + HTML final
└────────┬──────────┘
         │
┌────────▼──────────┐
│   Extraer HTML    │  Code · limpia fences y resuelve $env
└────────┬──────────┘
         │
    ┌────┴─────┐
    │          │
┌───▼────┐ ┌───▼──────────────┐
│ Gmail  │ │ Code → Telegram  │
└────────┘ └──────────────────┘

              ⚠️ Error Workflow → Telegram
```

---

## Stack

| Componente | Tecnología |
|---|---|
| Orquestación | n8n (self-hosted) |
| Correo | Gmail API (OAuth2) |
| Clasificación y redacción | OpenAI GPT-4o-mini |
| Lógica | JavaScript (nodos Code) |
| Notificaciones | Telegram Bot API |
| Salida | HTML con estilos inline |
| Despliegue | Docker Compose · HTTPS |

---

## Decisiones técnicas

### Incluir spam y papelera en la búsqueda

Los filtros de Gmail no son infalibles y un correo importante mal clasificado pasa
desapercibido. El nodo usa `includeSpamTrash: true`, y el prompt de clasificación lleva
una instrucción explícita:

> *Si el email está en spam puede seguir siendo importante, evalúa el contenido no el folder.*

Cada correo arrastra un flag `en_spam` que llega hasta el digest final, para distinguir
los recuperados de los que entraron bien.

### Excluir los propios digests de la búsqueda

La query es `newer_than:5h -subject:"Digest" -in:sent`. Sin el `-subject:"Digest"`, cada
ejecución acabaría clasificando el digest generado en la anterior.

### Separar clasificación y redacción en dos llamadas

Son tareas con requisitos opuestos:

- **Clasificación**: `temperature: 0.1` y `response_format: json_object`. Necesita una
  salida determinista y parseable, no creatividad.
- **Generación**: temperatura por defecto, porque aquí sí interesa que los resúmenes
  estén redactados con naturalidad.

Pedir ambas cosas en un solo prompt daba resultados menos consistentes.

### Construir la plantilla HTML en un nodo Code

`Preparar digest` monta la plantilla completa y la inyecta dentro del system prompt, junto
con los bloques repetibles de categoría y de email. El modelo solo rellena huecos.

Dejar que el modelo genere el HTML libremente produce un diseño distinto en cada
ejecución. Con la plantilla fijada, el resultado es determinista.

### Estilos inline

Los clientes de correo ignoran las hojas de estilo externas y buena parte del CSS en
`<head>`. Los estilos inline son la única forma fiable de que el digest se vea igual en
Gmail, Outlook y móvil.

### Nodo IF antes de generar el digest

Si no hay correos importantes, la ejecución termina ahí. Ahorra tokens y evita mandar
digests vacíos, que acabarían siendo el mismo ruido que el sistema pretende filtrar.

### Limpiar los fences de markdown

Aunque el prompt pide HTML puro, el modelo envuelve la respuesta en ```` ```html ````
de vez en cuando. `Extraer HTML` los elimina antes del envío. Es defensivo, pero cuesta
tres líneas.

### Doble canal de salida

El email lleva el digest completo con formato. Telegram lleva una versión compacta con
asuntos y enlaces directos, más útil fuera del escritorio.

### Workflow de error independiente

Un fallo silencioso no se detecta hasta que el digest deja de llegar. Un workflow de error
separado recibe el evento y notifica por Telegram con el detalle.

> El *Error Workflow* global es una función de pago en n8n. En la edición Community se
> asigna por workflow, desde sus ajustes individuales.

### Reintentos en los nodos de OpenAI

La API devuelve errores 500 puntuales. Ambos nodos de LLM llevan `retryOnFail` con 3
intentos y 1 segundo de espera, de forma que los picos transitorios se resuelven solos sin
disparar una alerta falsa.

### Configuración fuera del workflow

El destinatario del digest y el chat de Telegram salen de variables de entorno, resueltas
en los nodos Code mediante `$env`. Los JSON del repositorio no contienen datos personales
ni credenciales.

---

## Limitaciones conocidas

- El resumen parte del **snippet de Gmail**, limitado a 300 caracteres. En correos largos
  solo refleja el inicio del mensaje.
- La clasificación depende del criterio del modelo y falla ocasionalmente con correos
  ambiguos.
- La ventana temporal está definida en dos sitios: el intervalo del trigger y el
  `newer_than:5h` de la query. Cambiar la frecuencia obliga a tocar ambos.
- El coste por ejecución escala con el volumen de correo recibido.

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

Rellenar el `.env`:

```env
DOMAIN=tu-dominio.com
OPENAI_API_KEY=sk-...
N8N_ENCRYPTION_KEY=<cadena aleatoria larga>
TIMEZONE=Europe/Madrid
TELEGRAM_CHAT_ID=<tu chat id>
DIGEST_EMAIL=tu-correo@gmail.com
```

Levantar el servicio:

```bash
docker compose up -d
```

Después, desde la interfaz de n8n:

1. Importar `workflows/Error workflow.json`
2. Importar `workflows/Email Digest.json`
3. Configurar las credenciales de Gmail (OAuth2), OpenAI y Telegram
4. Asignar el workflow de error en **Settings** del workflow principal
5. Activar el workflow

No hace falta editar ningún nodo: el destinatario y el chat de Telegram se leen del `.env`.
Esto requiere `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, ya incluido en el `docker-compose.yml`.

---

## Autor

**Igor Ostyak** — [igoor17.github.io](https://igoor17.github.io) · [GitHub](https://github.com/igoor17)
