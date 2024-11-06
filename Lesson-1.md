### 1 
`посмотреть текущий уровень изоляции: show transaction isolation level`<br />
transaction_isolation | read committed

### 2
`начать новую транзакцию в обоих сессиях с дефолтным (не меняя) уровнем изоляции`
`в первой сессии добавить новую запись insert into persons(first_name, second_name) values('sergey', 'sergeev');`
`сделать select from persons во второй сессии`
`видите ли вы новую запись и если да то почему?`
Создал в первой сессии новую транзакцию и вставил запись: `BEGIN; insert into persons(first_name, second_name) values('sergey', 'sergeev');`<br />
Посмотрел из второй сессии `select * from persons;` и увидел результат: <br />
` id | first_name | second_name`<br />
`----+------------+-------------`<br />
  `1 | ivan       | ivanov`<br />
  `2 | petr       | petrov`<br />
`(2 rows)`<br />
Это потому что транзакция в первой сессии не зафиксирована через COMMIT. <br />
`завершить первую транзакцию - commit;`
`сделать select from persons во второй сессии`
`видите ли вы новую запись и если да то почему?` <br />
Вижу новую запись, т.к. транзакция в первой сессии зафиксирована.
### 3
`начать новые но уже repeatable read транзации - set transaction isolation level repeatable read;`
`в первой сессии добавить новую запись insert into persons(first_name, second_name) values('sveta', 'svetova');`
`сделать select* from persons во второй сессии*`
`видите ли вы новую запись и если да то почему?` <br />