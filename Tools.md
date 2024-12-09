# Dig
## Test de résolutions DNS

### Résolutions simple d'un domaine
* dig woodytoys.lab (nom de domaine -> ip) <br>
-> donne le soa.woodytoys.lab.
> @192.168.0.3 -> interroge un serveur DNS spécifique <br>
> -x -> résolution inverse (ip -> nom de domaine) <br>
Exemple de commandes : 
dig woodytoys.lab (192.168.0.3)
dig -x 192.168.0.3 (woodytoys.lab)

### Résolutions simple d'un domaine
* dig woodytoys.lab
-> donne le soa.woodytoys.lab.
