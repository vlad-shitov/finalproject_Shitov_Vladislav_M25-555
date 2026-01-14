# My database

Симулятор онлайн-биржи, осень 2025 год.

---

## Содержание

- [Описание](#-описание)
- [Установка и запуск](#-установка-и-запуск)
- [Управление](#-управление)
- [Запись Asciinema](#-запись-asciinema)

---

## Описание

Симулятор онлайн-биржи, осень 2025 год.

---

## Установка и запуск

Проект использует [Poetry](https://python-poetry.org/) для управления зависимостями и виртуальным окружением.

### Требования
- Python ≥ 3.12
- Poetry ≥ 2.2

### Шаги

1. **Клонируйте репозиторий**
   ```bash
   git clone https://github.com/vlad-shitov/finalproject_Shitov_Vladislav_M25-555
   ```

2. **Задать ключ доступа к бирже**
   
   В файле корневой папки с названием ```.env``` необходимо создать переменную EXCHANGERATE_API_KEY которая содержит в себе персональный API-ключ. Ключ можно получить бесплатно, пройдя регистрацию на сайте https://www.exchangerate-api.com/.

   Содержимое файла:
   ```text
   EXCHANGERATE_API_KEY=key_example
   ```

3. **Активируйте виртуальное окружение и запустите**
   ```bash
   make install
   make package-install
   make build
   make project
   ```

---

## Управление
Список команд:
   1) Регистрация пользователя: register --username <str> --password <str>
   2) Авторизация пользователя: login --username <str> --password <str>
   3) Показать портфолио пользователя в базовой валюте: show-portfolio
   4) Показать портфолио пользователя в кастомной валюте: show-portfolio --base <str>
   5) Купить валюту: buy --currency <str> --amount <float>
   6) Продать валюту: sell --currency <str> --amount <float>
   7) Получить текущий курс: get-rate --from <str> --to <str>
   8) Получить актуальные курсы валют: update-rates
   9) Показать список актуальных курсов: show-rates
   10) Показать N самых дорогих валют: show-rates --top <int>
   11) Показать курс конкретной валюты: show-rates --currency <str>

Пример работы
   ```
   make project  
   poetry run project 
   Регистрация пользователя: register --username <str> --password <str>
   Авторизация пользователя: login --username <str> --password <str>
   Показать портфолио пользователя в базовой валюте: show-portfolio
   Показать портфолио пользователя в кастомной валюте: show-portfolio --base <str>
   Купить валюту: buy --currency <str> --amount <float>
   Продать валюту: sell --currency <str> --amount <float>
   Получить текущий курс: get-rate --from <str> --to <str>
   Получить актуальные курсы валют: update-rates
   Показать список актуальных курсов: show-rates
   Показать N самых дорогих валют: show-rates --top <int>
   Показать курс конкретной валюты: show-rates --currency <str>
   Введите команду: register --username vladislav --password 12345
   Пользователь vladislav зарегистрирован. 
   Введите команду: login --username vladislav --password 12345
   Вы вошли как vladislav
   Введите команду: show-portfolio
   Кошельков нет
   Введите команду: buy --currency BTC --amount 9
   - BTC: было 0.0 → стало 9.0
   Оценочная стоимость покупки: 876258.0 USD
   INFO 2026-01-14 22:29:28.114322 BUY {} result=OK
   Введите команду: show-portfolio
   - BTC: 9.0  → 876258.0 USD
   ИТОГО: 876258.0 USD
   Введите команду: sell --currency BTC --amount 1
   Продажа выполнена: 1.0 BTC по курсу 97362 USD/BTC
   Изменения в портфеле:
   - BTC: было 9.0 → стало 8.0
   Оценочная выручка: 97362.0 USD
   INFO 2026-01-14 22:29:43.501273 SELL {} result=OK
   Введите команду: show-portfolio
   - BTC: 8.0  → 779104.0 USD
   - USD: 97362.0  → 97362.0 USD
   ИТОГО: 876466.0 USD
   Введите команду: update-rates
   Update successful. Total rates updated: 6. Last refresh: 2026-01-14 22:30:20.536314
   Введите команду: show-rates
   Rates from cache (updated at 2026-01-14T22:30:20):
   +---------+-------------+
   |   Pair  |     Rate    |
   +---------+-------------+
   | BTC_USD | 97388.00000 |
   | ETH_USD |  3362.77000 |
   | EUR_USD |   1.16509   |
   | GBP_USD |   1.34409   |
   | RUB_USD |   0.01269   |
   | SOL_USD |  146.87000  |
   +---------+-------------+
   Введите команду: exit
   ```

---

## Запись Asciinema
[![asciicast](session.cast)