## Environment Variables
There are a couple environment variables we'll need to set before running the customer search app.
```
export DATABASE_URL="postgresql://root@localhost:26257/defaultdb?sslmode=disable"
export MASTER_KEY_PEM="$(pwd)/secrets/master_key.pem"
export MASTER_PASSPHRASE="pass"
```

## Client App
Now launch the app and 
```
python customer_search.py
```