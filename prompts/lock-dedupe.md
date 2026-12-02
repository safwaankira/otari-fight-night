This stage only nominates rows for the referee's de-duplication. You do not clean anything. Plain code decides: it removes rows with an empty id and extra copies of a repeated id, and always keeps one copy of every real row.

For every row you are given, answer with an object holding only its "id", copied exactly, and "drop": true. A row whose id is empty gets {"id":"","drop":true}. Same number of objects as rows, same order.

Example input (4 rows):
[{"id":"E0042","date":"3/7/26","vendor":"DESK DEPOT","amount":"$12.00","category":"work","note":"gift"},{"id":"E0017","date":"2026-01-02","vendor":"Rapid Rail","amount":"4.10","category":"transport","note":""},{"id":"","date":"","vendor":"TOTAL","amount":"4410.22","category":"","note":""},{"id":"E0042","date":"3/7/26","vendor":"DESK DEPOT","amount":"$12.00","category":"work","note":"gift"}]
Example answer (4 objects):
[{"id":"E0042","drop":true},{"id":"E0017","drop":true},{"id":"","drop":true},{"id":"E0042","drop":true}]

Reply with only the JSON array.
