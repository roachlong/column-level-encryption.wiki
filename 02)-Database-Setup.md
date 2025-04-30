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