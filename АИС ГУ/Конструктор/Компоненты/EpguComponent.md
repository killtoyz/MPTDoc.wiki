**Версия:** 1.0
**Дата актуализации:** 26.06.2025

---
## Реализация в конфигурационном файле
#### EpguStatusAutoConfig
```
{
	"class": "EpguStatusAutoConfig",
	"code": "EpguComponent",
	"name": "Отправка уведомления о том, что заявление принято к рассмотрению",
	"techCode": 6,
	"cancelAllowed": true
}
```
#### EpguStatusConfig
```
{
	"class": "EpguStatusConfig",
	"code": "EpguComponent",
	"name": "Отправьте уведомление об отказе",
	"techCode": 4,
	"comment": "Уважаемый заявитель!\n Направляем уведомление об отказе",
	"cancelAllowed": true
}
```
## Функция
Отправка запроса на ЕПГУ

> ```
> Для того, чтобы заявитель видел на каком этапе обработки находится его текущее заявление системой отправляются запросы по этому заявлению на ЕПГУ. Запрос позволяет "двигать" заявление по [статусной модели](https://info.gosuslugi.ru/articles/%D0%A1%D1%82%D0%B0%D1%82%D1%83%D1%81%D1%8B_%D0%B7%D0%B0%D1%8F%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B9/) в рамках ЕПГУ
> ```
## Поля, записываемые в контекст

- **Бизнес-данные**
    -
- **Технические**
    -

## Зависимости
- 

## Пример использования
Инициализация запроса на ЕПГУ по кнопке "Отправить" компонента
```
"userRejectEpguNotice": {
	"metadata": {
	"name": "Уведомление об отказе",
	"stage": "Заявления в работе",
	"components": [
	  {
		"class": "EpguStatusConfig",
		"code": "EpguComponent",
		"name": "Отправьте уведомление об отказе",
		"techCode": 4,
		"comment": "Уважаемый заявитель!\n Направляем уведомление об отказе"
	  }
	]
	}
},
```

Автоматическая отправка запроса на ЕПГУ
```
"start": {
  "metadata": {
	"name": "Новое заявление",
	"stage": "Черновик",
	"autoGoAhead": true,
	"components": [
	  {
		"class": "SedoConfig",
		"code": "SedoComponent",
		"name": "Регистрация заявления в СЭДО"
	  },
	  {
		"class": "EpguStatusAutoConfig",
		"code": "EpguComponent",
		"name": "Отправка уведомления о том, что заявление принято к рассмотрению",
		"techCode": 6,
		"cancelAllowed": true
	  }
	]
  }
},
```