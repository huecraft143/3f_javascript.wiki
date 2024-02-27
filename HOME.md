# GIT ISTRUZIONI PER L'USO

1.  **Serie di comandi BASH per inizializzare un repo git in locale e pushare** (DA ***<u>GIT BASH</u>***, nella **<u>*cartella del REPO GIT *</u>**)

   1.1 **CREO IL REPO** -> git init

   1.2  **AGGIUNGO I MIEI FILE NELLA STAGING AREA** (*Il punto sta per "tutti i file"*) -> git add .

   1.3 **FACCIO IL COMMIT** -> git commit -m "**MESSAGGIO DI COMMIT**"

   1.4 **CREO IL BRANCH *MAIN* E MI CI SPOSTO DENTRO**  -> git branch -M main

   1.5 **SETTO L'ORIGIN**  -> git remote set-url origin ***linkdelrepo***

   1.6 **IMPOSTO GIT IN MODO CHE SALVI LE MIE CREDENZIALI** -> git config credential.helper store

2. Generare un access token su **github**

   2.1 Aprire **[questo](https://github.com/settings/personal-access-tokens/new)** link

   ​	2.1.1 Selezionare **Expiration** -> **Custom** e mettete il valore massimo possibile (*Non vi       chiederà il token per un anno dalla sua creazione*)

   ​	2.1.2 Copiarlo 

3. Push sull'origin

   Se hai fatto tutto bene fino ad ora...

   3.1 **FACCIO IL PUSH** -> git push origin main

   3.2 **INSERISCO LE CREDENZIALI**

   ​	3.2.1 username -> username di git

   ​	3.2.2 password -> **Il token recuperato al punto 2**
