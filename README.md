# Project_template

# Задание 1. Анализ и планирование

### 1. Описание функциональности монолитного приложения

**Управление отоплением:**

- Пользователи могут включать\выключать, просматривать инф. об отоплении в своих домах.
- Система поддерживает добавление, обновление, удаление датчиков (темп., локация, и тд)

**Мониторинг температуры:**

- Пользователи могут мониторить температуру в доме.
- Система поддерживает запросы температуры по локации или датчику. 

### 2. Анализ архитектуры монолитного приложения

**Описание архитектуры:**
БД - postgres:16
Язык - Golang
Монолит
Взаимодействие - синх. (REST)

Взаимодействие между компонентами -
Контроллеры - Принимает запросы пользователей и маршрутизирует на хендлеры сенсоров
Обработчики сенсоров - CRUD работа с бд, запрос данных о температуре по rest во внешней системе

### 3. Определение доменов и границы контекстов

Домены: 
- Умный дом
  Поддомены:
  - Управление датчиками
    Контекст:
    - Датчики  
  - Мониторинг температуры
    Контекст:
      - Температура

### **4. Проблемы монолитного решения**

- Сложность масштабирования
- Высокая связность между компонентами
- Развертывание потребует общего редеплоя (остановка приложения на опр.время)

### 5. Визуализация контекста системы — диаграмма С4
 

```markdown
[Контекст текущего решения](https://github.com/forshn/diagram/blob/main/diagrams/context/warmhouse/C4_Context_Current.png)
```

# Задание 2. Проектирование микросервисной архитектуры

**Диаграмма контейнеров (Containers)**
```markdown
[Диаграмма контейнеров](https://github.com/forshn/diagram/blob/main/diagrams/container/warmhouse/C4_Container.png)
```

**Диаграмма компонентов (Components)**

```markdown
[Диаграмма компонентов, сервис заданий](https://github.com/forshn/diagram/blob/main/diagrams/component/warmhouse/C4_Component_TaskService.png)
```

```markdown
[Диаграмма компонентов, сервис сценариев](https://github.com/forshn/diagram/blob/main/diagrams/component/warmhouse/C4_Component_ScenarioService.png)
```

**Диаграмма кода (Code)**

```markdown
[Тайм сиквенс диаграмма сервис заданий](https://github.com/forshn/diagram/blob/main/diagrams/code/warmhouse/C4_Code_TaskService_Sequence_Simple.png)
```
# Задание 3. Разработка ER-диаграммы

```markdown
[ER-Диаграмма user-service](https://github.com/forshn/diagram/blob/main/diagrams/er/warmhouse/ER_UserService.png)
```

```markdown
[ER-Диаграмма sensor-service](https://github.com/forshn/diagram/blob/main/diagrams/er/warmhouse/ER_SensorService.png)
```

# Задание 4. Создание и документирование API

### 1. Тип API

В каких то случаях REST, В каких то асинхронное взаимодействие (кафка). На диаграммах указал. 

Соотв. Rest - когда нужен немедленный ответ, кафка - наоборот.

### 2. Документация API

Api (делал оч. примерно, т.к. вообще не уверен что в правильно спроектировал микросервисы).
Межсервисное взаимодействие тут в доке не описывал. Только внешние эндпоинты.

[Task-service](https://github.com/forshn/diagram/blob/main/task-service.openapi.yaml)
[Scenario-service](https://github.com/forshn/diagram/blob/main/scenario-service.openapi.yaml)
[Sensor-service](https://github.com/forshn/diagram/blob/main/sensor-service.openapi.yaml)
# Задание 5. Работа с docker и docker-compose
В докер-композ текущего сервиса добавил базу и temperature-api сервис
***
[Temperature-api](https://github.com/forshn/temperature-api)
***


