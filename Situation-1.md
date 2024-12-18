Nom : Zebiri Saad, Nzeyimana Akbar

Classe : 2TM2

Date : 18/12/2024




## Symptomes observés 

#### 1. Les résultats montrent que les deux noms de domaine (www.woodytoys.lab et `blog.woodytoys.lab` ) se résolvent correctement vers l'adresse IP 192.168.0.4. Le serveur répond aux requêtes ICMP (ping) sans perte de paquets, confirmant que la connectivité réseau et la résolution DNS fonctionnent correctement.




![image](https://github.com/user-attachments/assets/d99c4d63-c0ad-406b-b579-14cddcae50f9)


#### 2. La capture Wireshark montre que les requêtes DNS pour www.woodytoys.lab et blog.woodytoys.lab sont résolues par le serveur DNS. L'adresse `192.168.0.4` est renvoyée pour www.woodytoys.lab, tandis que blog.woodytoys.lab est un alias (CNAME) qui pointe également vers `192.168.0.4`. 


![Capture d'écran 2024-12-11 203550](https://github.com/user-attachments/assets/636e6c6f-5188-4771-8c18-93c0b8964167)


#### 3. La résolution DNS fonctionne correctement pour l'adresse `blog.woodytoys.lab`. Le serveur DNS répond sans erreur et retourne un enregistrement CNAME pointant vers `www.woodytoys.lab`, lequel est associé à l'adresse IP `192.168.0.4`. Cela confirme que le processus de résolution de noms est opérationnel et que les requêtes DNS aboutissent avec succès


![Capture d'écran 2024-12-11 205746](https://github.com/user-attachments/assets/977b5442-4aac-44e7-8591-6a0b163215fe)
![Capture d'écran 2024-12-11 205808](https://github.com/user-attachments/assets/d24fd2ca-72f2-4f3a-8445-bdb8da25c4a6)



#### 4. Nous avons tester les réponses HTTP avec `links`. Les commandes `links` pour accéder aux domaines www.woodytoys.lab et blog.woodytoys.lab 

      Nous avons utilisé : 
      ```

      links www.woodytoys.lab 
      links blog.woodytoys.lab 

      ```
![Capture d'écran 2024-12-18 201349](https://github.com/user-attachments/assets/57983b94-a4de-4121-8c1d-e3899c58c24c)

Les deux commandes links http://www.woodytoys.lab et links http://blog.woodytoys.lab retournent exactement le même contenu. Dans les deux cas, la page affichée contient le message "Bienvenue!" sous le titre "WWW". Cela indique que les deux adresses pointent vers le même répertoire ou la même configuration sur le serveur, au lieu d'afficher des contenus distincts pour chaque site. 


#### 5. Avant de me lancer dans les fichiers du www je vais verifier la syntax des fichiers de configuration d'apache

![image](https://github.com/user-attachments/assets/155338ab-969f-47d6-847a-fd29f437ec4e)

Nous avons executés commande apache2ctl configtest pour vérifier la syntaxe des fichiers de configuration d'Apache. Le résultat obtenu est `"Syntax OK"`, ce qui confirme qu'aucune erreur de syntaxe n'est présente dans les fichiers de configuration.

#### 6. Verification des ports qui sont ecoutées

![image](https://github.com/user-attachments/assets/d972263f-65f0-4bb2-bb25-c0b2d1912e72)

Les ports 80 (HTTP standard) et 8000 étaient ouverts et en écoute, montrant que le serveur est capable de gérer des connexions sur ces deux ports. Cela pourrait indiquer qu’un des Virtual Hosts a été configuré pour utiliser le port 8000 au lieu du port 80.


#### 7. Verification des Virtual Hosts 

![image](https://github.com/user-attachments/assets/7c094cb9-0df2-4881-8d3e-73136b0d27b8)

La commande `apache2ctl -S` affiche la configuration des Virtual Hosts d'Apache. On observe que le site `blog.woodytoys.la`b est configuré pour écouter sur le `port 8000`, tandis que` www.woodytoys.lab` utilise le` port 80`. Cela explique pourquoi les deux adresses n'affichent pas de contenu distinct par défaut, le blog étant associé à un port différent de celui du site principal.

#### 8. Verification des configurations des Virtual Hosts

Pour ca on va utiliser la commande `cat blog-woodytoys-lab.conf` fichier qui se trouve dans `/etc/apache2/sites-available/`


![image](https://github.com/user-attachments/assets/19201839-d669-44d9-8880-a5813b4156ce)

Le fichier de configuration `blog-woodytoys-lab.conf` montre que le Virtual Host pour `blog.woodytoys.lab` est configuré pour écouter sur le port 8000 au lieu du port 80. Le DocumentRoot pointe vers `/var/www/html/blog/`, ce qui signifie que le contenu du blog est correctement défini mais inaccessible via le port HTTP standard. Cette configuration explique pourquoi le site nécessite d'indiquer explicitement le `port 8000` dans l'URL pour y accéder.

## Description du probleme : 

Le site `blog.woodytoys.la`b affiche le même contenu que www.woodytoys.lab, bien qu'il ait son propre répertoire configuré dans Apache. Après analyse, il a été identifié que le Virtual Host du blog est configuré pour écouter sur le `port 8000` au lieu du port standard 80, utilisé par le site principal. En conséquence, pour accéder au blog, il est nécessaire de préciser explicitement le `port 8000` dans l'URL, ce qui n'est pas prévu pour un usage normal. Cette configuration entraîne une confusion dans l'affichage des contenus lorsque l'on tente d'accéder au blog via le port 80.

## Proposition de solution :

1. Modifier la configuration du fichier blog-woodytoys-lab.conf pour remplacer `<VirtualHost *:8000>` par `<VirtualHost *:80>`.

* grâce a la commande : 

![image](https://github.com/user-attachments/assets/2df280a4-8818-4402-8edd-343c8ea11464)

* On voit bien le contenu qu il faut modifié :

![image](https://github.com/user-attachments/assets/825c67fc-4fde-4d57-8d68-346afe4244c7)

* Version modifié : 

![image](https://github.com/user-attachments/assets/26e78ee5-ac82-4d91-b4d6-16c022e92e03)

On peut execute ces comment pour activer et relancer le Virtual Host : 

```
a2ensite blog.woodytoys.lab.conf
apache2ctl restart apache2

```

Solution verifiée : 

![image](https://github.com/user-attachments/assets/5c42790c-506e-4ac5-9ed1-2269bfd4bb77)
![image](https://github.com/user-attachments/assets/132644bd-05c3-44ca-b73a-024fb8ab14e4)

En executant la commande links a nouveau on peut voir que le blog s affiche correctement, ca montre que le probleme venait bien du port et que le Virtual Host est fonctionnel maintenant 






