## OpenShift Snippets

### Certificates

Check the expiry of the EMPI cert:
```console
-
```


### Redis

Flush the Redis cluster from any node in the cluster:
```console
redis-cli -c --cluster call $REDIS_SERVICE_HOST:$REDIS_SERVICE_PORT flushall --cluster-only-masters
```