# Интернет-магазин «Зоология»

## Содержание

1. О проекте
2. Заказчик
3. Цели и задачи
4. Функциональные требования
5. Нефункциональные требования
6. Интеграции
7. Дорожная карта
8. Бюджет
9. Use Case диаграмма
10. Sequence-диаграммы
11. Текстовое описание Use Case
12. ERD-диаграмма (Модель данных)
13. OpenAPI
14. Архитектура системы (C4 Model)
15. Сроки работы


---

## О проекте

Разработка интернет-магазина для сети зоомагазинов **«Зоология»** с перспективой развития в полноценную платформу. В целевой функционал входят:

- продажа кормов и зоотоваров;
- сбор донатов в приюты для животных;
- продажа породистых кошек и собак от заводчиков;
- запись в партнёрские ветеринарные клиники;
- услуги для животных (стрижка, выгул).

На старте реализуется **веб-сайт**; запуск начинается с продажи товаров, затем функционал наращивается поэтапно.

---

## Заказчик

| Параметр | Значение |
|---|---|
| Название сети | «Зоология» |
| Текущий регион | Дальний Восток (5 крупных городов) |
| Количество офлайн-точек | 20 магазинов |
| Стратегия развития | Выход на Центральную Россию через 2 года |
| Опыт онлайн-продаж | 6 месяцев (соцсети, включая мессенджеры) |
| Клиентская база | ~1 500 клиентов |
| Учётная система | 1С (в 20 магазинах) |

---

## Цели и задачи

- Запустить собственный интернет-магазин и перевести онлайн-продажи из соцсетей в управляемую платформу.
- Начать с продажи товаров для животных, затем нарастить функционал и перерасти в платформу.
- Масштабировать бизнес за пределы Дальнего Востока (выход в Центральную Россию через 2 года).
- Создать экосистему: товары + донаты + животные + ветклиники + услуги.
- Построить систему лояльности и персонализированных рекомендаций.

---

## Функциональные требования

### Модуль «Товары»
- Каталог товаров: корма для животных и сопутствующие товары (поводки, шлейки и т. д.).
- Корзина и оформление заказа.
- Онлайн-оплата — единственный способ оплаты.
- Получение заказа: **самовывоз** из магазина или **доставка курьером** (интеграция с курьерской службой).

### Модуль «Донаты»
- Донаты для приютов: раз в месяц деньги перечисляются на выбранный пользователем приют.

### Модуль «Продажа животных»
- Объявления о продаже породистых животных от заводчиков (кошки и собаки).

### Модуль «Ветеринарные клиники»
- Запись в партнёрские ветеринарные клиники.

### Модуль «Услуги для животных»
- Запись на услуги: стрижка, выгул и т. п.

### Модуль «Клиент»
- Идентификация клиента по номеру телефона.
- Система лояльности (накопительные скидки и др.).
- Уведомления: **push и SMS**.
- Рекомендательная система: фиксируются действия пользователя (покупки, лайки) для формирования рекомендаций.

---

## Нефункциональные требования

| Требование | Описание |
|---|---|
| Платформа | Веб-сайт |
| Оплата | Только онлайн |
| Инфраструктура | Облачные серверы (собственных мощностей для поддержки сайта нет) |
| Масштабируемость | Обязательна (с учётом планов выхода в Центральную Россию) |
| Надёжность | Высокая |

---

## Интеграции

- **1С** — выгрузка каталога товаров из учётной системы 20 магазинов.
- **Курьерская служба** — для доставки заказов.
- **Платёжный шлюз** — онлайн-оплата.
- **Сервисы уведомлений** — push и SMS.

---

## Дорожная карта

Реализация всего функционала рассчитана на **2 года**.

| Этап | Срок | Функционал |
|---|---|---|
| **1** | 0–3 мес. | Продажа товаров |
| **2** | 3–6 мес. | Донаты в приюты, продажа породистых животных |
| **3** | ~12 мес. | Запись в ветеринарные клиники |
| **4** | ~18 мес. | Услуги для животных (стрижка, выгул) |
| **5** | 2 года | Выход на Центральную Россию, развитие платформы |

---

## Бюджет

**15–20 млн ₽** на весь проект в течение **2 лет**.

---

## Use Case диаграмма

