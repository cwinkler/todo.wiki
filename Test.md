zwo drei vier

```mermaid
graph TD;
    User-->Role;
    Role-->Permission;
    B-->D;
    C-->D;
```

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```

[see here](https://github.com/cwinkler/todo/blob/master/app/Console/Kernel.php#L15-L17)
