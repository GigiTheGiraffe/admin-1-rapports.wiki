# Rapport de troubleshooting DNS 1

- **Auteur :** Martin Loïc
- **Date :** 26/11/2026
- **Usage IA**: Utilisation de Claude Sonnet 5.5 au niveau d'effort Moyen pour corriger la syntaxe, l'orthographe et la lisibilité du travail produit. Aucune reformulation ou aucune création générative de l'IA n'a été utilisée.

---

# 1. Bug Report

## Constat initial

Le fichier de troubleshooting DNS 1 porte sur un bug dans le processus DNS.
Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

1. Démarrer le logiciel GNS3 (version 2.2.49) dans la VM fournie dans le cadre du cours, en s'assurant que cette dernière dispose d'une connectivité Internet.
2. Démarrer les deux postes clients et les deux serveurs.
3. Sur le serveur DHCP : lancer la commande "dhcpd -d".
4. Sur le résolveur DNS et le SOA : lancer la commande "named -g".

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :
<p align="center">
<img width="430" height="351" alt="image" src="https://github.com/user-attachments/assets/f4376da2-7277-48c1-b5c6-3d73e6200128" />
</p>

Sachant que le problème se situe au niveau du DNS : 
1. J'ai essayé de ping "www.woodytoys.lab" à partir du poste "direction". Le ping échoue.
2. J'ai essayé de ping "www.google.com" à partir du poste "direction". Le ping échoue.

# 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

## Connectivité réseau

### Ping

* Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant. Ici, le ping se fera à partir de "direction".

=> Résultat attendu : Réception de messages ICMP Echo Reply.

=> Résultat obtenu : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping, cfr ci-dessous.

<img width="385" height="82" alt="image" src="https://github.com/user-attachments/assets/fc9a3dae-1c31-4a33-b4fd-e8cfa743ec14" />

Conclusion : les postes client disposent d'une connectivité IP. Le DHCP fonctionne (ce n'était 
pas un doute bien sûr)

## Couche Transport

### netstat

Comme l'exercice porte sur le DNS, on va regarder si les deux serveurs "resolver" et "soa" écoutent bien sur les ports 53 en UDP et TCP.

* On vérifie que le logiciel **named** écoute les bons ports sur la machine **resolver**

<img width="491" height="167" alt="image" src="https://github.com/user-attachments/assets/48e939b5-4e5a-4c3c-9145-ce59eca7964a" />

=> Output attendu : On voit que le programme named écoute les ports 53 UDP et TCP activé en local 127.0.0.1 et sur l'adresse IP du resolver 192.168.0.2

=> Output obtenu : On voit ce qu'on attend.


* On vérifie que le logiciel **named** écoute les bons ports sur la machine **soa**

<img width="488" height="166" alt="image" src="https://github.com/user-attachments/assets/f1d8eefa-c75a-47d9-b37b-3a2ff301422b" />

=> Output attendu : On voit que le programme named écoute les ports 53 UDP et TCP activé en local 127.0.0.1 et sur l'adresse IP du SOA 192.168.0.3

=> Output obtenu : On voit ce qu'on attend.

Les deux acceptent des requêtes externes (0.0.0.0:*) donc ils devraient être joignables par le client.

En conclusion, la couche transport fonctionne bien.

## Couche applicative

Suite à la dernière découverte, je pense que le problème se situe au niveau applicatif, potentiellement au niveau du résolveur.

### Ping

En utilisant la commande ping avec "www.google.com", nous avons bien une erreur DNS.

<img width="301" height="23" alt="image" src="https://github.com/user-attachments/assets/9bbb3acb-6296-4055-b662-5d80d25c62e7" />

### Dig

Vu que la résolution de nom est en panne, il est intéressant de vérifier si le résolveur et le SOA fonctionnent via Dig.

_DIG sur le resolveur_

<img width="385" height="232" alt="image" src="https://github.com/user-attachments/assets/017d8d5d-3337-4901-a2c7-5c0a0d5dc86a" />

La demande est refusée. Le problème serait potentiellement ici. L'output attendu aurait été une réponse contenant l'adresse IP de "www.google.com". Or ce n'est pas le cas.

_DIG sur le SOA_

<img width="402" height="255" alt="image" src="https://github.com/user-attachments/assets/25fab0eb-fa0e-4d36-a65f-bc69a0388ec3" />

Le dig fonctionne pour la zone interne du SOA. Nous attendions l'adresse IP de "www.woodytoys.lab" et nous l'avons bien reçu. Le problème n'est potentiellement pas sur le SOA vu qu'il répond au client.

