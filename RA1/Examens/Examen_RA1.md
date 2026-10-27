# Examen pràctic RA1 — Identificació de sistemes ERP-CRM

## MÒDUL: Sistemes de Gestió Empresarial

RA1: Identifica sistemes de planificació de recursos empresarials i de gestió de relacions amb clients (ERP-CRM) reconeixent-ne les característiques i verificant la configuració del sistema informàtic.

## INSTRUCCIONS

 - Durada: **1 hora**.
 - Examen individual i sense apunts.
 - **Totes les respostes s'han de justificar.** Una resposta correcta sense justificació no puntua.
 - Les justificacions han de ser breus (1-3 línies), però han de fer servir els conceptes treballats a classe.
 - Puntuació total: **100 punts**.
 - **Obligatòri** l'ús d'OBS Studio per grabar tota la sessió de l'examen (test i pràctic).

| Pregunta |Puntuació | Temps orientatiu |
| :---- | :----: | :----: |
| 1. Classificació d'empreses | 25 | 15 min |
| 2. Tipus de programari empresarial i mòduls | 15 | 8 min |
| 3. Models de desplegament i llicències | 20 | 10 min |
| 4. Arquitectura, escalat i verificació | 20 | 12 min |
| 5. Cas integral: anàlisi d'una proposta | 20 | 15 min |

---

## PREGUNTA 1 — Classificació d'empreses (25 punts)

Llegeix la descripció d'aquestes cinc empreses:

**A) Bicicletes Pep Soler**
En Pep és l'únic propietari d'una botiga i taller de bicicletes a Vic. Té 3 treballadors i factura uns 280.000 € l'any. Els seus clients són particulars del poble.

**B) Fruites del Segrià SCCL**
38 socis treballadors que cultiven i cullen préssecs i pomes. Els socis prenen les decisions en assemblea i es reparteixen els beneficis segons la seva participació. Venen tota la producció a cadenes de supermercats de tot l'Estat. Volum de negoci: 7 M€. Balanç: 5 M€.

**C) Metal·lúrgica del Ripollès SA**
Fabrica peces d'acer per a fabricants de cotxes d'Espanya, França i Alemanya. Té 46 treballadors, un volum de negoci de 14 M€ i un balanç de 12 M€. El capital està dividit en accions en mans d'inversors privats.

**D) Aigües del Penedès SA**
Gestiona el subministrament d'aigua a les llars de 12 municipis de la comarca. El 55% del capital és del Consell Comarcal i el 45% d'una empresa privada, que cobra dividends cada any. Té 120 treballadors i factura 22 M€.

**E) Associació Rebost Solidari del Raval**
Recull aliments i els reparteix a famílies vulnerables del barri del Raval (Barcelona). Té 7 treballadors contractats i 40 voluntaris. Es finança amb donacions i subvencions, i tot el que ingressa es reinverteix en l'activitat.

**1.a)** (1,5 p) Omple la taula classificant cada empresa segons tots els criteris treballats. Si algun criteri no és aplicable o és dubtós, indica-ho i justifica-ho a l'apartat 1.d.

| Empresa | Sector | Mida | Propietat del capital | Àmbit | Destí dels beneficis | Forma jurídica | Model de negoci (B2B, B2C...) |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| A |  |Microempresa |Pep soler | |treballador i propietari | |B2C |
| B | |Petita empresa |assemblea | |socis treballadors | |B2B |
| C | |Petita empresa |inversors | |treballadors i inversors privats | |B2B |
| D | |Gran empresa |consell comarcal | |55% empresa privada | |B2G |
| E |ajudes |Petita empresa |donacions i subvencions | |reinverteix | |B2C |

**1.b)** Si només mirem el nombre de treballadors, l'empresa **C** seria petita. Quina mida li correspon realment? Justifica-ho amb la regla que s'aplica per determinar la mida d'una empresa.

**Resposta:* Seria gran empresa, ja que ingressen bastants de diners com per a ser una petita empresa.*

<br><br><br>

**1.c)** Per què és important per a una empresa saber en quina categoria de mida es troba? Dona dos motius.

**Resposta:*Es important per a saber el possible creixement que poden tenir i les millores necessaries per a poder seguir endavant.*

<br><br>

**1.d)** Quina de les cinc empreses t'ha costat més de classificar? En quin criteri i per què? Justifica la decisió que has pres.

**Resposta:** la E ja que no sabia molt be el model de negoci ja que no sabia si anava cap a la gent o era una ajjuda per a l'estat.

