# 🖼️ Vision Bot — система компьютерного зрения на n8n

**Стек:** n8n, JavaScript, REST API, Hugging Face / Cloudflare AI

**Лицензия:** MIT

---

## 📌 О проекте

Production-ready пайплайн компьютерного зрения, построенный на n8n. Система принимает изображения по URL, обрабатывает их и возвращает описание или список обнаруженных объектов.

## 🚀 Быстрый старт

### 1. Импорт workflow

Скачай файл `workflow.json` и импортируй его в n8n.

### 2. Тестирование

```bash
curl -X POST https://your-n8n-domain.com/webhook/vision-detect \
  -H "Content-Type: application/json" \
  -d '{"image_url": "https://ultralytics.com/images/zidane.jpg"}'
