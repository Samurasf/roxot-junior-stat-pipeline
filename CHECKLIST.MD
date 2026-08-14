# Проверка исправлений

## 1. Исправленный фильтр placement_id в API дневной статистики
Запрос без фильтра:
curl "http://127.0.0.1:18080/api/daily-stats?date=2026-08-07"

Ожидаемый результат:
Статус 200, placement_id = missing_placement
Возвращаются все данные за указанную дату, показываются данные по всем placement

Запрос с фильтром:
curl "http://127.0.0.1:18080/api/daily-stats?date=2026-08-07&placement_id=placement-video-main"

Ожидаемый результат:
Статус 200, placement_id = placement-video-main
Возвращаются все данные по указанному placement за указанную дату.


## 2. Идемпотентность функции агрегации дневной статистики

Два раза вызвать:

docker compose exec php php bin/console aggregate:daily 2026-08-07
docker compose exec php php bin/console aggregate:daily 2026-08-07

В базе данных в таблице 'daily_stats' не увеличивается количество строк после повторного запуска, аналогично можно проверить на странице панели.


## 3. Проверка расчета бизнес дня в правильном timezone

APP_TIMEZONE = Europe/Moscow
При запуске агрегации за '2026-08-07' выбираются данные с '07.08.2026 00:00:00' по '08.08.2026 00:00:00' по московскому времени.
В UTC этот интервал соответсвует '2026-08-06 21:00:00' - '2026-08-07 21:00:00'.


## 4. Прием событий в Go-сервисе

### 4.1 Неизвестный или пустой placement не попадает в 'raw_stats'

Для проверки неизвестного placement выполнить запрос:
curl "http://127.0.0.1:17011/stat?placement=placement-test&actionType=impression&price=12.34&requestId=req-1"
Ожидаемый результат: status: error(unknown_placement)

Для проверки пустого placement выполнить запрос:
curl "http://127.0.0.1:17011/stat?placement=&actionType=impression&price=12.34&requestId=req-1"
Ожидаемый результат: status: error(placement_is_null)

Для проверки правильного placement выполнить запрос:
curl "http://127.0.0.1:17011/stat?placement=placement-video-main&actionType=impression&price=12.34&requestId=req-1"
Ожидаемый результат: StatusCode: 202(Accepted)

### 4.2 Неизвестный actionType не попадает в raw stats;

Для проверки неизвестного actionType выполнить запрос:
curl "http://127.0.0.1:17011/stat?placement=placement-video-main&actionType=subscribe&price=12.34&requestId=req-1"
Ожидаемый результат: status: error(action_type_is_unknown)

Для проверки правильного actionType выполнить запрос:
curl "http://127.0.0.1:17011/stat?placement=placement-video-main&actionType=click&price=12.34&requestId=req-1"
Ожидаемый результат: StatusCode: 202(Accepted)

### 4.3 price=12.34 сохраняется как 1234 cents;

Выполнить любой правильный запрос из пункта 4.1-4.2.
Ожидаемый результат: в базу данных в поле 'cents' сохранится значение '1234'.

### 4.4 Сервис возвращает понятные HTTP-коды на плохие запросы;

Выполнить любой запрос из пункта 4.1-4.2, в зависимости от результата вернется соответсвутющий HTTP-код, поясняющий ошибку в запросе.

### 4.5 После исправления seed:demo-events не кладет плохие demo-события в raw_events.

Выполнить любой неправильный запрос из пункта 4.1-4.2, во время проверки при нахождении ошибки - программа отклоняет этот запрос и останавливается, данные не добавляются в базу данных.

