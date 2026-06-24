# Жизненный цикл платежа (Payment Lifecycle)

## Цель документа

Данный документ описывает полный жизненный цикл межбанковского платежа внутри Instant Payments Platform.

Документ является основой для:

* проектирования сервисов;
* проектирования событий Kafka;
* проектирования API;
* проектирования базы данных;
* проектирования бизнес-процессов.

---

# Общий сценарий

Рассмотрим пример.

Клиент Банка А переводит 1000 рублей клиенту Банка Б по номеру телефона.

---

# Высокоуровневый поток

```mermaid
sequenceDiagram

    participant Client as Клиент
    participant BankA as Банк А
    participant IPP as Instant Payments Platform
    participant BankB as Банк Б

    Client->>BankA: Создать перевод

    BankA->>IPP: Payment Request

    IPP->>IPP: Валидация

    IPP->>IPP: Маршрутизация

    IPP->>BankB: Incoming Payment

    BankB-->>IPP: Accepted

    IPP-->>BankA: Completed
```

---

# Этапы обработки

Платеж проходит через несколько последовательных стадий.

```mermaid
stateDiagram-v2

    [*] --> RECEIVED

    RECEIVED --> VALIDATED

    VALIDATED --> ROUTED

    ROUTED --> ACCEPTED

    ACCEPTED --> CLEARED

    CLEARED --> SETTLED

    SETTLED --> COMPLETED

    VALIDATED --> REJECTED

    ROUTED --> FAILED

    ACCEPTED --> RETURNED
```

---

# Этап 1. Payment Received

## Описание

Платформа получила запрос на выполнение платежа.

На данном этапе деньги еще никому не отправлены.

---

## Входные данные

* payment_id
* sender_bank_id
* receiver_alias
* amount
* currency

---

## Проверки

* обязательные поля заполнены;
* формат сообщения корректен;
* платеж ранее не существовал.

---

## Результат

Создается запись Payment.

Статус:

```text
RECEIVED
```

---

## Событие

```text
PaymentReceived
```

---

# Этап 2. Validation

## Описание

Выполняется бизнес-валидация платежа.

---

## Проверки

### Идемпотентность

Система проверяет, что платеж ранее не был обработан.

---

### Корректность суммы

Сумма должна быть:

```text
amount > 0
```

---

### Валюта

Валюта должна поддерживаться платформой.

---

### Статус участника

Банк-отправитель должен быть:

```text
ACTIVE
```

---

## Результат

Статус:

```text
VALIDATED
```

---

## Событие

```text
PaymentValidated
```

---

# Этап 3. Routing

## Описание

Необходимо определить банк получателя.

---

## Процесс

Платформа обращается к Alias Directory.

Пример:

```text
+79991234567

↓

Bank B
```

---

## Проверки

* алиас существует;
* участник активен;
* участник доступен.

---

## Результат

Определен receiver_participant_id.

Статус:

```text
ROUTED
```

---

## Событие

```text
PaymentRouted
```

---

# Этап 4. Acceptance

## Описание

Банк получателя подтверждает возможность принять платеж.

---

## Возможные ответы

### Accepted

Получатель готов принять платеж.

---

### Rejected

Получатель отклонил платеж.

Например:

* счет закрыт;
* клиент не найден;
* внутренний отказ.

---

## Результат

Статус:

```text
ACCEPTED
```

или

```text
REJECTED
```

---

## События

```text
PaymentAccepted
```

```text
PaymentRejected
```

---

# Этап 5. Clearing

## Назначение

Формирование финансового обязательства между участниками.

---

## Пример

До платежа:

```text
Bank A -> Bank B = 0
```

После платежа:

```text
Bank A -> Bank B = 1000 RUB
```

---

## Результат

Создается Financial Obligation.

Статус:

```text
CLEARED
```

---

## Событие

```text
PaymentCleared
```

---

# Этап 6. Settlement

## Назначение

Изменение расчетных позиций участников.

---

## Пример

До:

```text
Bank A Position = 10 000

Bank B Position = 5 000
```

После:

```text
Bank A Position = 9 000

Bank B Position = 6 000
```

---

## Результат

Расчет выполнен.

Статус:

```text
SETTLED
```

---

## Событие

```text
PaymentSettled
```

---

# Этап 7. Ledger Posting

## Назначение

Формирование финансовых проводок.

---

## Пример

```text
Debit  Settlement Account Bank A

Credit Settlement Account Bank B
```

---

## Требования

Каждая проводка:

* immutable;
* append only;
* audit friendly.

---

## Событие

```text
LedgerEntryCreated
```

---

# Этап 8. Completion

## Назначение

Финальное завершение платежа.

---

## Результат

Статус:

```text
COMPLETED
```

---

## Событие

```text
PaymentCompleted
```

---

# Каталог бизнес-событий

```mermaid
flowchart LR

    PaymentReceived

    PaymentValidated

    PaymentRouted

    PaymentAccepted

    PaymentCleared

    PaymentSettled

    LedgerEntryCreated

    PaymentCompleted

    PaymentReceived --> PaymentValidated

    PaymentValidated --> PaymentRouted

    PaymentRouted --> PaymentAccepted

    PaymentAccepted --> PaymentCleared

    PaymentCleared --> PaymentSettled

    PaymentSettled --> LedgerEntryCreated

    LedgerEntryCreated --> PaymentCompleted
```

---

# Компенсирующие сценарии

## Routing Failed

Если банк получателя не найден:

```text
FAILED
```

---

## Participant Offline

Если участник недоступен:

```text
FAILED
```

---

## Duplicate Payment

Если обнаружен дубль:

```text
REJECTED
```

---

## Settlement Failure

Платеж переводится в состояние:

```text
PENDING_SETTLEMENT
```

и требует повторной обработки.

---

# Архитектурные последствия

Из данного жизненного цикла следуют следующие доменные сервисы:

* Payment Service
* Routing Service
* Alias Service
* Clearing Service
* Settlement Service
* Ledger Service

Дальнейшее разбиение должно подтверждаться реальными требованиями и нагрузкой.