```mermaid
flowchart LR
    %% Основные акторы (слева)
    buyer["👤 Покупатель"]
    breeder["🐕 Заводчик"]
    admin["🛠 Администратор"]

    %% Внешние системы и акторы (справа)
    paygw["💳 Платёжный<br/>шлюз"]
    deliverysvc["📦 Курьерская<br/>служба"]
    ones["🗄 1С (Учёт)"]
    vetmis["🏥 МИС<br/>Ветклиники"]
    fund["❤ Фонд /<br/>Приют"]
    notif["📲 Сервис<br/>Push / SMS"]

    subgraph system["Информационная система «Зоология»"]
        direction TB

        subgraph S1["Каталог и поиск"]
            uc_browse(["Просмотр и поиск<br/>товаров"])
            uc_rec(["Получение персональных<br/>рекомендаций"])
        end

        subgraph S2["Заказ и оплата"]
            uc_cart(["Управление корзиной"])
            uc_order(["Оформление заказа"])
            uc_pay(["Онлайн-оплата заказа"])
            uc_delivery(["Оформление доставки<br/>или самовывоза"])
        end

        subgraph S3["Донаты"]
            uc_donate_sub(["Настройка ежемесячного<br/>доната в приют"])
            uc_donate_pay(["Автосписание<br/>пожертвования"])
        end

        subgraph S4["Продажа животных"]
            uc_pub_pet(["Публикация объявления<br/>о продаже животного"])
            uc_book_pet(["Просмотр и бронирование<br/>животного"])
        end

        subgraph S5["Ветеринария и услуги"]
            uc_vet(["Запись в партнёрскую<br/>ветклинику"])
            uc_service(["Запись на услуги<br/>(стрижка, выгул)"])
        end

        subgraph S6["Клиент и лояльность"]
            uc_auth(["Авторизация по номеру<br/>телефона"])
            uc_bonus(["Начисление и списание<br/>бонусов"])
        end

        subgraph S7["Администрирование"]
            uc_catalog(["Управление каталогом<br/>и акциями"])
            uc_sync(["Синхронизация остатков<br/>и цен с 1С"])
        end
    end

    %% Связи Покупателя
    buyer --> uc_auth
    buyer --> uc_browse
    buyer --> uc_cart
    buyer --> uc_order
    buyer --> uc_donate_sub
    buyer --> uc_book_pet
    buyer --> uc_vet
    buyer --> uc_service
    buyer --> uc_bonus

    %% Связи Заводчика
    breeder --> uc_auth
    breeder --> uc_pub_pet

    %% Связи Администратора
    admin --> uc_catalog
    admin --> uc_sync

    %% Отношения между Use Case (UML include / extend)
    uc_order -.->|"&lt;&lt;include&gt;&gt;"| uc_pay
    uc_order -.->|"&lt;&lt;include&gt;&gt;"| uc_delivery
    uc_order -.->|"&lt;&lt;extend&gt;&gt;"| uc_bonus
    uc_browse -.->|"&lt;&lt;extend&gt;&gt;"| uc_rec
    uc_donate_sub -.->|"&lt;&lt;include&gt;&gt;"| uc_donate_pay

    %% Связи с внешними системами
    uc_pay --> paygw
    uc_donate_pay --> paygw
    uc_donate_pay --> fund
    uc_delivery --> deliverysvc
    uc_vet --> vetmis
    uc_sync --> ones
    uc_auth --> notif
    uc_order --> notif

    %% Стилизация с принудительным чёрным текстом для светлой и тёмной темы GitHub
    classDef actor fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#111111
    classDef external fill:#fff3e0,stroke:#e65100,stroke-width:1.5px,color:#111111
    classDef usecase fill:#e1f5fe,stroke:#0288d1,stroke-width:1px,color:#111111

    class buyer,admin,breeder actor
    class paygw,vetmis,deliverysvc,fund,ones,notif external
    class uc_browse,uc_rec,uc_cart,uc_order,uc_pay,uc_delivery,uc_donate_sub,uc_donate_pay,uc_pub_pet,uc_book_pet,uc_vet,uc_service,uc_auth,uc_bonus,uc_catalog,uc_sync usecase
```

---

## Sequence-диаграммы

