## Verify Unencrypted Files
Log into a cockroach node and peek at one of the data store files
```
docker exec -it us-east /bin/bash
cockroach debug pebble sstable scan cockroach-data/008014.sst
```

## Master Encryption Key
Create an encryption key and restart the cockroachdb nodes with the --enterprise-encryption option
```
cockroach gen encryption-key -s 128 secrets/aes-128.key
cockroach start-single-node --insecure --store=./data --enterprise-encryption=path=./data,key=./aes-128.key,old-key=plain
```

## Verify Encrypted Files
Log into a cockroach node, stop the cockroach process, and check the encryption status
```
docker inspect us-east
...
            {
                "Type": "volume",
                "Name": "pg-crdb-mr-migration_node1",
                "Source": "/var/lib/docker/volumes/pg-crdb-mr-migration_node1/_data",
                "Destination": "/cockroach/cockroach-data",
                "Driver": "local",
                "Mode": "z",
                "RW": true,
                "Propagation": ""
            }
...
docker-compose down
colima ssh
cd /Users/jleelong/workspace/pg-crdb-mr-migration

docker run --name sst-list \
  -v pg-crdb-mr-migration_node1:/cockroach/cockroach-data \
  alpine sh -c 'find /cockroach/cockroach-data -name "*.sst" -exec basename {} \; | sort > /cockroach/cockroach-data/sst_list.txt'
docker cp sst-list:/cockroach/cockroach-data/sst_list.txt ./sst_list.txt
docker rm sst-list

docker run --rm -it \
  -v pg-crdb-mr-migration_node1:/cockroach/cockroach-data \
  -v ./settings/aes-128.key:/usr/local/etc/secrets/master.key:ro \
  cockroachdb/cockroach:v24.3.14 \
  debug encryption-status \
  --enterprise-encryption=path=/cockroach/cockroach-data,key=/usr/local/etc/secrets/master.key,old-key=plain \
  /cockroach/cockroach-data > encrypted_files.txt
exit

jq -r '.[].DataKeys[].Files[] | select(endswith(".sst"))' encrypted_files.txt | sort > encrypted_sst_list.txt
echo $(( $(wc -l < encrypted_sst_list.txt) * 100 / $(wc -l < sst_list.txt) ))% of the files have been encrypted
```