# Лабораторная работа №2. Почтовая система

Объектно-ориентированная модель почтовой системы на C++17: клиенты, отделения, почтовые отправления, упаковка, приём платежей и возвратов, складское хранение и сортировка, маршруты и перевозка, отслеживание, заявки, уведомления, электронная очередь, сотрудники с различными видами наследования и собственная иерархия исключений.

## Сборка и запуск

```bash
make all       # сборка (CMake, C++17)
make test      # 244 юнит-теста (UnitTest++) + CLI smoke-тест
make demo      # демонстрация всех 5 сценариев предметной области
make run       # интерактивное консольное меню
make coverage  # отчёт покрытия строк (LLVM coverage)
make docs      # генерация документации Doxygen
```

## Классы предметной области (50)

| Класс | Поля | Методы | Ассоциации (связанные классы) |
|---|---:|---:|---|
| AccessPolicy | 3 | 8 | — |
| Box | 2 | 4 | Dimensions, Packaging |
| BranchDirectory | 1 | 12 | PostalAddress, PostalBranch, Shipment |
| BranchManager | 3 | 10 | AccessPolicy, Employee, PostalBranch |
| CashRegister | 6 | 13 | Payment, Receipt, Refund, Shipment |
| Cashier | 0 | 6 | CashRegister, Employee, PostalBranch, Receipt, Refund, Shipment |
| Courier | 2 | 5 | Employee, PostalBranch |
| Customer | 3 | 4 | PostalAddress |
| CustomerDirectory | 1 | 6 | Customer, PostalAddress |
| CustomerRequest | 7 | 15 | Customer, Shipment |
| DamageClaim | 2 | 5 | Customer, CustomerRequest, PostalBranch, Shipment |
| DeliveryNotice | 8 | 9 | PostalBranch |
| Dimensions | 3 | 6 | — |
| Employee | 4 | 9 | PostalBranch |
| Envelope | 2 | 3 | Dimensions, Packaging |
| ExpressLetter | 2 | 5 | Customer, Letter, Shipment |
| FragileParcel | 2 | 6 | Customer, Parcel, Shipment |
| InsuredParcel | 3 | 6 | Customer, Parcel, Shipment |
| Letter | 2 | 4 | Customer, Shipment |
| MailBag | 7 | 14 | Shipment |
| NotificationService | 3 | 7 | DeliveryNotice, PostalBranch |
| Packaging | 5 | 10 | Dimensions, Shipment |
| Parcel | 3 | 6 | Customer, Shipment |
| Payment | 5 | 7 | — |
| PostalAddress | 4 | 5 | — |
| PostalBranch | 3 | 11 | PostalAddress, Shipment |
| PostalClerk | 1 | 3 | Employee, PostalBranch, Shipment |
| PostalNetwork | 3 | 14 | BranchDirectory, Customer, CustomerDirectory, PostalAddress, PostalBranch, Shipment |
| QueueTicket | 6 | 9 | Customer |
| Receipt | 4 | 5 | Payment |
| RedirectionRequest | 2 | 5 | Customer, CustomerRequest, PostalAddress, Shipment |
| Refund | 4 | 4 | — |
| RegisteredLetter | 2 | 5 | Customer, Letter, Shipment |
| RequestRegistry | 2 | 11 | CustomerRequest, PostalBranch |
| ReturnRequest | 2 | 5 | Customer, CustomerRequest, PostalAddress, Shipment |
| Route | 3 | 7 | RouteStop |
| RouteStop | 4 | 5 | PostalAddress, PostalBranch |
| ServiceCounter | 7 | 12 | Employee, PostalBranch, ServiceQueue, WorkingHours |
| ServiceQueue | 5 | 12 | Customer, PostalBranch, QueueTicket |
| Shipment | 4 | 9 | Customer |
| SortingCenter | 5 | 18 | Dimensions, MailBag, PostalBranch, Shipment, StorageInventory, StorageLocation, StorageZone |
| StorageCell | 6 | 10 | Dimensions, Shipment |
| StorageInventory | 3 | 12 | Dimensions, PostalBranch, Shipment, StorageLocation, StorageZone |
| StorageLocation | 3 | 5 | — |
| StorageZone | 4 | 16 | Dimensions, Shipment, StorageCell |
| TrackingEvent | 5 | 6 | PostalBranch |
| TrackingHistory | 2 | 9 | Shipment, TrackingEvent |
| UniversalEmployee | 0 | 1 | Courier, PostalClerk |
| Vehicle | 6 | 13 | MailBag, Route |
| WorkingHours | 5 | 9 | — |

## Иерархии наследования

- **Отправления (`public`):** `Shipment` → `Letter` (`RegisteredLetter`, `ExpressLetter`), `Parcel` (`FragileParcel`, `InsuredParcel`).
- **Сотрудники (виртуальное ромбовидное, приватное и защищённое наследование):**
  - `UniversalEmployee : public PostalClerk, public Courier` (`PostalClerk` и `Courier` наследуют `virtual public Employee`);
  - `Cashier : public Employee, private CashRegister`;
  - `BranchManager : public Employee, protected AccessPolicy`.
- **Упаковка (`public`):** `Packaging` → `Envelope`, `Box`.
- **Заявки (`public`, Template Method):** `CustomerRequest` → `ReturnRequest`, `RedirectionRequest`, `DamageClaim`.
- **Исключения (`public`):** `std::runtime_error` → `PostalException` → 11 доменных исключений.

## Исключения (12)

- `PostalException` (базовое исключение предметной области, наследует `std::runtime_error`)
- `AccessDeniedException` (1 поле, 1 метод)
- `BranchNotFoundException` (1 поле, 1 метод)
- `CapacityExceededException` (2 поля, 2 метода)
- `CustomerNotFoundException` (1 поле, 1 метод)
- `DuplicateShipmentException` (1 поле, 1 метод)
- `InvalidAddressException` (1 поле, 1 метод)
- `InvalidCustomerException` (1 поле, 1 метод)
- `PaymentNotFoundException` (1 поле, 1 метод)
- `RefundLimitException` (2 поля, 2 метода)
- `ShipmentNotFoundException` (1 поле, 1 метод)
- `ShipmentStateException` (3 поля, 3 метода)

## Итоговая статистика

| Показатель | Значение | Требование |
|---|---:|---:|
| Доменные классы (всего с исключениями) | 50 (62) | ≥ 50 |
| Поля (доменные + исключения) | 189 (175 + 14) | ≥ 150 |
| Содержательные поведения (всего методов) | 238 (416) | ≥ 100 |
| Ассоциации между классами | 112 | ≥ 30 |
| Собственные классы исключений | 12 | ≥ 12 |
| Юнит-тесты и покрытие строк | 244 теста, 99.52% | > 90% |