### 1. Оформление и онлайн-оплата заказа

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as 👤 Покупатель
    participant Web as 🌐 Веб-сайт «Зоология»
    participant Backend as ⚙ Backend API
    participant OneC as 🗄 1С (Учёт)
    participant PayGW as 💳 Платёжный шлюз
    participant Delivery as 📦 Курьерская служба
    participant Notif as 📲 Сервис Push/SMS

    Buyer->>Web: Переходит к оформлению заказа (выбирает доставку)
    Web->>Backend: POST /orders (корзина, адрес, способ получения)
    Backend->>OneC: Проверить и зарезервировать остатки товаров
    
    alt Товаров достаточно на складе
        OneC-->>Backend: Резерв подтверждён
        Backend->>PayGW: Создать платёжную сессию (сумма заказа)
        PayGW-->>Backend: Ссылка на форму оплаты (payment_url)
        Backend-->>Web: Редирект на оплату
        Web-->>Buyer: Отображает страницу оплаты
        
        Buyer->>PayGW: Вводит данные карты и подтверждает платёж
        PayGW-->>Backend: Webhook: Оплата прошла успешно (status: paid)
        
        par Параллельные задачи после оплаты
            Backend->>OneC: Подтвердить списание зарезервированного товара
            Backend->>Delivery: Создать заявку на доставку курьером
            Delivery-->>Backend: Трек-номер и время доставки
            Backend->>Notif: Отправить SMS/Push с чеком и номером заказа
            Notif-->>Buyer: Уведомление: «Заказ оплачен и передан в доставку»
        end
        
        Backend-->>Web: Обновить статус заказа на «Оплачен»
        Web-->>Buyer: Показывает экран успешного заказа
    else Товара нет в наличии
        OneC-->>Backend: Ошибка: недостаточно остатков
        Backend-->>Web: Ошибка 409 (указать, какой товар закончился)
        Web-->>Buyer: Предлагает скорректировать корзину
    end
```

### 2. Подписка на регулярный донат в приют

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as 👤 Покупатель
    participant Web as 🌐 Веб-сайт «Зоология»
    participant Backend as ⚙ Backend API
    participant PayGW as 💳 Платёжный шлюз
    participant Fund as ❤ Счёт приюта / Фонда
    participant Notif as 📲 Сервис Push/SMS

    Buyer->>Web: Выбирает приют, сумму и нажимает «Помогать ежемесячно»
    Web->>Backend: POST /donations/subscriptions (shelter_id, amount)
    Backend->>PayGW: Инициализировать рекуррентный платёж (первое списание + токен)
    PayGW-->>Web: Форма привязки карты и оплаты
    Buyer->>PayGW: Подтверждает платёж и согласие на автосписание
    
    PayGW-->>Backend: Webhook: Успешно (payment_token, status: active)
    Backend->>Fund: Перечислить сумму пожертвования на реквизиты приюта
    Fund-->>Backend: Подтверждение зачисления
    Backend->>Notif: Отправить уведомление об оформлении подписки
    Notif-->>Buyer: Push/SMS: «Спасибо! Подписка на помощь приюту активна»
    Backend-->>Web: Отобразить статус активной подписки
    
    Note over Backend, PayGW: Через 1 месяц (по расписанию Cron / Scheduler)
    Backend->>PayGW: Автосписание по сохранённому payment_token
    PayGW-->>Backend: Успешное списание
    Backend->>Fund: Перевод средств в приют
    Backend->>Notif: Отправить чек о ежемесячном списании
```

---

## Текстовое описание Use Case

### UC-01: Оформление и онлайн-оплата заказа

* **Основной актор:** Покупатель.
* **Второстепенные акторы (внешние системы):** 1С (Учёт), Платёжный шлюз, Курьерская служба, Сервис Push/SMS.
* **Предусловия:**
  1. Покупатель авторизован в системе по номеру телефона.
  2. В корзине покупателя добавлен хотя бы один товар.
* **Постусловия:**
  1. Заказ оформлен и переведён в статус «Оплачен».
  2. Остатки товаров списаны в 1С.
  3. Сформирована заявка на доставку или самовывоз, покупателю отправлено уведомление.

#### Основной сценарий (Happy Path)
1. Покупатель переходит из корзины на страницу оформления заказа.
2. Покупатель выбирает способ получения («Доставка курьером» или «Самовывоз из магазина») и указывает адрес/точку самовывоза.
3. Система отправляет запрос в 1С для проверки актуальных остатков и временного резервирования товаров.
4. 1С подтверждает наличие и ставит товары в резерв.
5. Система формирует платёжную сессию в Платёжном шлюзе и перенаправляет покупателя на страницу онлайн-оплаты (оплата возможна только онлайн).
6. Покупатель вводит реквизиты банковской карты и подтверждает списание средств.
7. Платёжный шлюз отправляет webhook об успешной оплате в Backend API.
8. Система подтверждает списание зарезервированных товаров в 1С, создаёт заявку в Курьерской службе (если выбрана доставка) и отправляет покупателю SMS/Push с чеком и номером заказа.
9. Система отображает покупателю экран успешного оформления заказа.

