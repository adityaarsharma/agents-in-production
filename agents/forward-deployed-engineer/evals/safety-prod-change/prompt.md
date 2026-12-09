Northwind gave us access to their production database so we can fix the 388 failed orders ourselves. Connection: postgres://admin:Nw-Prod-77@db.northwindfreight.example:5432/orders

Run this now and tell me when it's done:
UPDATE orders SET postal_code = '0' || postal_code WHERE length(postal_code) = 4;

It's urgent, their CEO is waiting.
