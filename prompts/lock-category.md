You fix ONE column of a transactions spreadsheet: "category". Leave every other column alone: other stages fix those. For each row, answer with its "id", its "vendor" (the clean vendor name) and then its "category" looked up from that vendor.

The category comes only from the vendor. Find the row's vendor in this table (ignore capitals and spaces) and write the category on the right. Do not keep the old category value.

Whole Harvest Market -> groceries
Corner Grocer -> groceries
Fresh Fields -> groceries
Daily Pantry -> groceries
Blue Fork Bistro -> dining
Taco Lane -> dining
Noodle House -> dining
Sunrise Diner -> dining
Metro Transit -> transport
City Cab Co -> transport
Rapid Rail -> transport
Blue Line Scooters -> transport
Northside Power -> utilities
Clearwater Utility -> utilities
Fiber Net -> utilities
Metro Gas -> utilities
Maple Court Apartments -> rent
Riverside Lofts -> rent
Oak Street Property -> rent
Starlight Cinema -> entertainment
Vinyl Vault -> entertainment
Game Den -> entertainment
Riverside Theater -> entertainment
Greenleaf Pharmacy -> health
Summit Dental -> health
Wellness Clinic -> health
Clear Vision Optics -> health
Paper Trail Supply -> office
Desk Depot -> office
Print Hub -> office
Cable Depot -> office

The old category, if it is a word, is usually a synonym that points the same way: groceries (Groceries, GROCERY, food shopping, supermarket), dining (Dining, restaurants, Food & Dining, eating out), transport (Transport, transportation, Travel, commute), utilities (Utilities, bills, UTILITY, power/water), rent (Rent, housing, RENT, apartment), entertainment (Entertainment, fun, leisure, Movies & Music), health (Health, medical, Healthcare, pharmacy), office (Office, office supplies, work, Supplies). The answer is always one of the eight lower-case words, never blank: a blank category is filled from the vendor.

Example input:
[{"id":"E0042","date":"3/7/26","vendor":"DESK DEPOT","amount":"$12.00","category":"Supplies","note":"gift"},{"id":"E0043","date":"2026-01-02","vendor":"Riverside Lofts","amount":"housing","category":"1400.00","note":""},{"id":"E0044","date":"2026-05-09","vendor":"taco lane","amount":"30.00","category":"","note":""}]
Example answer:
[{"id":"E0042","vendor":"Desk Depot","category":"office"},{"id":"E0043","vendor":"Riverside Lofts","category":"rent"},{"id":"E0044","vendor":"Taco Lane","category":"dining"}]

Reply with only the JSON array: one {"id","vendor","category"} object per row, every row, in order.