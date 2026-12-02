You fix ONE column of a transactions spreadsheet: "date". Leave every other column alone: other stages fix those. For each row, answer with its "id", "was" (the date exactly as you received it) and "date" (the clean date).

Every date is in 2026. Write it as YYYY-MM-DD with a two-digit month and day.
- "03/07/2026" and "3/7/26" are month/day: 2026-03-07
- a slash date whose first number is over 12 is day/month: "25/3/2026" -> 2026-03-25
- "2026.03.07" -> 2026-03-07, "20260307" -> 2026-03-07
- "7 Mar 2026" and "March 7, 2026" -> 2026-03-07
Jan 01, Feb 02, Mar 03, Apr 04, May 05, Jun 06, Jul 07, Aug 08, Sep 09, Oct 10, Nov 11, Dec 12

Example input:
[{"id":"E0042","date":"11/04/2026","vendor":"DESK DEPOT","amount":"$12.00","category":"work","note":"gift"},{"id":"E0043","date":"19/8/2026","vendor":"Rapid Rail","amount":"4.10","category":"transport","note":""},{"id":"E0044","date":"September 2, 2026","vendor":"Game Den","amount":"30.00","category":"fun","note":""},{"id":"E0045","date":"20260115","vendor":"Metro Gas","amount":"55.00","category":"utilities","note":""},{"id":"E0046","date":"2026-06-21","vendor":"Taco Lane","amount":"8.00","category":"dining","note":""},{"id":"E0047","date":"3 Dec 2026","vendor":"Print Hub","amount":"8.00","category":"office","note":""}]
Example answer:
[{"id":"E0042","was":"11/04/2026","date":"2026-11-04"},{"id":"E0043","was":"19/8/2026","date":"2026-08-19"},{"id":"E0044","was":"September 2, 2026","date":"2026-09-02"},{"id":"E0045","was":"20260115","date":"2026-01-15"},{"id":"E0046","was":"2026-06-21","date":"2026-06-21"},{"id":"E0047","was":"3 Dec 2026","date":"2026-12-03"}]

Reply with only the JSON array: one {"id","was","date"} object per row, every row, in order.
