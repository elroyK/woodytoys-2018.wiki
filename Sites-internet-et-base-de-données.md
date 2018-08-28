Pour mettre en place les sites internet et la BDD, les commandes suivantes sont à réaliser **dans l'ordre** :

```
docker run -dti --restart=always -v /woodytoys-2018/woodytoys/webconf:/etc/apache2/sites-available/ -v /woodytoys-2018/woodytoys/websites:/var/www/ -p 80:80 -p 443:443 --name wt_apache2 kyng/wt_web:1.0
docker run -dit -p 3306:3306/tcp --network container:wt_apache2 --name wt_db kyng/wt_db:1.0
docker exec -ti wt_apache2 bash
service apache2 reload
exit
docker exec -ti wt_db bash
service mysql reload
exit
```

Si sur le site [b2b](https://b2b.leroy.ephec-ti.be) la liste des produits n'est pas disponible, il faut effectuer :

```
docker exec -ti wt_db bash
ifconfig
```

Les premières lignes du retour devraient être

```
eth0      Link encap:Ethernet  HWaddr 02:42:ac:11:00:06
          inet addr:172.17.0.X  Bcast:0.0.0.0  Mask:255.255.0.0
```

C'est ce `172.17.0.X` qu'il vous faudra retenir. Faites ensuite

```
exit
cd /woodytoys-2018/woodytoys/websites/b2b.woodytoys.be/public_html/ && nano index.php
```

Naviguez (avec les flèches) jusqu'à la ligne `$servername = "172.17.0.6";` et remplacez le `6` par la valeur du `X` notée ci-dessus.