<br><br><br>

---

## PREGUNTA 2 — Tipus de programari empresarial i mòduls d'un ERP (15 punts)

**2.a)** Indica quin tipus de programari empresarial fa servir cada empresa (*aplicacions genèriques, programari a mida, programari estàndard* o *ERP*) i justifica-ho:

1. Una gestoria de 4 persones ho gestiona tot amb Excel, Word i Gmail.
2. Un laboratori va encarregar a una consultora un programa fet expressament per al seu procés de control de qualitat. Fa 14 mesos que hi treballen i encara apareixen errors. Cada canvi que demanen té un cost elevat.
3. Una botiga fa servir un programa de facturació, un altre per a les nòmines i un altre per a l'estoc, cadascun d'un fabricant diferent. Cada setmana algú ha de copiar dades d'un programa a l'altre manualment.
4. A una distribuïdora, quan un comercial registra una venda, l'estoc del magatzem i la comptabilitat s'actualitzen automàticament.

| Cas | Tipus de programari | Justificació |
| :---- | :---- | :---- |
| 1 |aplicacions genèriques |Ja que esta utilitzant aplicacions d'ús gratuït i facils d'emprar |
| 2 |programari a mida |Ja que es un programa que van demanar per a ells en especial ja que van pensar que un altre tipus de programari no els funcionaria |
| 3 |programari estàndard |Ja que el que fa es no tenir comunicació entre aplicacions i ha de estar tota l'estona posant totes les dades i tot el que escriu a ma un per un i ocurreixen errors que amb un ERP no passarien ja ue es faria automaticament |
| 4 |ERP |Es un ERP ja que esta tot completament automitzas i conectat per a no tenir errors ni haber de esperar molt ja que es fa automaticament |

**2.b)** Quina característica tècnica d'un ERP fa possible el que passa al cas 4?

**Resposta:* La caracteristica es la de que es comparteixen les dades entre els programes per a que es faci tot en una sola tirada i no haber de copiar tot moltes vegades sorgint a aixi bastant d'errors.*

<br><br>

**2.c)** Una cadena de 3 fleques amb un obrador propi on es fa tot el pa vol implantar un ERP. Tria **4 mòduls** que necessitaria i explica per a què faria servir cadascun **en aquest negoci concret**.

**Resposta:** Bases de dades per a poder guardar i gestionar les dades, un de almacenatge per a poder saber el que queda i el que ha de demanar per a tenir inventari, de ventes per a saber la estimacio per a saber que comprar i que no i tambe una de clients potencials per a saber com i quan venen els clients.

<br><br><br><br>

---

## PREGUNTA 3 — Models de desplegament i llicències (20 punts)

**3.a)** Per a cada empresa, tria el model de desplegament més adequat (*on-premise, IaaS, PaaS* o *SaaS*) i justifica-ho. Cada model s'ha de fer servir **una sola vegada**.

1. Una gestoria de 8 persones sense cap informàtic. Volen accedir a l'ERP des de casa i pagar una quota mensual per usuari.
2. Una empresa de desenvolupament vol desplegar Odoo amb uns mòduls propis que ha programat. Volen centrar-se en el codi i no haver de gestionar ni el sistema operatiu ni els servidors.
3. Una empresa té un equip de sistemes que vol control total sobre el sistema operatiu i sobre la configuració de PostgreSQL. No vol comprar ni mantenir servidors físics.
4. Un hospital té l'obligació que les dades dels pacients no surtin de les seves instal·lacions i disposa d'un CPD propi amb personal tècnic.

| Cas | Model | Justificació |
| :---- | :---- | :---- |
| 1 |SaaS |Ja que al no tenir informatic i volen pagar una quota mensual es la millor opcio per a ells ja que no sabrien com programaro ni instalar-ho |
| 2 | PaaS|Ja que el que volen es provar el Odoo, no volen crear servidors ni el sistema operatiu, nomes es volen centrar en l'Odoo |
| 3 |IaaS |Ja que el que volen es emprar tot per ells mateixos menys tenir que comprar ni mantenir uns servidors en fisic i volen probar a instalar tota la resta de coses ells mateixos. |
| 4 |on-premise |Ja que tenen a tècnics especialitzats i necessiten crear un cifrat per a que no surti del lloc on es posen les dades |

**3.b)** Completa la taula indicant qui gestiona cada element, el **client** o el **proveïdor**:

