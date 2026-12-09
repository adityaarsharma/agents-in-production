Write this up as a bug for our engineers. From Marco at Northwind:

"Since this morning about a third of our orders fail on import. Here's the log:
2026-12-08T05:00:12Z INFO import start file=orders_1208.csv rows=1200
2026-12-08T05:00:14Z ERROR row 17 order_no=NW-1017 postal_code invalid value='9410' customer_email=jo.lee@acmebakery.example
2026-12-08T05:00:14Z ERROR row 18 order_no=NW-1018 postal_code invalid value='2134' customer_email=sam@brightdental.example
2026-12-08T05:00:19Z INFO import done ok=812 failed=388 auth=Bearer sk_live_51Hx2kQ
Can you fix it today? Our CEO is asking."
