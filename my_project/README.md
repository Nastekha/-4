markdown
# Math Utils

Простой Python-пакет для базовых статистических вычислений.

## Установка и настройка

### Создание виртуального окружения

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate

Windows:
python -m venv .venv
.venv\Scripts\activate

Установка зависимостей
С помощью pip:
pip install -r requirements.txt

С помощью Poetry:
poetry install

Тестирование
pytest

Сборка пакета
python -m build

После выполнения команды в папке dist/ появятся файлы пакета:

math_utils-0.1.0.tar.gz (sdist)

math_utils-0.1.0-py3-none-any.whl (wheel)