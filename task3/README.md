# task3 — Анализ данных (SQL)

## Что сделано

Решены три задачи на SQL (диалект PostgreSQL). Для каждой задачи приведено
 решение и объяснение, почему выбран именно такой подход.

## Файлы

| Файл | Содержимое |
|------|------------|
| `block3_sql.md` | Три SQL-задачи с решениями и пояснениями |

## Задачи

### Задача 1 — Вторая по величине уникальная зарплата

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM   Employee
WHERE  salary < (SELECT MAX(salary) FROM Employee);
```

### Задача 2 — Поиск дублирующихся email

```sql
SELECT   email
FROM     Person
GROUP BY email
HAVING   COUNT(*) > 1;
```

### Задача 3 — Клиенты без заказов

```sql
SELECT c.name
FROM   Customers c
LEFT JOIN Orders o ON o.customerId = c.id
WHERE  o.id IS NULL;
```
