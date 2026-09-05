# Backend Wiki

## Общая архитектура бэкенда
```mermaid
graph LR
    User[Пользователь] --> Frontend[Frontend]
    Frontend --> CoreAPI[Core API]
    CoreAPI -->|Запрос на симуляцию| Kafka[Kafka]
    Kafka[Kafka\nОчередь на обработку симуляций] -->|Принятие запроса на симуляцию| SimulationAPI1[Simulation API] 
        Kafka[Kafka\nОчередь на обработку симуляций] -->|Принятие запроса на симуляцию| SimulationAPI2[Simulation API] 
    CoreAPI --> DB[БД]
```

## Процесс симуляции пользовательской системы

