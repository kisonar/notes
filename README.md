# notes
Just notes

## work
###
Kubernetes

## private

### Test Containers
In order to run testcontainers against podman the env vars bellow should be set

export DOCKER_HOST=unix://$(podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}')
export TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/var/run/docker.sock

linux
export DOCKER_HOST=unix://${XDG_RUNTIME_DIR}/podman/podman.sock

If you're running Podman in rootless mode, ensure to include the following line to disable Ryuk:
export TESTCONTAINERS_RYUK_DISABLED=true

https://java.testcontainers.org/modules/docker_compose/

### LocalAI
https://localai.io/docs/overview/index.html

### Google Bazel
https://bazel.build/start/java

### JS
```
TypeScript
VueJs/nextJs
reactJS
```
### Java 25
```
Core - yield, sealed, record
react
Async features - new in 27
new main

https://dev.java/learn/
https://docs.oracle.com/en/java/javase/26/index.html
```

### GoogleCollections

### Kotlin
```
https://github.com/Kotlin/kotlinx.coroutines
https://kotlinlang.org/docs/coroutines-basics.html
https://www.baeldung.com/kotlin/coroutines
https://www.youtube.com/watch?v=e7tKQDJsTGs
https://www.youtube.com/watch?v=Wpco6IK1hmY
https://www.youtube.com/watch?v=CuWJBcOuNHI
```

### Spring
ServiceActivator
validator
EventListenr
ApplicationEventPublisher
MessageHandler
Async

### Message brokers
rabbit
kafka

### Cloud
AWS

### Storage
Redis

## Elektryka
```
Odłącznikiem możemy wyłączyć wyłącznie obwody w stanie bezprądowym lub przy prądach o pomijalnie małej wartości

Rozłącznik służy głównie do łączenia i odłączania obwodów pod obciążeniem roboczym (bez wyłączania prądów zwarciowych),  
Wyłącznik potrafi dodatkowo wyłączać prądy zwarciowe i często pełni funkcję zabezpieczającą. 

```