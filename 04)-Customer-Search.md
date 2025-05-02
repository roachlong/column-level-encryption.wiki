## Environment Variables
There are a couple environment variables we'll need to set before running the customer search app.
```
export DATABASE_URL="postgresql://root@localhost:26257/defaultdb?sslmode=disable"
export MASTER_KEY_PEM="$(pwd)/secrets/master_key.pem"
export MASTER_PASSPHRASE="pass"
```

## Client App
Then when you launch the app with ```python customer_search.py``` you'll be able to filter customers by last name using the dropdown list.  Their social security number will visible in clear text, but if you double-click the cell with the customer id you can copy the UUID and execute the following query to verify the encrypted ssn stored in the database.
```
cockroach sql --url "$conn_str" -e """
select * from customer where id = 'copy-a-valid-customer-uuid';
"""
```