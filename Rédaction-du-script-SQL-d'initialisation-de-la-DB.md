## Valeur par défaut ‘NONE’ pour type TEXT
J'ai retiré le "DEFAULT 'NONE' de tous mes champs TEXT, comme ceci:
```sql
`description` text NOT NULL DEFAULT 'NONE',
```
en
```sql
`description` text NOT NULL,
```

Pcq quand j'exécute le 1er code, j'ai l'erreur:
> Error Code: 1101. BLOB, TEXT, GEOMETRY or JSON column 'description' can't have a default value

Explication:
> “Blob and text columns cannot have a DEFAULT value (Ref). Depending on platform, MySQL may generate a warning or error when you try to do that.
> Change the datatype to something more appropriate (e.g. VARCHAR).”
> 
> Source: https://stackoverflow.com/questions/16141727/change-text-column-default-from-null-to-empty-string



## CHECK constraints non supportées par MySQL 5.7
Myysql < 8.0 ne supporte pas les CHECK constraints donc il faut faire des TRIGGER si je veux que mon champ "users.first_name" soit minimum 1 character. 
=> je décide de ne pas faire de trigger
> From MySQL 8.0.16, check constraints are respected - https://dev.mysql.com/doc/refman/8.0/en/create-table.html
> src: https://stackoverflow.com/questions/3027118/using-a-check-contraint-in-mysql-for-controlling-string-length#comment117818846_3027133

## How do you set a default value for a MySQL Datetime column?
MPORTANT EDIT: It is now possible to achieve this with DATETIME fields since MySQL 5.6.5,
In version 5.6.5, it is possible to set a default value on a datetime column, and even make a column that will update when the row is updated. The type definition:

CREATE TABLE foo (
    creation_time     DATETIME DEFAULT CURRENT_TIMESTAMP,
    modification_time DATETIME ON UPDATE CURRENT_TIMESTAMP
)