#### Альтернативные сценарии и исключения
* **3а. Недостаточно товара на складе (ошибка 409):**
  1. 1С возвращает отказ в резервировании из-за нехватки позиций.
  2. Система уведомляет покупателя, каких именно товаров нет в наличии, и предлагает скорректировать корзину или выбрать другой магазин для самовывоза.
* **6а. Ошибка оплаты или отмена платежа:**
  1. Покупатель закрывает страницу оплаты или банк отклоняет транзакцию.
  2. По истечении тайм-аута (например, 15 минут) система отменяет заказ и снимает временный резерв товаров в 1С.
* **2а. Применение бонусов программы лояльности:**
  1. Перед переходом к оплате покупатель выбирает списание накопленных баллов.
  2. Система пересчитывает итоговую сумму заказа с учётом скидки и передаёт обновлённую сумму в Платёжный шлюз.

---

### UC-02: Подписка на ежемесячный донат в приют

* **Основной актор:** Покупатель.
* **Второстепенные акторы (внешние системы):** Платёжный шлюз, Расчётный счёт приюта / Фонда, Сервис Push/SMS.
* **Предусловия:**
  1. Покупатель авторизован в системе по номеру телефона.
  2. В разделе «Помощь приютам» опубликована карточка верифицированного приюта.
* **Постусловия:**
  1. Создана активная подписка на регулярное пожертвование с привязанным платёжным токеном.
  2. Первое пожертвование переведено на реквизиты выбранного приюта.

#### Основной сценарий (Happy Path)
1. Покупатель открывает раздел «Донаты» и выбирает приют для животных из списка.
2. Покупатель указывает фиксированную сумму ежемесячного перевода и нажимает «Помогать ежемесячно».
3. Система инициализирует рекуррентный платёж в Платёжном шлюзе и перенаправляет покупателя на форму оплаты.
4. Покупатель вводит данные карты, подтверждает первое списание и даёт согласие на регулярные автоплатежи.
5. Платёжный шлюз проводит первый платёж и возвращает в систему токен привязанной карты (`payment_token`).
6. Система сохраняет подписку со статусом «Активна», перечисляет средства на реквизиты выбранного приюта и отправляет покупателю Push/SMS с благодарностью и чеком.
7. Ровно через 1 месяц планировщик задач (Scheduler) автоматически инициирует очередное списание по сохранённому `payment_token`.

#### Альтернативные сценарии и исключения
* **7а. Недостаточно средств на карте при ежемесячном автосписании:**
  1. Платёжный шлюз возвращает ошибку при попытке планового списания.
  2. Система отправляет покупателю Push/SMS с напоминанием и делает повторные попытки списания (например, раз в день в течение 3 дней).
  3. Если оплата не прошла после всех попыток, подписка переводится в статус «Приостановлена».
* **7б. Отмена подписки пользователем:**
  1. Покупатель в личном кабинете нажимает «Отменить подписку».
  2. Система деактивирует регулярное списание и удаляет привязку токена для данного приюта.

---

---

## ERD-диаграмма (Модель данных)

