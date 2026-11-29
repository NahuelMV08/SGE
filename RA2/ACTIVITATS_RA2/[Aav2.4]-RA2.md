# Activitat 2.4 — Procés d'instal·lació documentat pas a pas

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## ENUNCIAT

Instal·lació nova d'Odoo amb Docker, en una carpeta i un `docker-compose.yml` diferents dels de la instal·lació anterior.

> Nota: tot el que apareix entre `[COMPLETA: ...]` s'ha d'omplir amb el que et surti a tu en fer cada pas. No copiïs sortides d'altres persones: han de ser les de la teva màquina.

---

## Fitxa 1

* **Pas:** Comprovació dels requisits previs (sistema operatiu, Docker instal·lat i en marxa, conflictes de ports).
* **Acció/comanda executada:**

```bash
docker --version
docker compose version
docker ps
```

(En Windows, per veure el SO: `Get-ComputerInfo -Property OsName,OsVersion`.)

* **Resultat obtingut:** [COMPLETA: SO i versió, versió de Docker i de Docker Compose, i si `docker ps` mostra contenidors de la instal·lació anterior ocupant el port 8069.]
* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20195455.png)

---

## Fitxa 2

* **Pas:** Creació de la carpeta del projecte i del fitxer `docker-compose.yml` amb els serveis `odoo` i `db` i els seus volums.
* **Acció/comanda executada:**

```bash
mkdir odoo_act24
cd odoo_act24
mkdir config
```

Fitxer `docker-compose.yml` (he publicat Odoo al port 8070 de la màquina per no xocar amb la instal·lació anterior, que fa servir el 8069):

```yaml
services:
  odoo:
    image: odoo:19
    depends_on:
      - db
    ports:
      - "8070:8069"
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo_act24
    volumes:
      - odoo24-web-data:/var/lib/odoo
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo_act24
      - POSTGRES_DB=postgres
    volumes:
      - odoo24-db-data:/var/lib/postgresql/data
volumes:
  odoo24-db-data:
  odoo24-web-data:
```

* **Resultat obtingut:** [COMPLETA: confirma que la carpeta i el fitxer s'han creat i on són.]

**Per a què serveix cada volum:**

* `odoo24-db-data`: conserva les dades de PostgreSQL (totes les bases de dades). Si no hi fos, en recrear el contenidor `db` es perdria tot.
* `odoo24-web-data`: conserva el *filestore* d'Odoo (adjunts, imatges) i les sessions. Sense ell, en recrear el contenidor `odoo` es perdrien els fitxers adjunts.

* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20195627.png)

---

## Fitxa 3

* **Pas:** Creació del fitxer de configuració `odoo.conf` i muntatge a `docker-compose.yml`.
* **Acció/comanda executada:** fitxer `config/odoo.conf` (contrasenya mestra: dada inventada):

```ini
[options]
admin_passwd = [COMPLETA: contrasenya mestra inventada]
db_host = db
db_port = 5432
db_user = odoo
db_password = odoo_act24
addons_path = /mnt/extra-addons
data_dir = /var/lib/odoo
```

I, al servei `odoo` del `docker-compose.yml`, afegeixo el muntatge de la carpeta:

```yaml
    volumes:
      - ./config:/etc/odoo
      - odoo24-web-data:/var/lib/odoo
```

* **Resultat obtingut:** [COMPLETA: confirma que `odoo.conf` existeix dins `config` i que el compose ja el munta.]
* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20195729.png)

---

## Fitxa 4

* **Pas:** Aixecar els contenidors i comprovar que estan en marxa.
* **Acció/comanda executada:**

```bash
docker compose up -d
docker compose ps
docker volume ls
```

* **Resultat obtingut:** [COMPLETA: si ha donat errors o no, quins contenidors surten en estat *Up*, els ports i els noms dels volums creats.]
* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20195909.png)

---

## Fitxa 5

* **Pas:** Primer accés des del navegador i creació de la base de dades.
* **Acció/comanda executada:** accés a `http://localhost:8070`. Camps del formulari:

| Camp | Valor |
| ----- | ----- |
| **Master Password** | [COMPLETA: la mateixa que `admin_passwd`] (dada inventada) |
| **Database Name** | `odoo_act24` |
| **Email** | [COMPLETA: el teu correu d'administrador] |
| **Password** | (dada inventada, no es mostra) |
| **Language** | [COMPLETA] |
| **Country** | [COMPLETA] |
| **Demo Data** | [COMPLETA: marcat o no] |

* **Resultat obtingut:** [COMPLETA: si s'ha creat bé la base de dades i quina pantalla mostra Odoo en entrar.]
* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20200126.png)

---

## Fitxa 6

* **Pas:** Instal·lació d'un primer mòdul ([COMPLETA: Contactes, CRM...]).
* **Acció/comanda executada:** a **Aplicacions**, cerca del mòdul i clic a **Activar/Instal·lar**.
* **Resultat obtingut:** [COMPLETA: què mostra Odoo un cop instal·lat.]
* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20200234.png)

---

## Fitxa 7

* **Pas:** Comprovació del funcionament: crear un registre de prova i verificar que es desa.
* **Acció/comanda executada:** creació d'un registre amb dades inventades ([COMPLETA: quines]), desament i recàrrega de la pàgina (F5). Opcionalment, comprovar la persistència amb:

```bash
docker compose down
docker compose up -d
```

(sense `-v`, perquè no s'esborrin els volums) i tornar a entrar per veure que el registre continua allà.

* **Resultat obtingut:** [COMPLETA: si el registre es conserva després de recarregar i, si ho has fet, després de reiniciar els contenidors.]
* **Captura de pantalla:**

![](/RA2/imatges/Captura%20de%20pantalla%202026-11-29%20200437.png)