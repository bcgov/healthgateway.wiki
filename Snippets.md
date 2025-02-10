## OpenShift Snippets

### Certificates

Check the expiry of the EMPI cert:
```console
-
```


### Redis

Flush the Redis cluster from any node in the cluster:
1. Get a list of pods.
```console
 oc get pods
```
2. Look up port for redis pod.
```console
 oc describe pod <redis-pod-name>
```
3. Go to a Redis pod.
```console
 oc rsh <redis-pod-name>
```
4. Enter command to flush cache.
```console
 redis-cli -h $(redis-cli -p <sentinal-port-number> --raw sentinel get-master-addr-by-name healthgateway | sed -n '1p') -p $(redis-cli - p <sentinal-port-number> --raw sentinel get-master-addr-by-name healthgateway | sed -n '2p') FLUSHALL
```
Example: redis-cli -h $(redis-cli -p 26379 --raw sentinel get-master-addr-by-name healthgateway | sed -n '1p') -p $(redis-cli -p 26379 --raw sentinel get-master-addr-by-name healthgateway | sed -n '2p') FLUSHALL
```


