# Лабораторная работа № 8: конвейер непрерывной поставки

[![CI](https://github.com/maxgrixti/rpp-lab8-ci/actions/workflows/ci.yml/badge.svg)](https://github.com/maxgrixti/rpp-lab8-ci/actions/workflows/ci.yml)

Функция `final_price(amount)` из `app/discount.py` возвращает сумму заказа со скидкой:

| Сумма заказа | Результат |
|---|---|
| 0 и меньше | исключение `ValueError` |
| от 1 до 4999 ₽ | сумма без изменений |
| от 5000 ₽ | сумма минус 5 %, округление вниз до рубля |

Пример: `final_price(5000)` возвращает `4750`.

## Конвейер

Файл `.github/workflows/ci.yml` запускается на `pull_request` и на `push` в ветку `main`.
Три job выполняются параллельно и независимо:

| Job | Команда |
|---|---|
| `lint` | `ruff check .` |
| `tests` | `pytest` |
| `audit` | `pip-audit -r requirements.txt` |

## Локальный запуск (Python 3.12)

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
ruff check .
pytest
pip-audit -r requirements.txt
```

Linux и macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ruff check .
pytest
pip-audit -r requirements.txt
```
