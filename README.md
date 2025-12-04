### Задание 1.1 — блок‑схема "Приготовление чая"

```mermaid
flowchart TD;
begin(Начало) --> A
A(Кипячение воды)-->B{Есть ли чай?}
B -- Да --> C(Заварить)
B -- Нет --> D(Купить чай) --> C(Заварить)
C --> E(Пить чай) --> F(Конец)
```
---

### Задание 1.2 — диаграмма последовательности "Заказ такси"

```mermaid
sequenceDiagram
title заказ такси
participant A as Клиент
participant B as Приложение
participant C as Сервер
participant D as Водитель

A->>B: вызывает такси через приложение
B->>C: Приложение отправляет запрос серверу
C->>D: Сервер ищет свободного водителя
D-->>C:Водитель принимает заказ
C-->>B:Данные водителя
B-->>A:Заказ принят
D-->>A:Водитель забирает клиента
```

---

### Задание 2.1 — диаграмма классов "Библиотечная система"

```mermaid
classDiagram
class book {
        +String title
        +String author
        +String ISBN
        +Boolean isAvailable
    }
class user {
        +String name
        +String userId
        +List~book~ borrowedBooks
    }
    class library {
        +List~book~ books
        +List~user~
        }

        user *-- book : заимствует
    library o-- book : владеет
    library o-- user : регистр.
    
```

---

### Задание 2.2 — диаграмма Ганта «Разработка мобильного приложения»
```mermaid
gantt
title "Разработка мобильного приложения"
dateFormat  YYYY-MM-DD
axisFormat  %d.%m

 section Подготовка
 Подготовка     :prep, 2025-11-06, 5d

section Дизайн
Дизайн          :design, after prep, 7d

section Фронтенд
Фронтенд-разработка :front, after design, 10d

section Бэкенд
 Бэкенд-разработка  :back, after prep, 12d

 section Тестирование
  Тестирование     :test, after front, 5d
  Тестирование     :testback, after back, 5d
```

---

### Задание 3.1 — архитектура веб‑приложения (граф зависимостей)

```mermaid
graph LR

subgraph Frontend
A[React]
B[Redux]
C[Router]
end

subgraph Backend
D[Node.js]
E[Express]
F[mangoDB]
end

subgraph Externalservice
G[Stripe]
H[Sendgrid]
end

A --> D
B --> D
D --> F
D --> G
D --> H
C --> A
```
---

### Задание 3.2 — "диаграмма состояний Заказ в интернет‑магазине"

```mermaid
stateDiagram-v2
[*] --> New : Создание заказа
New --> confirmed : подтверждение
confirmed --> pay : оплата

state pay {
        [*] --> process : ожидание оплаты
        process --> success : успешная оплата
        process --> fail : отмена оплаты
        fail --> process : повторная оплата
    }
pay --> paid : оплачено
paid --> shipped : отправлено
shipped --> delivered : доставлено

New --> Cancelled : отмена до подтверждения
paid --> Cancelled : отмена после оплаты
confirmed --> Cancelled : отмена заказа
delivered --> aborted : возврат после доставки
shipped --> aborted : возврат после отправки

delivered --> [*]
aborted --> [*]
Cancelled --> [*]
```

---

### Задание 4.1 — User Journey Map «Покупка билетов в кино»

```mermaid
journey
title Покупка билетов в кино

 section Поиск фильма
   Открывает сайт       : 4: Пользователь
      Ищет фильм   : 5: Пользователь

    section Выбор сеанса
      Выбирает кинотеатр              : 3: Пользователь
      Выбирает дату и время   : 2: Пользователь

    section Выбор мест
      изучение схемы зала        : 3: Пользователь
      Выбор места                  : 5: Пользователь

    section Оплата
      платёж       : 3: Пользователь
      оплата           : 2: Пользователь

    section Получение билетов
    электронный билет      : 5: Пользователь
    физический  : 4: Пользователь
```

---

### Задание 4.2 — ER‑диаграмма "Социальная сеть"

```mermaid
erDiagram

    USERS ||--o{ POSTS : "выкладывает"
    USERS ||--o{ COMMENTS : "пишет"
    USERS ||--o{ LIKES : "ставит"
    USERS ||--o{ FOLLOWERS : "подписывается"
    
    POSTS ||--o{ COMMENTS : "получены"
    POSTS ||--o{ LIKES : "получены"

    USERS {
        int id PK
        string name
        string email
    }
    
    POSTS {
        int id PK
        text content
        int author FK
    }
    
    COMMENTS {
        int id PK
        text content
        int post FK
        int author FK
    }
    
    LIKES {
        int user FK
        int post FK
    }
    
    FOLLOWERS {
        int follower FK
        int followee FK
        }
```
---

## Задание 5 — документация проекта "Сервис доставки еды"

```mermaid
graph TD
    A[Начало. открытие приложения] --> B{Выбор ресторана}
    B --> C[просмотр меню]
    C --> D[Добавление в корзину]
    D --> E{продолжить?}
    E -->|Нет| C
    E -->|Да| F[Оформление]
    F --> G{Выбор оплаты}
    G --> H[подтверждение заказа]
    H --> I{Ресторан подтвердил заказ?}
    I -->|Нет| J[Отмена заказа]
    I -->|Да| K[готовится]
    K --> L[Курьер забирает заказ]
    L --> M[Доставка заказа]
    M --> N[Пользователь получает заказ]
    N --> O[отзыв]
    O --> P[Конец]

```
---

## Задание 6 — круговая диаграмма "Автомобили на российском рынке"

```mermaid
pie title Распределение автомобилей на российском рынке
    "Иномарки" : 89
    "Отечественные" : 45
    "Совместное производство" : 14
```

