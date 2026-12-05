# Activitat 2.8 — Verificació del funcionament i documentació d'incidències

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

### 1. Pla de proves

Trieu **quatre** de les activitats fetes (2.1/2.2, 2.3, 2.4, 2.5, 2.6 o 2.7) i, per a cadascuna, ompliu una fitxa de prova:

* **Component/activitat provada:**
* **Acció realitzada:**
* **Resultat esperat:**
* **Resultat obtingut:**
* **Correcte (Sí/No):**

**Fitxa de prova 1**

* **Component/activitat provada:** Activitat 2.2 – Gestió de vendes, compres i projectes a Odoo.
* **Acció realitzada:** Crear una venda a un client, registrar una compra a un proveïdor i gestionar un projecte.
* **Resultat esperat:** Que Odoo permeti gestionar les operacions de venda, compra i projecte correctament.
* **Resultat obtingut:** Les operacions de venda, compra i gestió de projectes s'han realitzat correctament dins d'Odoo.
* **Correcte (Sí/No):** Sí.

![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-05%20142402.png)

**Fitxa de prova 2**

* **Component/activitat provada:** Activitat 2.4 – Instal·lació d'Odoo.
* **Acció realitzada:** Instal·lar Odoo mitjançant Docker i configurar els contenidors necessaris per al seu funcionament.
* **Resultat esperat:** Que Odoo s'instal·li correctament i es pugui accedir a través del navegador.
* **Resultat obtingut:** Odoo s'ha instal·lat correctament i s'ha pogut accedir a la seva interfície mitjançant el port configurat.
* **Correcte (Sí/No):** Sí.

![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-05%20142537.png)

**Fitxa de prova 3**

* **Component/activitat provada:** Activitat 2.5 – Actualització del sistema Odoo.
* **Acció realitzada:** Fer una còpia de seguretat de la base de dades amb PostgreSQL, actualitzar el sistema i provar la instal·lació de mòduls.
* **Resultat esperat:** Que es pugui generar una còpia de seguretat i actualitzar Odoo sense perdre les dades existents.
* **Resultat obtingut:** S'ha generat correctament el fitxer de còpia de seguretat `backup_activitat_2_5.dump`, d'aproximadament 5,3 MB.
* **Correcte (Sí/No):** Sí.

![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-05%20142937.png)

**Fitxa de prova 4**

* **Component/activitat provada:** Activitat 2.6 – Accés als serveis d'Odoo.
* **Acció realitzada:** Configurar els usuaris i els permisos d'accés als serveis d'Odoo, incloent-hi els usuaris del portal.
* **Resultat esperat:** Que cada usuari pugui accedir als serveis i a la informació que li correspon segons els permisos assignats.
* **Resultat obtingut:** La configuració dels accessos i els permisos s'ha completat i s'ha comprovat el funcionament dels usuaris.
* **Correcte (Sí/No):** Sí.

![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-05%20143038.png)

### 2. Informe d'operacions realitzades

Redacteu un breu informe (mínim 3 operacions) amb les tasques principals fetes durant el bloc del RA2, seguint aquesta plantilla:

* **Operació:**
* **Acció/comanda executada:**
* **Resultat obtingut:**
* **Data:**

**Operació 1**

* **Operació:** Instal·lació d'Odoo amb Docker.
* **Acció/comanda executada:** Configuració dels contenidors d'Odoo i PostgreSQL mitjançant Docker Compose.
* **Resultat obtingut:** Odoo va quedar instal·lat i accessible des del navegador.
* **Data:** 29/11/2026.

**Operació 2**

* **Operació:** Còpia de seguretat de la base de dades.
* **Acció/comanda executada:** Utilització de `pg_dump` per generar una còpia de seguretat de la base de dades PostgreSQL.
* **Resultat obtingut:** Es va generar el fitxer `backup_activitat_2_5.dump`, d'aproximadament 5,3 MB.
* **Data:** Novembre de 2026.

**Operació 3**

* **Operació:** Gestió de les aplicacions d'Odoo.
* **Acció/comanda executada:** Accedir al menú d'aplicacions i instal·lar i configurar els mòduls necessaris per a les activitats.
* **Resultat obtingut:** Es van poder utilitzar les aplicacions d'Odoo per gestionar les vendes, les compres, els projectes i altres funcions.
* **Data:** Novembre de 2026.

### 3. Documentació d'una incidència

Documenteu **una incidència real** que us hagi sortit en qualsevol de les activitats del RA2 (per exemple: un error en aixecar els contenidors, un port ocupat, un mòdul que no s'actualitzava, un usuari de portal que no veia el que tocava...).

* **Data i hora:** 29/11/2026. Hora no registrada.
* **Activitat/component afectat:** Activitat 2.5 – Còpia de seguretat de la base de dades d'Odoo amb Docker i PostgreSQL.
* **Descripció del problema:** En intentar copiar el fitxer de còpia de seguretat des del contenidor de PostgreSQL al sistema local, el procés no funcionava perquè la ruta indicada al comandament no era correcta.
* **Passos per reproduir-lo:**
  1. Generar el fitxer de còpia de seguretat de PostgreSQL.
  2. Intentar copiar el fitxer des del contenidor mitjançant Docker.
  3. Executar el comandament amb una ruta incorrecta.
  4. Comprovar que el fitxer no es copia a la ubicació esperada.
* **Missatge d'error / log:** Error relacionat amb la ruta o la ubicació del fitxer en executar la còpia amb Docker. No es va conservar el missatge exacte.
* **Causa detectada:** La ruta indicada al comandament no coincidia amb la ubicació real del fitxer dins del contenidor.
* **Solució aplicada:** Revisar la ubicació del fitxer i corregir la ruta utilitzada al comandament `docker compose cp`. Després de corregir-la, es va poder copiar el fitxer de còpia de seguretat correctament.

## Com entregar-ho

Aquest document amb les 4 fitxes de prova, l'informe d'operacions i la fitxa d'incidència.