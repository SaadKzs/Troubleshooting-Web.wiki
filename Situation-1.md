## Symptomes observés 

1. Les résultats montrent que les deux noms de domaine (www.woodytoys.lab et `blog.woodytoys.lab` ) se résolvent correctement vers l'adresse IP 192.168.0.4. Le serveur répond aux requêtes ICMP (ping) sans perte de paquets, confirmant que la connectivité réseau et la résolution DNS fonctionnent correctement.

![image](https://github.com/user-attachments/assets/d99c4d63-c0ad-406b-b579-14cddcae50f9)

2. La capture Wireshark montre que les requêtes DNS pour www.woodytoys.lab et blog.woodytoys.lab sont résolues par le serveur DNS. L'adresse `192.168.0.4` est renvoyée pour www.woodytoys.lab, tandis que blog.woodytoys.lab est un alias (CNAME) qui pointe également vers `192.168.0.4`. 

![Capture d'écran 2024-12-11 203550](https://github.com/user-attachments/assets/636e6c6f-5188-4771-8c18-93c0b8964167)

3. Nous avons ttester les réponses HTTP avec `links`. Les commandes `links` pour accéder aux domaines www.woodytoys.lab et blog.woodytoys.lab renvoient une erreur indiquant que les fichiers nécessaires ne sont pas trouvés sur le serveur.

      Nous avons utilisé : 
      ```

      links www.woodytoys.lab 
      links blog.woodytoys.lab 

      ```

![Capture d'écran 2024-12-11 202639](https://github.com/user-attachments/assets/dc5a9bf2-1572-4453-84c5-350c347667a4)
![Capture d'écran 2024-12-11 202943](https://github.com/user-attachments/assets/6f474952-1eb6-40cf-907e-0110d1292fc7)

4. Nous avons decide d'interroger les serveurs DNS, Les tests dig montrent que la résolution DNS fonctionne correctement. La connectivité réseau et les noms de domaine sont opérationnels. Cependant, le fait que les deux domaines soient associés à la même adresse IP (et le CNAME de `blog.woodytoys.lab` pointant vers www.woodytoys.lab) nécessite une configuration spécifique sur le serveur web pour servir des contenus distincts.

![Capture d'écran 2024-12-11 205746](https://github.com/user-attachments/assets/977b5442-4aac-44e7-8591-6a0b163215fe)
![Capture d'écran 2024-12-11 205808](https://github.com/user-attachments/assets/d24fd2ca-72f2-4f3a-8445-bdb8da25c4a6)




