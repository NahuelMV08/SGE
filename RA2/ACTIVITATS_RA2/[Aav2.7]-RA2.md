# Activitat 2.7 — Entorns de desenvolupament, proves i explotació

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

Partint d'una de les vostres bases de dades d'Odoo ja creades (amb dades):

### 1. Crear els tres entorns

1. Dupliqueu la base de dades des del **Gestor de bases de dades** d'Odoo (Database Manager: **Log out > Manage Databases**; vegeu la teoria del RA2, apartat «Accés al gestor de bases de dades») per crear-ne dues còpies més (us demanarà la **Master Password**), de manera que tingueu:
   * `empresa_PROD` (la base de dades "real")
   * `empresa_PRE` (còpia per a proves abans de passar canvis a producció)
   * `empresa_DEV` (còpia per a desenvolupar/provar mòduls i configuracions noves)

**Realització:**

Per fer aquesta activitat he utilitzat una base de dades d'Odoo que ja tenia creada anteriorment i que contenia dades.

He entrat al gestor de bases de dades d'Odoo i he duplicat la base de dades original per crear els tres entorns de treball:

- **empresa_PROD:** és la base de dades principal, on s'apliquen els canvis definitius.
- **empresa_PRE:** és una còpia que serveix per comprovar els canvis abans d'aplicar-los a producció.
- **empresa_DEV:** és l'entorn on es fan les primeres proves i configuracions.

D'aquesta manera, els tres entorns tenen les mateixes dades inicials i permeten treballar de manera separada.

**Captura 1: Gestor de bases de dades amb els tres entorns creats.**

![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-05%20140948.png)

### 2. Provar un canvi a l'entorn de desenvolupament

1. A `empresa_DEV`, instal·leu o configureu alguna cosa nova (un mòdul o un canvi de configuració).
2. Comproveu que funciona correctament **només** en aquest entorn.

**Realització:**

A l'entorn `empresa_DEV` he instal·lat el mòdul **Calendari (Calendar)** d'Odoo per provar una funcionalitat nova.

Després de la instal·lació, he entrat al mòdul i he comprovat que es pot obrir i visualitzar correctament el calendari.

Aquest canvi s'ha fet inicialment només a DEV, sense modificar les altres dues bases de dades.

**Captura 2: Mòdul Calendari instal·lat i funcionant a empresa_DEV.**

![](/SGE/RA2/imatges/Captura%20de%20pantalla%202026-12-05%20141130.png)

### 3. Passar el canvi a preproducció i, finalment, a producció

1. Repetiu el mateix canvi a `empresa_PRE` i verifiqueu-lo de nou (simulant que és l'últim pas abans de producció).
2. Un cop verificat, apliqueu el canvi a `empresa_PROD`.

**Realització:**

Una vegada comprovat que el mòdul Calendari funcionava correctament a DEV, he repetit la instal·lació a l'entorn `empresa_PRE`.

He comprovat de nou que el mòdul s'instal·lava correctament i que es podia accedir al calendari sense problemes.

Finalment, he instal·lat el mateix mòdul a `empresa_PROD`, que és l'entorn principal de l'empresa.

Així, el canvi ha passat pels tres entorns seguint l'ordre DEV → PRE → PROD.





### 4. Reflexió

Responeu per escrit (4-5 línies): quins avantatges té aquesta manera de treballar (DEV → PRE → PROD) enfront de fer els canvis directament a la base de dades de producció? Poseu un exemple concret de problema que aquesta pràctica evitaria.

**Resposta:**

Treballar amb tres entorns (DEV, PRE i PROD) permet provar els canvis abans d'aplicar-los al sistema real de l'empresa. D'aquesta manera, podem detectar errors sense afectar les dades ni el treball dels usuaris. Primer comprovem que tot funciona a DEV, després a PRE i finalment ho passem a PROD. Per exemple, si instal·lem un mòdul que provoca un error a Odoo, podem detectar-lo a DEV i evitar que afecti els treballadors de l'empresa.

## Com entregar-ho

Captura del Database Manager amb les tres bases de dades creades, captures del canvi provat a cada entorn, i la reflexió de l'apartat 4.  