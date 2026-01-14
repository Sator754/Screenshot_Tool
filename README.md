# Screenshot Tool (PySide6) — упрощённый аналог Lightshot

Утилита для создания и аннотирования скриншотов:
- запуск в фоне;
- трей-иконка;
- глобальный хоткей `Ctrl+Shift+Z` (настраивается в `config.json`);
- выделение области на затемнённом fullscreen overlay;
- короткий звук + flash выбранной области;
- редактор аннотаций (QGraphicsView/QGraphicsScene):
  - Стрелка
  - Прямоугольник
  - Текст
  - Undo/Redo через QUndoStack
- сохранение PNG в папку из конфигурации + копирование в буфер обмена.

---

## 1) Установка зависимостей

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

---

## 2) Запуск приложения

```bash
python main.py
```

После запуска приложение живёт в трее.
- «Сделать скриншот»
- «Выход»
- Горячая клавиша: `Ctrl+Shift+Z` (по умолчанию)

---

## 3) Конфигурация

`config.json`:

```json
{
  "save_dir": "C:/Screenshots",
  "hotkey": "ctrl+shift+z",
  "play_sound": true
}
```

---

## 4) Сборка в один exe через PyInstaller

Установите pyinstaller:

```bash
pip install pyinstaller
```

Сборка:

```bash
pyinstaller --onefile --windowed --icon resources/icon.ico main.py
```

Готовый exe будет в папке `dist/`.

> Для корректной работы иконки убедитесь, что `resources/icon.ico` существует и является валидным ICO.

---

## 5) Автозапуск через Startup

Создайте `.bat` файл, например `screenshot_tool_startup.bat`:

```bat
@echo off
start "" "C:\Path\To\dist\main.exe"
```

Положите его в папку автозагрузки Windows:

`Win + R` → `shell:startup`
