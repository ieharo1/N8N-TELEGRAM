# 🤖 N8N TELEGRAM - Chatbot con AI

Proyecto de automatización n8n para chatbot con IA desarrollado por **Isaac Esteban Haro Torres**.

---

## 📝 Descripción

Chatbot interactivo que recibe mensajes de Telegram, los envía a Google Gemini AI para procesamiento, y responde al usuario. Opcionalmente guarda el historial de conversación en Google Sheets.

---

## ✨ Características

- Trigger de mensajes entrantes en Telegram
- Integración con Google Gemini AI
- Respuestas formateadas en Markdown
- Guardado de historial en Google Sheets
- Completamente dockerizado con ngrok

---

## 🛠️ Stack Tecnológico

- n8n v2.6.1
- Docker
- Telegram Bot API
- Google Gemini AI
- Google Sheets

---

## 🚀 Uso

### 1. Configurar credenciales

El archivo `.env` ya está configurado. Asegúrate de tener:

- **Telegram Bot Token**: Obtener de @BotFather
- **Gemini API Key**: Obtener de Google AI Studio
- **Google Sheets** (opcional): Client ID y Secret

### 2. Levantar contenedor

```bash
docker-compose up -d
```

### 3. Acceder a n8n

- URL de ngrok: https://unpersuadable-joleen-ashen.ngrok-free.dev/

### 4. Configurar Webhook de Telegram

Una vez que n8n esté corriendo, configurar el webhook:

```bash
curl "https://api.telegram.org/bot<TU_BOT_TOKEN>/setWebhook?url=https://unpersuadable-joleen-ashen.ngrok-free.dev/webhook/telegram"
```

### 5. Importar flujo

1. En la UI de n8n, hacer clic en "Import from File"
2. Seleccionar el archivo `workflow.json`
3. Configurar las credenciales en n8n

---

## 📁 Estructura del proyecto

```
N8N TELEGRAM/
├── workflow.json      # Flujo de n8n
├── docker-compose.yml # Configuración Docker
├── .env               # Variables de entorno
└── README.md          # Este archivo
```

---

## 👨‍💻 Desarrollado por Isaac Esteban Haro Torres

**Ingeniero en Sistemas · Full Stack · Automatización · Data**

- 📧 Email: zackharo1@gmail.com
- 📱 WhatsApp: 098805517
- 💻 GitHub: https://github.com/ieharo1
- 🌐 Portafolio: https://ieharo1.github.io/portafolio-isaac.haro/

---

© 2026 Isaac Esteban Haro Torres - Todos los derechos reservados.
