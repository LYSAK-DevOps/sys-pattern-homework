<<<<<<< HEAD
# Расширенные возможности SQL
=======
# Домашнее задание к занятию "`sql-advanced-hw" - `лысак михаил`
>>>>>>> 1c8e641d1f5dd56704deb1da5196a88e287dc31c

Лысак Михаил

<<<<<<< HEAD
## Задание 1

Одним запросом получить информацию о магазине, в котором обслуживается более 300 покупателей: фамилия и имя сотрудника, город магазина, количество покупателей.

```sql
SELECT
    s.first_name || ' ' || s.last_name AS employee,
    ci.city,
    COUNT(c.customer_id) AS customers_count
FROM store st
JOIN staff s        ON s.staff_id = st.manager_staff_id
JOIN address a      ON a.address_id = st.address_id
JOIN city ci        ON ci.city_id = a.city_id
JOIN customer c     ON c.store_id = st.store_id
GROUP BY s.first_name, s.last_name, ci.city
HAVING COUNT(c.customer_id) > 300;
```

Результат:

![Результат задания 1](screenshots/task1.png)

## Задание 2

Получить количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

```sql
SELECT COUNT(*) AS films_count
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```

Результат:

![Результат задания 2](screenshots/task2.png)

## Задание 3

Получить информацию, за какой месяц была получена наибольшая сумма платежей, и количество аренд за этот месяц.

```sql
WITH top_month AS (
    SELECT
        DATE_TRUNC('month', payment_date) AS month,
        SUM(amount) AS total_amount
    FROM payment
    GROUP BY DATE_TRUNC('month', payment_date)
    ORDER BY total_amount DESC
    LIMIT 1
)
SELECT
    tm.month,
    tm.total_amount,
    (SELECT COUNT(DISTINCT p.rental_id)
     FROM payment p
     WHERE DATE_TRUNC('month', p.payment_date) = tm.month
    ) AS rentals_count
FROM top_month tm;
```

Результат:

![Результат задания 3](screenshots/task3.png)
