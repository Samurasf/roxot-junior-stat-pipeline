## 1. Исправление фильтра placement_id в API дневной статистики

### Что было сломано:
Запрос '/api/daily-stats?date=2026-08-07&placement_id=placement-video-main' передавал параметры из $_GET в 'StatsRepository::findDailyStats()'
В методе findDailyStats() при проверке наличия фильтра использовался параметр '$query[placement]', вместо '$query[placement_id]'.
Из за этого, фильтр просто напросто не работал.

### Как исправлено:
В методе был заменен параметр с 'placement' на 'placement_id'
До исправления код проверки выглядел так:

if (!empty($query['placement'])) {
            $where[] = 'ds.placement_id = :placement_id';
            $params['placement_id'] = $query['placement'];
}

После исправления, код стал выглядеть вот так:

if (!empty($query['placement_id'])) {
            $where[] = 'ds.placement_id = :placement_id';
            $params['placement_id'] = $query['placement_id'];
} 

### Как проверялось:

Был отправлен запрос "curl "http://127.0.0.1:18080/api/daily-stats?date=2026-08-07&placement_id=placement-video-main" и в ответ мы получили "placement_id":"placement-video-main".

Также проверен выбор фильтра на самой странице. При выборе конкретного placement, в таблицу выводятся только соответстсвующие ему данные.