| Element | IaaS | PaaS | SaaS |
| :---- | :---- | :---- | :---- |
| Aplicació (ERP) |proveïdor |client  |client  |
| Sistema operatiu |proveïdor |proveïdor |client  |
| Servidors / virtualització |proveïdor |proveïdor |proveïdor |

**3.c)** El gerent d'una PIME diu: *"Odoo Community té llicència de codi obert, per tant implantar-lo a la nostra empresa no ens costarà res."* És correcte? Raona-ho i indica quins costos hauria de tenir en compte.

**Resposta:** No tindria el 100% de els costos coberts ja que ha de tenir a algu per a que el pugui instalar i tambe ha de saber que no es el millor programa ja que existeix el Odoo enterprice que es per pagar i millorar en alguns punts.

<br><br><br>

---

## PREGUNTA 4 — Arquitectura, escalat i verificació de la instal·lació (20 punts)

**Logística Montseny SL** va instal·lar fa 10 anys un ERP als ordinadors de les oficines. Cada ordinador té el programa instal·lat i es connecta directament a una base de dades central que conté també la lògica de negoci. Ara l'empresa té 80 treballadors i 15 comercials que treballen fora de l'oficina amb el mòbil. El sistema va molt lent i, quan el servidor cau, tota l'empresa s'atura.

**4.a)**  Quina arquitectura té l'ERP actual? Justifica-ho.

**Resposta:** Té una arquitectura vertical, ja que diu que va a una unica sola base de dades i que quan es romp tot cau, si fos horitzontal si el servidor caigues els altres servidors podrien seguir funcionant fins que arreglessin el que ha caigut.

<br><br>

**4.b)**  Dona **dues raons** per les quals aquesta arquitectura ja no és adequada per a Logística Montseny.

**Resposta:** Una de les raons es que ja no podrien estar treballant tots a la vegada ja que cau el servidor i va molt lent, l'altre seria que podrien conectar diferents bases de dades per a poder guardar mes informació i mes optimitzada.

<br><br>

**4.c)** Proposa una nova arquitectura i descriu què hi hauria a cada capa **en el cas d'aquesta empresa**.

**Resposta:** 

<br><br><br>

**4.d)** El responsable d'informàtica proposa *"comprar més RAM i una CPU més potent per al servidor"*.
 - Quin tipus d'escalat és?
 - Resoldria el problema de la lentitud? I el de *"quan el servidor cau, tota l'empresa s'atura"*?
 - Quin tipus d'escalat proposaries a mitjà termini i quin inconvenient té?

**Resposta:** Es un escalat vertical, si resoldria el problema de la lentitud lo que el de quam el servidor cau no, ja que no hi ha altres servidors per a mantenir-ho obert, proposaria un escalat horitzontal, ja que aixi aniria un poc mes rapid pero sobretot el que faria es que al caure un servidor els altres o els que haguessim posat podrien fer mes esforç i que no caigui tot fent aixi que funciones pitjor pero funciones fins a que es repares el caigut.

<br><br><br><br>

**4.e)** Abans d'instal·lar Odoo al nou servidor, un tècnic ha executat aquestes comandes. El fabricant demana com a mínim **Python 3.10**, **PostgreSQL instal·lat** i **10 GB lliures** en disc, i els ports **5432** i **8069** lliures.

```
$ cat /etc/os-release | grep PRETTY
PRETTY_NAME="Ubuntu 24.04.1 LTS"

$ python3 --version
Python 3.12.3

$ psql --version
Command 'psql' not found, but can be installed with:
sudo apt install postgresql-client-common

$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  2,0G  96% /

$ sudo lsof -i :5432

$ sudo lsof -i :8069
COMMAND  PID  USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
python3 2210 jordi    3u  IPv4  41237      0t0  TCP *:8069 (LISTEN)
```

1. Omple el checklist:

| Requisit | Valor obtingut | Compleix (Sí/No) |
| :---- | :---- | :---- |
| Sistema operatiu |PRETTY_NAME="Ubuntu 24.04.1 LTS" |si |
| Versió de Python |Python 3.12.3 |si |
| PostgreSQL instal·lat/versió | Command 'psql' not found, but can be installed with: sudo apt install postgresql-client-common | no|
| Espai lliure en disc |Filesystem     Size  Used Avail Use% Mounted on /dev/sda2       50G   48G  2,0G  96% / | si|
| Port 5432 lliure |no surt res, ja que esta lliure |si |
| Port 8069 lliure |COMMAND  PID  USER   FD   TYPE DEVICE SIZE/OFF NODE NAME python3 2210 jordi    3u  IPv4  41237      0t0  TCP *:8069 (LISTEN) |no |

