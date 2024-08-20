## OpenShift Snippets

### Certificates

Check the expiry of the EMPI cert:
```console
-
```


### Redis

Flush the Redis cluster from any node in the cluster:
1. Go to a Redis pod.
```console
 oc get pods
 oc rsh <redis-pod-name> Example: dev-redis-0
```
2. Look up port for redis pod.
```console
 oc describe pod <redis-pod-name> Example: dev-redis-0

 Ports: 
 6379/TCP - master node
 26379/TCP - sentinal
```
3. Enter command to flush cache.
```console
 redis-cli -h $(redis-cli -p <sentinal-port-number> --raw sentinel get-master-addr-by-name healthgateway | sed -n '1p') -p $(redis-cli - p <sentinal-port-number> --raw sentinel get-master-addr-by-name healthgateway | sed -n '2p') flushall

 Example: 

 redis-cli -h $(redis-cli -p 26379 --raw sentinel get-master-addr-by-name healthgateway | sed -n '1p') -p $(redis-cli -p 26379 --raw   sentinel get-master-addr-by-name healthgateway | sed -n '2p') flushall
```