### wireshark

J'analyse la trace wireshark entre le **switch** et le poste client **direction** afin de voir si la requête DNS reçoit une réponse lorsqu'on essaie de ping un site via son nom (ici "www.google.com").

<img width="718" height="79" alt="image" src="https://github.com/user-attachments/assets/2a164e40-f5c0-41b6-8562-ff78790961f2" />

Les échanges DNS visibles ici (avec le filtre DNS) indiquent que : 
* Le resolver reçoit la demande et y répond. Ceci confirme ce que netstat nous indique. La demande est bien traitée donc le processus DNS fonctionne.
* En cliquant sur la trame 7, on voit bien que le port 53 du resolver est utilisé. Cependant nous recevons un refus.

<img width="248" height="104" alt="image" src="https://github.com/user-attachments/assets/7dc9f216-ce9d-426d-a6a4-7a426dc0c55c" />

* En essayant de ping "www.woodytoys.lab" avec le poste "direction", je peux voir sur la trace wireshark enregistrée entre le **switch** et le **resolver** que la requête DNS n'est pas transmise au SOA mais directement refusée.

<img width="678" height="29" alt="image" src="https://github.com/user-attachments/assets/6901e2a2-287f-4abd-bca4-a6ec06e4940f" />

Nous pouvons voir que la réponse n'est pas positive quand on passe par le résolveur alors que la réponse est censée être positive. Plusieurs indices indiquent que le problème vient potentiellement du résolveur. 

### Log 

Nous allons regarder les fichiers de logs du resolveur.
Malheureusement les logs _/var/log/named/*.log_ sont vides.

Nous allons regarder les fichiers de logs du SOA.
Malheureusement les logs _/var/log/named/*.log_ sont vides.

Soit ils sont désactivés soit ils ne reçoivent aucune demande car le port n'est pas accessible. Or netstat nous confirme que les ports sont écoutés et le SOA répond aux requêtes dig concernant sa zone. Le logging est sûrement désactivé.

Cependant, les logs sont affichés en avant plan même s'ils ne sont pas enregistrés.
Je m'attends à voir la demande DNS dans les logs du resolveur et du SOA, dans cet ordre.
Au niveau du résolveur, une nouvelle ligne apparait qui montre que la demande est refusée avec la cause _denied (allow-query-cache did not match)_ : 

`
client @0x73b9a41afe58 192.168.0.11#48065 (www.woodytoys.lab.woodytoys.lab): query (cache) 'www.woodytoys.lab.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
`

Au niveau du SOA, rien n'apparait, ce qui est logique car le resolveur n'a pas fait de requête itérative suite à la requête récursive reçue car elle a été refusée. 

# 3. Identification et description du problème

En prenant en compte les indices trouvés aux étapes différentes:
* La connectivité réseau et la couche transport fonctionnent.
* Les outputs de ping www.google.com et www.woodytoys.lab indiquent un problème de résolution de nom.
* Le résolveur ne répond pas aux requêtes dig mais la requête dig sur le SOA pour www.woodytoys.lab fonctionne. Le SOA s'occupe donc bien de sa zone.
* Sur wireshark, nous pouvons voir que le résolveur envoie une réponse refused lors d'une requête DNS ce qui indique que le poste *direction* n'a pas le droit de faire des requêtes récursives au résolveur.
* L'erreur dans les logs du résolveur montre qu'il pourrait y avoir une erreur au niveau de la définition des adresses IP autorisées à faire des requêtes récursives.

En consultant le fichier de configuration _/etc/bind/named.conf_, on obtient : 

<img width="260" height="322" alt="image" src="https://github.com/user-attachments/assets/17e0139c-fb7f-4935-83a7-232cc5b4a3d0" />

On peut voir que la ligne portant sur les récursions autorisées n'autorise pas le réseau 192.168.0.0/24 mais 192.168.1.0/24. Potentiellement une erreur de frappe lors de la configuration qui cause le bug.

# 4. Proposition de solution

Le problème peut se résoudre rapidement en remplaçant cette adresse réseau par celle du réseau local (192.168.0.0/24) pour accepter de faire des requêtes récursives et en redémarrant le serveur.

Pour vérifier que le bug est bien corrigé, il suffit de reproduire le ping qui mettait le problème en évidence :

<img width="370" height="177" alt="image" src="https://github.com/user-attachments/assets/d5aefd0b-fd44-4924-b718-e596b35f13ca" />

On peut cette fois constater que les adresses "www.google.com" et "www.woodytoys.lab" sont bien résolues en IP, et le ping passe. La résolution de nom est effectuée correctement.
