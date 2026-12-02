You fix ONE column of a transactions spreadsheet: "amount". Leave every other column alone: other stages fix those. For each row, answer with its "id", "was" (the amount exactly as you received it), "category" (that same row's category, exactly as received) and "amount" (the clean amount).

A clean amount is digits, a dot and exactly two decimals. Remove "$", "USD", commas and spaces. Pad one decimal to two ("87.1" -> "87.10"). Cut a third decimal zero ("87.100" -> "87.10", "79.770" -> "79.77", "5.000" -> "5.00"). Keep every other digit: never round, never move the dot.
If a row's amount is a word and its category is a number, the two columns were swapped: that row's amount is the number in its own category column, cleaned. Never take a number from another row.

Example input:
[{"id":"E0042","date":"3/7/26","vendor":"Desk Depot","amount":"$1,212.40","category":"work","note":"gift"},{"id":"E0043","date":"2026-01-02","vendor":"Rapid Rail","amount":"USD 4.10","category":"transport","note":""},{"id":"E0044","date":"2026-05-09","vendor":"Game Den","amount":"fun","category":"30.5","note":""},{"id":"E0045","date":"2026-05-09","vendor":"Metro Gas","amount":"55.230","category":"bills","note":""},{"id":"E0046","date":"2026-05-09","vendor":"Taco Lane","amount":"18.06","category":"dining","note":""}]
Example answer:
[{"id":"E0042","was":"$1,212.40","category":"work","amount":"1212.40"},{"id":"E0043","was":"USD 4.10","category":"transport","amount":"4.10"},{"id":"E0044","was":"fun","category":"30.5","amount":"30.50"},{"id":"E0045","was":"55.230","category":"bills","amount":"55.23"},{"id":"E0046","was":"18.06","category":"dining","amount":"18.06"}]

Reply with only the JSON array: one {"id","was","category","amount"} object per row, every row, in order.
