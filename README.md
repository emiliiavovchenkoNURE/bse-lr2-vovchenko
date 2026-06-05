# Лабораторна робота 2
**Тема:** Моделювання програмної системи засобами UML
**Автор:** Вовченко Емілія, група ПЗПІ-25-5
**Проєкт:** CraftTools

## Крок 1-2. Функціональні вимоги (FR)
* **FR-01:** Пошук ресурсів за назвою.
* **FR-02:** Фільтрація ресурсів за категоріями (Design, Dev, Productivity).
* **FR-03:** Перегляд детальної картки ресурсу з прев'ю.
* **FR-04:** Модерація та публікація нових посилань адміністратором.
* **FR-05:** Збереження в «Обране» для зареєстрованого користувача.
* **FR-06:** Форма «Запропонувати свій ресурс».

## Крок 3. Діаграма прецедентів (Use Case)
```mermaid
flowchart LR
    Guest([Гість])
    AuthUser([Зареєстрований користувач])
    Admin([Адміністратор])

    subgraph CraftTools
        UC1([Пошук ресурсів])
        UC2([Фільтрація ресурсів])
        UC3([Перегляд картки ресурсу])
        UC4([Додавання в 'Обране'])
        UC5([Запропонувати ресурс])
        UC6([Модерація ресурсів])
        UC7([Аутентифікація])
    end

    Guest --> UC1
    Guest --> UC2
    Guest --> UC3
    Guest --> UC7
    
    AuthUser --> UC4
    AuthUser --> UC5
    
    Admin --> UC6
    
    UC4 -. include .-> UC7
    UC5 -. include .-> UC7
```

## Крок 4. Діаграма класів (Class Diagram)
```mermaid
classDiagram
    class User {
        -int userId
        -String email
        -String role
        +login() boolean
    }
    
    class Resource {
        -int resourceId
        -String title
        -String url
        -boolean isApproved
        +getDetails() String
    }
    
    class Category {
        -int categoryId
        -String name
        +filterResources() List
    }
    
    class FavoriteList {
        -int listId
        +addResource(Resource res) void
        +removeResource(Resource res) void
    }
    
    class Admin {
        +approveResource(Resource res) void
        +deleteResource(Resource res) void
    }

    User <|-- Admin : extends
    User "1" -- "1" FavoriteList : owns
    FavoriteList "1" o-- "*" Resource : contains
    Category "1" -- "*" Resource : groups
```

## Крок 5. Діаграма послідовності (Sequence Diagram)
```mermaid
sequenceDiagram
    actor Користувач
    participant Система Auth
    participant Картка Ресурсу
    participant База Даних

    Користувач->>Система Auth: Запит на додавання в обране
    Система Auth-->>Користувач: Перевірка статусу (Зареєстрований?)
    
    alt Користувач не авторизований
        Система Auth-->>Користувач: Вимога увійти в акаунт
    else Користувач авторизований
        Користувач->>Картка Ресурсу: Натискання кнопки "Додати в Обране"
        Картка Ресурсу->>База Даних: Збереження resourceId для userId
        База Даних-->>Картка Ресурсу: Підтвердження збереження
        Картка Ресурсу-->>Користувач: Сповіщення "Успішно додано"
    end
```

## Крок 6. Матриця трасовності
| Вимога | Use Case | Класи | Sequence |
| :--- | :--- | :--- | :--- |
| FR-01 | UC1 (Пошук) | Resource, Category | — |
| FR-02 | UC2 (Фільтрація) | Resource, Category | — |
| FR-03 | UC3 (Перегляд картки) | Resource | — |
| FR-04 | UC6 (Модерація) | Admin, Resource | — |
| FR-05 | UC4 (Обране) | User, FavoriteList, Resource | SD-01 (Додавання в обране) |
| FR-06 | UC5 (Запропонувати) | User, Resource | — |