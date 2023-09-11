Создаём pod 

`$ podman pod create --name nextcloud -p 80:80/tcp `


Есди выведим список образов то увидим что мог появится localhost/podman-pause

```
    
$ podman images

REPOSITORY                     TAG               IMAGE ID      CREATED        SIZE`

localhost/podman-pause         4.4.4-1680816503  a08f56ae6728  3 days ago     62.1 kB
```

При попытке добавить контейне в под


```
$ podman run --init -dt --pod nextcloud  -v /catatonit localhost/alt_caddy:1.0
```


появляется ошибка вида


```
$ podman run --init -dt --pod nextcloud  localhost/alt_caddy:1.0

Error: cannot get namespace path unless container 7d236b925d15fb041f64e9654bbbfc485d1c2c237e4de9f9cd9265bad5e96051 is running: container is stopped
```
Если изучим этот контейнер
```
$ podman container inspect 7d236b925d15fb041f64e9654bbbfc485d1c2c237e4de9f9cd9265bad5e96051
```

в поле ImageName увидим что это тот самый "ImageName": ```    "localhost/podman-pause:4.4.4-1680816503" ```


Попытки щапутсить его вручную завершатся ошибкой


```
$ podman run localhost/podman-pause:4.4.4-1680816503

{"msg":"exec container process (missing dynamic library?) /catatonit: No such file or directory","level":"error","time":"2023-09-11T06:15:28.145926Z"}

```
Чтобы обойти всё это гавнище нужно использовать другой контейнер pause при создании пода:


``` $ podman pod create --name nextcloud -p 443:443 --infra-image k8s.gcr.io/pause:3.2 ```

Теперь добавление контейнар в под пройдёт без ошибок

```
$ podman run -dt --pod nextcloud localhost:5000/alt_caddy:1.1

68f9c0cdb45214f63dcdde93c065f0fa271c23b754a6f9089ed70af483742963
```