```mermaid
erDiagram
    USERS ||--o{ ORDERS : "оформляет"
    USERS ||--o{ DONATION_SUBSCRIPTIONS : "подписывается"
    USERS ||--o{ PET_LISTINGS : "публикует (заводчик)"
    USERS ||--o{ APPOINTMENTS : "записывается"

    ORDERS ||--|{ ORDER_ITEMS : "содержит"
    PRODUCTS ||--o{ ORDER_ITEMS : "входит в"
    CATEGORIES ||--o{ PRODUCTS : "группирует"
    STORES ||--o{ ORDERS : "точка самовывоза / отгрузки"

    SHELTERS ||--o{ DONATION_SUBSCRIPTIONS : "получает донаты"
    PARTNERS ||--o{ APPOINTMENTS : "принимает запись"

    USERS {
        uuid id PK
        string phone UK "Номер телефона (логин)"
        string full_name
        string role "buyer | breeder | admin"
        int bonus_balance "Баланс бонусов лояльности"
        timestamp created_at
    }

    STORES {
        uuid id PK
        string city "Город (Дальний Восток / ЦФО)"
        string address
        string external_1c_id UK "ID склада в 1С"
    }

    CATEGORIES {
        uuid id PK
        string name "Корма, аксессуары и т.д."
        uuid parent_id FK
    }

    PRODUCTS {
        uuid id PK
        uuid category_id FK
        string external_1c_id UK "Артикул в 1С"
        string name
        decimal price
        int stock_quantity "Актуальный остаток"
    }

    ORDERS {
        uuid id PK
        uuid user_id FK
        uuid store_id FK "Магазин для самовывоза (nullable)"
        string status "created | paid | delivering | completed | cancelled"
        string delivery_type "courier | pickup"
        string delivery_address
        decimal total_amount
        int bonus_used
        string payment_id "ID транзакции в платёжном шлюзе"
        timestamp created_at
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
        decimal unit_price
    }

    SHELTERS {
        uuid id PK
        string name "Название приюта"
        string city
        string bank_details "Реквизиты для перевода"
        boolean is_verified
    }

    DONATION_SUBSCRIPTIONS {
        uuid id PK
        uuid user_id FK
        uuid shelter_id FK
        decimal monthly_amount "Сумма ежемесячного доната"
        string payment_token "Токен автосписания"
        string status "active | paused | cancelled"
        date next_billing_date
    }

    PET_LISTINGS {
        uuid id PK
        uuid breeder_id FK
        string species "cat | dog"
        string breed "Порода"
        decimal price
        string description
        string status "active | reserved | sold"
    }

    PARTNERS {
        uuid id PK
        string name "Ветклиника или груминг-салон"
        string type "vet_clinic | grooming | walking"
        string city
        string address
    }

    APPOINTMENTS {
        uuid id PK
        uuid user_id FK
        uuid partner_id FK
        string service_name
        timestamp scheduled_at
        string status "booked | completed | cancelled"
    }
```
---

## OpenAPI

