---
title: Qwen Image Multiple Angles 3D Camera
emoji: 🎥
colorFrom: indigo
colorTo: purple
sdk: gradio
sdk_version: 6.2.0
app_file: app.py
pinned: false
---

# Qwen Image Edit 2511 - 3D Camera Control

Управление углами камеры в изображениях с помощью 3D-интерфейса.

## Быстрый старт

```bash
# Запустите мастер настройки (установка + квантизация + запуск)
python setup.py
```

Или пошагово:

## � Установка
### Автоматическая установка (рекомендуется)
```bash
python install_deps.py
```

### Ручная установка```bash
# Клонируйте репозиторий
git clone <repository-url>
cd qwen-image-edit

# Установите зависимости
pip install -r requirements.txt

# Для CUDA (рекомендуется)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

## 🧪 Тестирование

Перед запуском проверьте bitsandbytes:
```bash
python test_bnb.py
```

### Квантизированная версия (4-bit)

Для ускорения инференса и уменьшения использования памяти:

1. **Установите зависимости:**
```bash
pip install -r requirements.txt
```

2. **Запустите квантизацию модели:**
```bash
python quantize_4bit_bnb.py
```
Это создаст папку `Qwen-Image-Edit-2511-4bit-bnb` с квантизированной моделью.

3. **Запустите приложение:**
```bash
python app.py
```

Приложение автоматически обнаружит квантизированную модель и использует её.

## ⚙️ Квантизация

- **quantize_4bit.py** - квантизация с torchao
- **quantize_4bit_bnb.py** - квантизация с bitsandbytes (рекомендуется)

Квантизированная модель:
- Занимает в 4 раза меньше памяти
- Работает быстрее на GPU
- Сохраняет качество генерации

## 🎮 Использование

1. Загрузите изображение
2. Используйте 3D-интерфейс для настройки камеры:
   - 🟢 **Azimuth** - горизонтальный поворот
   - 🩷 **Elevation** - вертикальный угол
   - 🟠 **Distance** - расстояние до объекта
3. Нажмите "🚀 Generate"

Check out the configuration reference at https://huggingface.co/docs/hub/spaces-config-reference
