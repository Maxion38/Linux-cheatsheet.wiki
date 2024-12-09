## Dig
### Test de DNS ou reverse DNS
* Utilisations / exemples <br>
dig www.woodytoys.lab 
> résolution DNS <br>
> ip de www (192.168.0.4)
dig -x 192.168.0.4 
> résolution DNS inverse <br>
> adresse de www (www.woodytoys.lab)
- dig woodytoys.lab
> ip du soa (192.168.0.3)
- @192.168.0.3
> permet de spécifier un serveur DNS

## Nslookup