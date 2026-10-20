# Activitat 1.3 — Sistema operatiu i SGBD adequats per a un ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA1: Identifica sistemes de planificació de recursos empresarials i de gestió de relacions amb clients (ERP-CRM) reconeixent-ne les característiques i verificant la configuració del sistema informàtic.

## RECURSOS

- Teoria RA1

## CONDICIONS DE TREBALL

- Treball individual
- Entregar al Moodle l'enllaç del github
- Github:
  - Continuar amb el repositori de l'activitat **Aav1.2**.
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

### 1. Sistemes operatius i SGBD compatibles

Per als següents sistemes ERP-CRM, ompliu una taula amb el **sistema operatiu compatible** i el **SGBD compatible** de cadascun (busqueu la informació a la documentació oficial de cada fabricant):

- SAP S/4HANA (o SAP Business One)
- Microsoft Dynamics 365
- Odoo
- SuiteCRM

| Sistema | Sistema operatiu compatible | SGBD compatible |
| ---------------------- | ---------------------------------------------------- | -------------------- |
| SAP Business One | Windows Server | Microsoft SQL Server |
| Microsoft Dynamics 365 | Windows Server per a la versió instal·lada localment | Microsoft SQL Server |
| Odoo | Linux (Ubuntu o Debian) | PostgreSQL |
| SuiteCRM | Linux | MariaDB o MySQL |

### 2. Recomanació per a TechNova S.L.

Si **TechNova S.L.** (vegeu activitat 1) decidís instal·lar un ERP-CRM **on-premise** als seus propis servidors, tenint en compte que l'equip de Desenvolupament ja té coneixements de Linux, quina combinació de **sistema + sistema operatiu + SGBD** recomanaríeu? Justifiqueu-ho.

Recomanaria **Odoo + Linux (Ubuntu) + PostgreSQL**, perquè l'equip ja coneix Linux i Odoo té mòduls per gestionar diferents departaments. A més, la versió Community és de codi obert.

### 3. Què passaria si utilitzéssim un SGBD no compatible?

Expliqueu, en 4-5 línies, què podria passar (a nivell tècnic i de suport) si s'intenta instal·lar un ERP-CRM amb un SGBD que **no** és oficialment compatible segons el fabricant.

El programa podria donar errors o no funcionar correctament. També hi podria haver problemes amb les dades i les actualitzacions. A més, el fabricant podria no donar suport tècnic per solucionar-los.