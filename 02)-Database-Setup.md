## Database Configuration
To leverage encryption capabilities in cockroachdb you'll need the connection string to your database, as well as an organization with a temporary license, which we'll provide for the workshop.  We'll store this information as variables in the terminal shell window.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://localhost:26257/defaultdb?sslmode=disable"
organization="Workshop"
license="willBeProvided"
```

Next we can configure our cluster to enable encryption using the variables provided above.
```
cockroach sql --url "$conn_str" -e """
SET CLUSTER SETTING cluster.organization = '$organization';
SET CLUSTER SETTING enterprise.license = '$license';
"""
```

Then we'll execute the sql to create a single credit card transaction table and other objects.  We'll preemptively split the ranges by UUID into 16 proportional buckets.  In this demo we're only encrypting the ssn field of the customer table.
```
cockroach sql --url "$conn_str" -f transaction.sql
```

## Master Encryption Key
For this demonstration we're using a database table for our key registry with envelope encryption using a master key that is stored locally. 
 But it is recommended you use a key vault or dedicated secrets manager for production deployments.  This will offer simplified key management and allow us to leverage asymmetric encryption for our data keys stored in the key registry.  Data keys that are used to encrypt data in CRDB must be symmetric and we will use an initialization vector for each encryption record.  For now we just need to create a master key for our database key registry table.  Your passphrase must be between 4 and 1023 characters.
```
mkdir -p secrets

openssl genpkey \
  -algorithm RSA \
  -aes-256-cbc \
  -pkeyopt rsa_keygen_bits:4096 \
  -out secrets/master_key.pem

openssl rsa \
  -in secrets/master_key.pem \
  -passin pass:<passphrase> \
  -pubout \
  -out secrets/master_key.pub

chmod 600 secrets/master_key.pem
chmod 644 secrets/master_key.pub
```