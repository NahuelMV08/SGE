# Activitat 2.6 — Serveis d'accés al sistema ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

 - Teoria RA2

## CONDICIONS DE TREBALL

 - Treball individual.
 - Entregar al Moodle l'enllaç del github.
 - Github:
   - Treballar en el mateix repositori de la **RA1**.
   - Treballar en la branca **ra2**.
   - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
 - Condicions per a **Apte**:
   - 100% de l'activitat demanada.
   - Entregar l'activitat a la data indicada.
   - Treballar amb branca i l'ús de commits.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

### 1. Accés per xarxa local

Si no ho heu fet ja a l'activitat 2.3, compartiu l'accés a la vostra instal·lació d'Odoo a través de la xarxa local (IP + port, regles de firewall) i comproveu-ho des d'un altre dispositiu.

**IMPORTANT!!** Si a la xarxa del centre els dispositius no es veuen entre ells, feu la prova connectant els dos dispositius a la xarxa de dades mòbils d’un mòbil (punt d'accés) o feu-la a casa.

### 2. Usuari de tipus Portal

1. Creeu un contacte (client) nou.

   **Resposta:**
   Crearé un contacte nou des de l'aplicació Contactes d'Odoo amb el nom "Nahuel" i un correu electrònic de prova.
   ![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-01%20130132.png)

2. Convertiu-lo en usuari de tipus **Portal** (des de la fitxa del contacte, "Concedir accés al portal" o equivalent). El contacte ha de tenir un correu al camp *Email*, que serà el seu usuari.

   **Resposta:**
   Des de la fitxa del contacte, utilitzaré l'opció "Concedir accés al portal". El correu electrònic del contacte serà el nom d'usuari per entrar a Odoo.

   ![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-01%20124751.png)

3. Com que no tenim cap servidor de correu configurat, el contacte no rebrà el correu d'invitació per triar la contrasenya. Poseu-li-la vosaltres des de **Settings > Users & Companies > Users** (traieu el filtre per veure també els usuaris de portal), obrint l'usuari i fent servir **Change password**.

   **Resposta:**
   Aniré a Settings > Users & Companies > Users i trauré el filtre per veure els usuaris de portal. Obriré el nou usuari i utilitzaré l'opció "Change password" per posar-li una contrasenya.

   ![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-01%20130509.png)

4. Accediu a Odoo amb aquest usuari (en una finestra privada del navegador) i compareu què pot veure respecte a un usuari intern normal.

   **Resposta:**
   Obriré una finestra privada del navegador i iniciaré sessió amb el correu i la contrasenya del contacte. L'usuari de portal només podrà veure la informació que Odoo li permet, com les seves comandes o factures. En canvi, un usuari intern pot accedir a les aplicacions internes d'Odoo segons els permisos que tingui.

   ![](/RA2/imatges/Captura%20de%20pantalla%202026-12-01%20125015.png)

5. Expliqueu (3-4 línies) per a quins casos d'ús serveix un usuari de portal.

   **Resposta:**
   Un usuari de portal serveix perquè els clients puguin consultar la seva informació sense entrar a les aplicacions internes de l'empresa. Poden veure les seves factures, comandes i documents compartits. També poden consultar o actualitzar algunes dades personals. Això facilita l'autoservei dels clients i manté la informació protegida.

### 3. Accés extern segur (HTTPS)

Sense necessitat de fer-ho realment, expliqueu per escrit:

1. Per què **no** és recomanable exposar directament el port 8069 d'Odoo a internet tal com està configurat per defecte.

   **Resposta:**
   No és recomanable perquè el servidor quedaria exposat directament a internet i podria rebre atacs. A més, si no està configurat amb HTTPS, la comunicació no estaria xifrada. També podria ser vulnerable si no està ben configurat o actualitzat.

2. Quins elements caldria afegir (proxy invers, certificat SSL/TLS...) per exposar-lo de manera segura amb HTTPS.

   **Resposta:**
   Caldria instal·lar un proxy invers, com Nginx, que rebi les connexions externes i les dirigeixi cap a Odoo. També s'hauria d'afegir un certificat SSL/TLS per utilitzar HTTPS i xifrar la comunicació. A més, caldria configurar correctament el firewall i Odoo.

3. Quina alternativa hi hauria si no es vol exposar el servidor directament a internet (pista: vegeu la teoria del RA2, apartat de serveis d'accés).

   **Resposta:**
   Una alternativa seria utilitzar una VPN. D'aquesta manera, els usuaris es connectarien a la xarxa privada de l'empresa i podrien accedir a Odoo sense exposar directament el servidor a internet.

## Com entregar-ho

Captures dels apartats 1 i 2, i les respostes escrites de l'apartat 3.




