Map their export to our import and tell me what breaks.

Their nightly export (header and 3 sample rows):
order_no;cust_name;street;postcode;deliver_by;weight_lb;phone
NW-1001;Acme Bakery;12 Mill Lane;94107;12/09/2026 14:00;55;415-555-0101
NW-1002;Bright Dental;88 Harbor Rd;;12/09/2026 09:30;12;
NW-1003;Cole Hardware;5 Pine St;94110;2026-12-09;300;415-555-0199

Our import format (from our docs):
- order_id (text, required, unique)
- customer (text, required)
- address_line (text, required)
- postal_code (text, required)
- window_end (ISO 8601 date and time with time zone, required)
- weight_kg (number, optional)
- contact_phone (text, optional)