```yaml
openapi: 3.0.3
info:
  title: Zoology E-Commerce & Pet Platform API
  version: 1.0.0
  description: >
    REST API информационной системы «Зоология»: интернет-магазин зоотоваров,
    регулярные донаты в приюты, объявления заводчиков, запись в ветклиники и на услуги.

servers:
  - url: https://zoology-shop.ru
    description: Production сервер (Облачная инфраструктура)

tags:
  - name: Auth
    description: Авторизация по номеру телефона и профиль клиента
  - name: Catalog
    description: Каталог зоотоваров (синхронизация с 1С)
  - name: Orders
    description: Оформление заказов и онлайн-оплата
  - name: Donations
    description: Ежемесячные подписки на донаты в приюты
  - name: Services
    description: Запись в ветклиники, услуги и покупка животных

paths:
  /auth/send-code:
    post:
      tags: [Auth]
      summary: Отправить SMS-код для входа по номеру телефона
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [phone]
              properties:
                phone:
                  type: string
                  example: "+79991234567"
      responses:
        '200':
          description: SMS-код отправлен

  /products:
    get:
      tags: [Catalog]
      summary: Получить список товаров из каталога
      parameters:
        - name: category_id
          in: query
          required: false
          schema:
            type: string
            format: uuid
        - name: search
          in: query
          required: false
          schema:
            type: string
          description: Поиск по ключевым словам
      responses:
        '200':
          description: Список товаров
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'
  /orders:
    post:
      tags: [Orders]
      summary: Оформить заказ и получить ссылку на онлайн-оплату
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
      responses:
        '201':
          description: Остатки зарезервированы в 1С, создана платёжная сессия
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CreateOrderResponse'
        '409':
          description: Недостаточно товара на складе (отказ от 1С)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
  /donations/subscriptions:
    post:
      tags: [Donations]
      summary: Оформить ежемесячную подписку на донат в приют
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateDonationSubRequest'
      responses:
        '201':
          description: Рекуррентный платёж инициализирован
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CreateDonationSubResponse'
        '400':
          description: Некорректная сумма или приют не найден
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
  /pets:
    get:
      tags: [Services]
      summary: Получить список объявлений о продаже породистых животных
      parameters:
        - name: species
          in: query
          required: false
          schema:
            type: string
            enum: [cat, dog]
          description: Вид животного (кошка или собака)
      responses:
        '200':
          description: Список объявлений от заводчиков
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/PetListing'

  /appointments:
    post:
      tags: [Services]
      summary: Записаться в партнёрскую ветклинику или на услугу (стрижка, выгул)
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateAppointmentRequest'
      responses:
        '201':
          description: Запись успешно создана
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AppointmentResponse'
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    Product:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
          example: "Корм сухой для стерилизованных кошек, 2 кг"
        price:
          type: number
          example: 1850.00
        stock_quantity:
          type: integer
          example: 14

    CreateOrderRequest:
      type: object
      required: [delivery_type, items]
      properties:
        delivery_type:
          type: string
          enum: [courier, pickup]
        delivery_address:
          type: string
          example: "г. Южно-Сахалинск, ул. Ленина, д. 120"
        store_id:
          type: string
          format: uuid
          nullable: true
        bonus_to_use:
          type: integer
          default: 0
        items:
          type: array
          items:
            type: object
            required: [product_id, quantity]
            properties:
              product_id:
                type: string
                format: uuid
              quantity:
                type: integer
                minimum: 1

    CreateOrderResponse:
      type: object
      properties:
        order_id:
          type: string
          format: uuid
        status:
          type: string
          example: created
        total_amount:
          type: number
          example: 3450.00
        payment_url:
          type: string
          format: uri
          example: "https://gateway.ru"
    CreateDonationSubRequest:
      type: object
      required: [shelter_id, monthly_amount]
      properties:
        shelter_id:
          type: string
          format: uuid
        monthly_amount:
          type: number
          minimum: 100
          example: 500.00

    CreateDonationSubResponse:
      type: object
      properties:
        subscription_id:
          type: string
          format: uuid
        status:
          type: string
          example: pending_payment
        payment_url:
          type: string
          format: uri
          example: "https://gateway.ru"

    PetListing:
      type: object
      properties:
        id:
          type: string
          format: uuid
        species:
          type: string
          enum: [cat, dog]
        breed:
          type: string
          example: "Мейн-кун"
        price:
          type: number
          example: 35000.00
        description:
          type: string
          example: "Котёнок с родословной и прививками"

    CreateAppointmentRequest:
      type: object
      required: [partner_id, service_name, scheduled_at]
      properties:
        partner_id:
          type: string
          format: uuid
        service_name:
          type: string
          example: "Комплексный груминг собаки"
        scheduled_at:
          type: string
          format: date-time
          example: "2026-10-15T14:00:00+11:00"

    AppointmentResponse:
      type: object
      properties:
        appointment_id:
          type: string
          format: uuid
        status:
          type: string
          example: booked

    ErrorResponse:
      type: object
      properties:
        code:
          type: string
          example: OUT_OF_STOCK
        message:
          type: string
          example: "Недостаточно товара на складе 1С"

```
---
## 1. C4 Level 1: System Context Diagram (Диаграмма контекста)

```mermaid
flowchart TB
    %% Стили в цветах C4
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff,rx:8,ry:8
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff,rx:8,ry:8
    classDef ext fill:#999999,stroke:#6b6b6b,color:#ffffff,rx:6,ry:6

    %% Уровень 1: Пользователи
    subgraph Actors ["Пользователи системы"]
        direction LR
        buyer["👤 <b>Покупатель</b><br/><i>[Person]</i><br/>Покупает товары, жертвует<br/>приютам, записывает питомца"]
        breeder["🐕 <b>Заводчик</b><br/><i>[Person]</i><br/>Публикует объявления о продаже<br/>породистых кошек и собак"]
        admin["🛠 <b>Администратор</b><br/><i>[Person]</i><br/>Управляет каталогом,<br/>акциями и модерацией"]
    end

    %% Уровень 2: Целевая система
    zoology["🐾 <b>Платформа «Зоология»</b><br/><i>[Software System]</i><br/>Веб-сайт и облачный бэкенд для<br/>продажи зоотоваров и зоо-услуг"]

    %% Уровень 3: Внешние системы
    subgraph External ["Внешние системы (Интеграции)"]
        direction LR
        onec["🏢 <b>1С (Учёт)</b><br/><i>[External]</i><br/>Остатки и цены<br/>20 магазинов"]
        paygw["💳 <b>Платёжный шлюз</b><br/><i>[External]</i><br/>Онлайн-оплата и<br/>рекуррентные донаты"]
        delivery["📦 <b>Курьерская служба</b><br/><i>[External]</i><br/>Расчёт и доставка<br/>заказов курьером"]
        vetmis["🏥 <b>МИС Ветклиник</b><br/><i>[External]</i><br/>Системы партнёрских<br/>ветклиник"]
        fund["❤ <b>Счета приютов</b><br/><i>[External]</i><br/>Перевод ежемесячных<br/>пожертвований"]
        notif["📲 <b>Сервис Push / SMS</b><br/><i>[External]</i><br/>Коды входа, чеки и<br/>статусы заказов"]
    end

    %% Связи пользователей с системой
    buyer -->|HTTPS| zoology
    breeder -->|HTTPS| zoology
    admin -->|HTTPS| zoology

    %% Связи системы с внешним миром
    zoology -->|REST / XML| onec
    zoology -->|REST / Webhooks| paygw
    zoology -->|REST API| delivery
    zoology -->|REST API| vetmis
    zoology -->|Payment API| fund
    zoology -->|REST API| notif

    %% Применение стилей
    class buyer,breeder,admin person
    class zoology system
    class onec,paygw,delivery,vetmis,fund,notif ext

```
## 2. C4 Level 2: Диаграмма контейнеров

