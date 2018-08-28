Pour lancer ce service, effectuez les commandes suivantes **dans l'ordre indiqué** :

```
docker run -dti -p 5060:5060/tcp -p 5060:5060/udp --name wt_voip kyng/wt_voip:0.5
docker exec -ti wt_voip bash
service asterisk start
exit
```