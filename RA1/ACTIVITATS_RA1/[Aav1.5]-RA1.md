# Activitat 1.5 — Documentació d'operacions i incidències

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA1: Identifica sistemes de planificació de recursos empresarials i de gestió de relacions amb clients (ERP-CRM) reconeixent-ne les característiques i verificant la configuració del sistema informàtic. 

## RECURSOS

 - Teoria RA1

## CONDICIONS DE TREBALL

 - Treball individual
 - Entregar al Moodle l'enllaç del github
 - Github:
   - Continuar amb el repositori de l'activitat **Aav1.4**.
   - Treballar a la branca **ra1**.
   - Al acabar l'activitat, fusionar la branca **ra1** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
 - Condicions per a **Apte**:
   - 100% de l'activitat demanada.
   - Entregar l'activitat a la data indicada.
   - Treballar amb branca i l'ús de commits.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

Reprenent les comprovacions fetes a l'**activitat 1.4**:

### 1. Informe d'operacions realitzades

#### Operació 1
* **Operació:** Comprovar el sistema operatiu.
* **Comanda/acció executada:** cat /etc/os-release
* **Resultat obtingut:** Mostra el nom i la versió del sistema operatiu.
* **Data:** 20/10/2026

#### Operació 2
* **Operació:** Comprovar la versió de Python.
* **Comanda/acció executada:** python3 --version
* **Resultat obtingut:** Mostra la versió de Python que hi ha instal·lada.
* **Data:** 20/10/2026

#### Operació 3
* **Operació:** Comprovar si PostgreSQL està instal·lat.
* **Comanda/acció executada:** psql --version
* **Resultat obtingut:** Permet veure si PostgreSQL està instal·lat i quina versió té.
* **Data:** 20/10/2026

#### Operació 4
* **Operació:** Comprovar l'espai lliure del disc.
* **Comanda/acció executada:** df -h
* **Resultat obtingut:** Mostra l'espai ocupat i el que queda lliure al disc.
* **Data:** 20/10/2026

#### Operació 5
* **Operació:** Comprovar si els ports estan ocupats.
* **Comanda/acció executada:** sudo lsof -i :5432 i sudo lsof -i :8069
* **Resultat obtingut:** Permet comprovar si algun programa està utilitzant aquests ports.
* **Data:** 20/10/2026

### 2. Documentació d'una incidència

* **Data i hora:** 20/10/2026, 12:00 h
* **Descripció del problema:** PostgreSQL no està instal·lat.
* **Passos per reproduir-lo:** Obrir el terminal i executar psql --version.
* **Missatge d'error obtingut:** psql: command not found
* **Causa detectada:** PostgreSQL no està instal·lat o no està configurat correctament.
* **Solució aplicada (o proposada):** Instal·lar PostgreSQL i tornar a comprovar si funciona.