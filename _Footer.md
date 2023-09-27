## OpenShift Recipes

### Redis

Flush the Redis cluster:

```console
redis-cli -c --cluster call $REDIS_SERVICE_HOST:$REDIS_SERVICE_PORT flushall --cluster-only-masters
```