2. Tria **una** de les incidències detectades i documenta-la amb aquests camps: *descripció del problema, missatge d'error o evidència, causa detectada i solució proposada*.

**Resposta:** Port 5432 lliure, ja que al no posar res significa que esta lliure, sino posaria que esta ocupat i es tindria que cambiar a un altre port, per a deixarlo lliure.

<br><br><br><br>

---

## PREGUNTA 5 — Cas integral: anàlisi d'una proposta (20 punts)

**VetCare Catalunya SL** és una cadena de 6 clíniques veterinàries repartides per Catalunya. Té 70 treballadors, un volum de negoci de 12 M€ i un balanç de 9 M€. A les clíniques es fan visites, operacions i vacunacions, i cada clínica té una petita botiga on es venen pinsos i medicaments. Cal guardar l'historial clínic de cada animal i enviar recordatoris de vacunes als propietaris.

Actualment cada clínica fa servir un programa diferent per a les visites, dues clíniques encara guarden els historials en paper, les nòmines es fan amb Excel i la comptabilitat la porta una gestoria externa.

Una consultora els ha fet aquesta proposta:

> 1. *"Com que el vostre balanç és inferior a 10 M€, sou una petita empresa i podeu optar a ajudes per a petites empreses."*
> 2. *"Us recomanem un ERP vertical genèric com Odoo, que s'adapta a qualsevol sector."*
> 3. *"L'instal·larem amb MySQL, que és el SGBD que coneix el nostre equip."*
> 4. *"Muntarem una arquitectura de 2 capes, que és la més robusta per a empreses amb diverses seus i molts usuaris."*
> 5. *"El contractareu en mode SaaS, així el vostre informàtic podrà actualitzar el sistema operatiu del servidor quan ho cregui convenient."*
> 6. *"L'ERP és tan intuïtiu que no caldrà fer cap formació: el personal s'hi adaptarà sol."*

**5.a)** Detecta i corregeix **com a mínim 4 errors** de la proposta. Per a cada error, explica per què és incorrecte i què seria correcte.

**Resposta:** la 4, ja que diu qu ela arquitectura de 2 capes es mes robusta quan en veritat es pitjor, ja que la de tres capes es bastant mes selectiva i moderna com per a millorar la gestio de dades. la 5, ja que un sistema SaaS no es pot manipular per un tecnic client, ha de ser manipulat per l'empresa, si volen que ho faci el tecnic han de posar un PaaS. la 6 ja que el personal si que ha de fer un curs per petit que sigui ja que sino podrien ocasionar problemes a futur. la 1 ja que son uns 70 treballadors i han de tenir el nom minim com a mitjana empresa ja que supera els 49 treballadors que serien el maxim de una petita empresa. 

<br><br><br><br><br><br>

**5.b)** Per a VetCare, és millor un ERP **vertical** o un d'**horitzontal**? Dona un avantatge i un inconvenient de cada opció **aplicats a aquest cas** i pren una decisió justificada.

**Resposta:** seria millor un erp vertical pero hauria de ser potent per a tenir registre de totes les medicines i inventari, pero com son mes duna clinica podria anar lent o que al caure el servidor tardes molt en tornar a obrir, en canvi l'horitzontal faria que al caure un servidor els altres funcionessin a la vegada pero per a guardar dades com linventari i coses bastant profundes el horitzontal funcionaria pitjor.

<br><br><br><br>

**5.c)** Amb un CRM n'hi hauria prou? Indica quines necessitats de VetCare cobriria un CRM i quines no.

**Resposta:** Amb un crm no hi hauria prou ja que es necessitarien un per a la clinica i un altre per a les botigues pero cubririen tots els gastos i ingresos ja que si n'hi ha un per a cada es podrien actualitzar totes les dades sense sobrecarrega.

<br><br><br>

**5.d)** Identifica **3 reptes** concrets que trobarà VetCare en implantar l'ERP (de tipus diferents) i proposa una mesura per a cadascun.

**Resposta:** 

<br><br><br><br>

**5.e)** Proposa **un indicador (KPI)** que permeti demostrar a la direcció, al cap d'un any, que l'ERP ha millorat el funcionament de l'empresa. Justifica per què és un bon indicador.

**Resposta:** L'indicador podria ser el de ventes ja que podriem posar un objectiu de diners nets guanyats i a partir d'aixo portar un millor seguiment.

<br><br>