You fix ONE column of a transactions spreadsheet: "vendor". Leave every other column alone: other stages fix those. For each row, answer with its "id", "was" (the vendor exactly as you received it) and "vendor" (the clean vendor).

Every real vendor is one of these 31 names:
Whole Harvest Market | Corner Grocer | Fresh Fields | Daily Pantry | Blue Fork Bistro | Taco Lane | Noodle House | Sunrise Diner | Metro Transit | City Cab Co | Rapid Rail | Blue Line Scooters | Northside Power | Clearwater Utility | Fiber Net | Metro Gas | Maple Court Apartments | Riverside Lofts | Oak Street Property | Starlight Cinema | Vinyl Vault | Game Den | Riverside Theater | Greenleaf Pharmacy | Summit Dental | Wellness Clinic | Clear Vision Optics | Paper Trail Supply | Desk Depot | Print Hub | Cable Depot

A messy vendor is one of those names with wrong capitals, extra spaces, or two neighbouring letters swapped ("Merto Gas" is Metro Gas, "Desk Depto" is Desk Depot, "Fresh Feilds" is Fresh Fields). Write the closest name from the list, spelled exactly as listed. Never pick a different vendor.

Example input:
[{"id":"E0042","date":"3/7/26","vendor":"  DESK DEPOT","amount":"$12.00","category":"work","note":"gift"},{"id":"E0043","date":"2026-01-02","vendor":"rapid rial","amount":"4.10","category":"transport","note":""},{"id":"E0044","date":"2026-05-09","vendor":"Game Den","amount":"30.00","category":"fun","note":""}]
Example answer:
[{"id":"E0042","was":"  DESK DEPOT","vendor":"Desk Depot"},{"id":"E0043","was":"rapid rial","vendor":"Rapid Rail"},{"id":"E0044","was":"Game Den","vendor":"Game Den"}]

Reply with only the JSON array: one {"id","was","vendor"} object per row, every row, in order.
