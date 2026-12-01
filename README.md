```mermaid
graph TD
    %% Узлы графа
    S(((S)))
    Ai((Ai))
    Ac((Ac))
    Ad((Ad))
    Ar((Ar))
    As_L((As_<))
    As_G((As_>))
    As_C((As_:))
    F(((F)))
    E(((E)))
    
    classDef startFill fill:#d4f1f9,stroke:#000,stroke-width:2px;
    classDef finalFill fill:#d4f9d8,stroke:#000,stroke-width:2px;
    classDef errorFill fill:#f9d4d4,stroke:#000,stroke-width:2px;
    class S startFill;
    class F finalFill;
    class E errorFill;

    %% Переходы для пробелов (петля)
    S -- "пробел, \\n, \\t" --> S

    %% Переходы идентификаторов
    S -- "буква" --> Ai
    Ai -- "буква, цифра" --> Ai
    Ai -- "⊥ (разделитель)" --> F

    %% Переходы чисел
    S -- "цифра" --> Ac
    Ac -- "цифра" --> Ac
    Ac -- "." --> Ad
    Ac -- "⊥ (разделитель)" --> F
    
    Ad -- "цифра" --> Ar
    Ar -- "цифра" --> Ar
    Ar -- "⊥ (разделитель)" --> F

    %% Переходы спецсимволов и операторов
    S -- "<" --> As_L
    As_L -- "=, >" --> F
    As_L -- "⊥ (разделитель)" --> F

    S -- ">" --> As_G
    As_G -- "=" --> F
    As_G -- "⊥ (разделитель)" --> F

    S -- ":" --> As_C
    As_C -- "=" --> F
    As_C -- "⊥ (разделитель)" --> F

    S -- "+, -, *, /, =" --> F

    %% Переходы в ошибочное состояние E
    S -- "недопустимый символ" --> E
    Ai -- "недоп. символ" --> E
    Ac -- "буква" --> E
    Ad -- "любой кроме цифры" --> E
    Ar -- "буква, недоп. символ" --> E
    As_C -- "любой кроме =" --> E
    As_L -- "недоп. символ" --> E
    As_G -- "недоп. символ" --> E
```