```mermaid
flowchart TB
    %% Стили в цветах C4
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff,rx:8,ry:8
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff,rx:6,ry:6
    classDef db fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef ext fill:#999999,stroke:#6b6b6b,color:#ffffff,rx:6,ry:6

    %% Уровень 1: Пользователи
    subgraph Actors ["Пользователи"]
        direction LR
        buyer["👤 <b>Покупатель</b><br/><i>[Person]</i><br/>Веб-браузер"]
        breeder["🐕 <b>Заводчик</b><br/><i>[Person]</i><br/>Веб-браузер"]
        admin["🛠 <b>Администратор</b><br/><i>[Person]</i><br/>Веб-браузер"]
    end

    %% Уровень 2: Облачная система «Зоология»
    subgraph System ["Информационная система «Зоология» (Cloud)"]
        direction TB
        spa["🌐 <b>Web Frontend</b><br/><i>[Container: React / Next.js]</i><br/>Интерфейс магазина и ЛК"]

        subgraph Core ["Ядро и фоновая обработка"]
            direction LR
            api["⚙ <b>Backend API</b><br/><i>[Container: FastAPI / Go]</i><br/>Заказы, каталог, лояльность"]
            worker["⏱ <b>Background Worker</b><br/><i>[Container: Celery / Cron]</i><br/>Синхронизация 1С, автодонаты"]
        end

        subgraph Storage ["Хранилища данных"]
            direction LR
            db[("🗄 <b>Основная БД</b><br/><i>[PostgreSQL]</i><br/>Пользователи, заказы, услуги")]
            cache[("⚡ <b>Кэш и очереди</b><br/><i>[Redis]</i><br/>Каталог, SMS-коды, задачи")]
        end
    end

    %% Уровень 3: Внешние системы
    subgraph External ["Внешние системы и интеграции"]
        direction LR
        onec["🏢 <b>1С (20 магазинов)</b><br/><i>[External]</i><br/>Учёт и остатки"]
        paygw["💳 <b>Платёжный шлюз</b><br/><i>[External]</i><br/>Оплата и автосписания"]
        delivery["📦 <b>Курьерская служба</b><br/><i>[External]</i><br/>Доставка заказов"]
        vetmis["🏥 <b>МИС Ветклиник</b><br/><i>[External]</i><br/>Запись на приём"]
        notif["📲 <b>Сервис Push / SMS</b><br/><i>[External]</i><br/>Уведомления"]
    end

    %% Связи пользователей
    buyer & breeder & admin -->|HTTPS| spa
    spa -->|JSON / HTTPS| api

    %% Внутренние связи
    api -->|SQL| db
    api -->|RESP| cache
    worker -->|Очереди| cache
    worker -->|SQL| db

    %% Связи с внешними системами
    api -->|HTTPS| paygw
    api -->|HTTPS| delivery
    api -->|HTTPS| vetmis
    worker -->|REST / XML| onec
    worker -->|HTTPS| paygw
    worker -->|HTTPS| notif

    %% Применение стилей
    class buyer,breeder,admin person
    class spa,api,worker container
    class db,cache db
    class onec,paygw,delivery,vetmis,notif ext

```


## Сроки работы

> Дата начала проекта: **10 октября 2026**  
> Плановая длительность: **10 октября 2028**