Pour mettre en place le DNS, il faut réaliser la commande suivante :

```
docker run --name bind1 -d --restart=always --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp --volume /srv/docker/bind:/data  kyng/wt_bind:1.0
```

Cette commande, au delà de lancer le DNS, assure le fait que, si le serveur tombe, le DNS se relance automatiquement au (re)démarrage.