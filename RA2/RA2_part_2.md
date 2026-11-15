# **Activitat 2.2 - Implantació d’Odoo a Technova**

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

**Alumne:** [nom i cognoms]
**Entorn:** Odoo [indicar versió] en un contenidor Docker, interfície en castellà, base de dades nova anomenada `technova`.

> Les dades que no surten a l’enunciat estan marcades amb **(dada inventada)**. Els noms dels menús i dels camps són els de la interfície en castellà de la versió indicada i poden variar en altres versions d’Odoo.

---

# **3. Tasques a realitzar**

## **3.1 Configuració inicial**

### Creació de la base de dades

Amb el contenidor d’Odoo en marxa, s’accedeix a `http://localhost:8069` i, des del gestor de bases de dades, es crea una base de dades nova per a l’empresa:

| Camp | Valor |
| ----- | ----- |
| Nom de la base de dades | `technova` |
| Idioma | Español (ES) |
| País | España |
| Dades de demostració | Desmarcades (es treballa amb dades reals de TechNova) |

### Dades de l’empresa

Des d’*Ajustes → Compañías → Actualizar información de la compañía* s’introdueixen les dades de l’enunciat:

| Camp | Valor |
| ----- | ----- |
| Nombre de la compañía | TechNova Solutions |
| Calle | C/ Aragó 155 |
| Ciudad | Barcelona |
| Código postal | 08011 (dada inventada) |
| País | España |
| NIF | B12345674 (CIF corregit, vegeu la nota següent) |
| Correo electrónico | info@technova.com |
| Teléfono | 931234567 |
| Moneda | EUR |

### Nota sobre el CIF de l’enunciat

L’enunciat dona el CIF **B12345678**, però no és un CIF vàlid: l’últim caràcter és un dígit de control que es calcula a partir dels set dígits centrals (1234567):

1. Suma dels dígits de les posicions parelles: 2 + 4 + 6 = **12**.
2. Doble de cada dígit de les posicions imparelles, sumant les xifres del resultat: 1→2, 3→6, 5→10→1, 7→14→5, que dona **14**.
3. Total: 12 + 14 = 26. Dígit de control = 10 − 6 = **4**.

El CIF coherent amb aquests números és, doncs, **B12345674**. Com que Odoo valida el NIF amb el dígit de control i rebutja el B12345678, s’ha configurat l’empresa amb **B12345674** (dada corregida). Pel mateix motiu, els CIF inventats de clients i proveïdors d’aquesta entrega (vegeu l’annex) s’han calculat perquè siguin vàlids.

**Lliurable:** captura de la configuració de l’empresa.



---

## **3.2 Configuració del sistema**

### Mòduls instal·lats

Només s’instal·len els mòduls necessaris per a les cinc necessitats de l’enunciat (mínima superfície d’aplicacions):

| Necessitat | Mòdul | Nom tècnic | Ús a TechNova |
| ----- | ----- | ----- | ----- |
| Gestionar clients i proveïdors | Contactes | `contacts` | Fitxes d’Escola Digital BCN, FinanCorp, CloudWare i HardTech |
| Gestionar vendes | Vendes | `sale_management` | Pressupostos i comandes de venda |
| Gestionar compres | Compres | `purchase` | Sol·licituds de pressupost i comandes de compra |
| Factures i pagaments | Facturació | `account` | Factures de client i de proveïdor, pagaments i IVA |
| Gestionar projectes | Projecte | `project` | Projectes i tasques |
| Serveis que es venen per hores | Fulls d’hores | `hr_timesheet` | Imputació d’hores sobre projectes i tasques |

Odoo instal·la automàticament les dependències (per exemple, Empleats amb Fulls d’hores). No s’instal·la cap altre mòdul (Inventari, CRM, Fabricació…) perquè no és necessari per als processos demanats.

### Serveis que es venen per hores

Els quatre serveis de l’enunciat es creen com a productes de tipus **Servei** (valor tècnic `service`). Els dos que es venen per hores tenen la unitat de mesura **Horas** (activant *Unidades de medida* als ajustos de Vendes):

| Producte | Tipus | Unitat | Preu de venda | Política de facturació |
| ----- | ----- | ----- | ----- | ----- |
| Llicència Software Pro | Servei | Unitats | 1.200,00 € (dada inventada) | Prepagament / preu fix (quantitats demanades) |
| Pack de manteniment anual | Servei | Unitats | 600,00 € (dada inventada) | Prepagament / preu fix (quantitats demanades) |
| Suport tècnic per hores | Servei | Hores | 60,00 €/h (dada inventada) | Prepagament / preu fix (quantitats demanades) |
| Desenvolupament de software a mida | Servei | Hores | 75,00 €/h (dada inventada) | Prepagament / preu fix (quantitats demanades) |

S’ha triat facturar sobre quantitats demanades perquè permet facturar exactament les 5 hores contractades pel client sense haver de crear un projecte i imputar-hi hores abans de facturar. El mòdul Fulls d’hores queda disponible per registrar el temps real treballat (vegeu l’apartat 3.5) i, si l’empresa ho vol més endavant, es pot canviar la política a «Basat en fulls d’hores».

Tots els productes de venda porten l’**IVA 21 %**.

### Empreses: clients i proveïdors

Amb el mòdul Contactes es creen les quatre empreses amb què treballa TechNova (dos clients i dos proveïdors), mitjançant una importació massiva de CSV (vegeu l’annex). L’enunciat només n’indica el nom i el tipus; la resta de dades (CIF, adreça, correu i telèfon) són inventades i els CIF tenen el dígit de control vàlid.

| Empresa | Tipus | CIF (dada inventada) | Adreça (dada inventada) | Correu (dada inventada) | Telèfon (dada inventada) |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Escola Digital BCN | Client | B08765430 | Carrer de Provença 250, 08008 Barcelona | info@escoladigitalbcn.cat | 932111222 |
| FinanCorp | Client | A08234569 | Passeig de Gràcia 50, 08007 Barcelona | contacte@financorp.com | 934222333 |
| CloudWare | Proveïdor (hosting i servidors) | B28456788 | Calle de Alcalá 120, 28009 Madrid | facturacion@cloudware.es | 910333444 |
| HardTech | Proveïdor (maquinari) | B08999120 | Carrer de Pallars 180, 08005 Barcelona | comandes@hardtech.cat | 933555666 |

Les quatre es creen com a **empresa** (no com a persona) i amb el país **España**. Odoo les marca com a client o proveïdor automàticament quan hi fa la primera venda o compra.

### Empleats

El mòdul Empleats (`hr`) s’instal·la com a dependència de Fulls d’hores. Cada hora imputada en un full d’hores pertany a un empleat enllaçat a un usuari, per tant, els 4 treballadors amb usuari han de tenir fitxa d’empleat enllaçada al seu usuari. S’hi registra la plantilla de l’enunciat (10 treballadors) per mantenir l’organigrama a Odoo, encara que només 4 tinguin accés.

Els empleats pertanyen a 4 dels 5 departaments de l’empresa (RRHH no té cap dels 10 treballadors de l’enunciat): Administració, Desenvolupament, Vendes i Màrqueting. Es creen durant la importació amb l’opció «Crear nuevo valor» (vegeu l’annex).

| Empleat | Càrrec (enunciat) | Departament (dada inventada) | Usuari d’Odoo |
| ----- | ----- | ----- | ----- |
| Laura Martínez | Directora | Administració | Sí |
| Marc Vidal | CTO | Desenvolupament | Sí |
| Júlia Serra | Comercial | Vendes | Sí |
| David Romero | Tècnic | Desenvolupament | No |
| Clara Benet | Desenvolupadora Backend | Desenvolupament | Sí |
| Oriol Casellas | Desenvolupador Frontend | Desenvolupament | No |
| Núria Pons | Suport N1 | Desenvolupament | No |
| Jordi Riera | Administrador de sistemes | Desenvolupament | No |
| Eva Soler | Màrqueting digital | Màrqueting | No |
| Pau Ferrer | Comercial júnior | Vendes | No |

Primer es registren els 10 empleats amb la importació de `empleados.csv` (vegeu l’annex). Després, des de la fitxa de cada un dels 4 treballadors amb accés (pestanya *Ajustes RRHH*, camp *Usuario relacionado*), es crea el seu usuari d’Odoo i queda enllaçat a la fitxa d’empleat. Així no es dupliquen fitxes i cada usuari (Laura Martínez, Marc Vidal, Júlia Serra i Clara Benet) té el seu empleat amb el càrrec i el departament corresponents.

### Usuaris i permisos

Dels 10 treballadors, només 4 tenen usuari d’Odoo (tipus *usuari intern*):

| Usuari | Rol | Vendes | Compres | Facturació | Projecte | Fulls d’hores | Administració |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Laura Martínez (laura.martinez@technova.com, dada inventada) | Directora | Administrador | Administrador | Administrador | — | — | — |
| Júlia Serra (julia.serra@technova.com, dada inventada) | Comercial | Usuari: només documents propis | — | — | — | — | — |
| Marc Vidal (marc.vidal@technova.com, dada inventada) | CTO | — | — | — | Administrador | Administrador | Administració del sistema (Configuració) |
| Clara Benet (clara.benet@technova.com, dada inventada) | Desenvolupadora Backend | — | — | — | Usuari | Usuari: només els seus fulls d’hores | — |

### Justificació dels 4 usuaris

L’enunciat limita l’accés a 4 treballadors. S’han triat perquè, entre tots, cobreixen cada procés que s’ha de gestionar a Odoo (vendes, compres i facturació, projectes i administració del sistema) amb una sola persona responsable de cada àrea:

- **Laura Martínez (Directora):** és qui té la visió global del negoci i la responsabilitat econòmica. Gestiona compres i facturació, que són les operacions amb impacte directe en la tresoreria, i revisa les vendes.
- **Júlia Serra (Comercial):** és qui treballa el dia a dia amb els clients i fa els pressupostos. S’ha triat la comercial i no la comercial júnior perquè té més responsabilitat sobre la cartera de clients; la júnior es pot afegir més endavant amb el mateix rol.
- **Marc Vidal (CTO):** lidera tècnicament els projectes i, a més, és la persona adequada per administrar la plataforma, perquè de les 4 persones amb usuari no n’hi ha cap amb perfil d’administració de sistemes.
- **Clara Benet (Desenvolupadora Backend):** les tasques d’un projecte només es poden assignar a usuaris d’Odoo, així que cal tenir com a mínim una persona de desenvolupament amb usuari. Es tria el perfil backend perquè és qui construeix el mòdul principal del projecte.

No tenen usuari, per no ser imprescindibles per als processos configurats: Jordi Riera (administrador de sistemes), David Romero (tècnic), Oriol Casellas (frontend), Núria Pons (suport N1), Eva Soler (màrqueting digital) i Pau Ferrer (comercial júnior). Si més endavant calgués, s’hi poden afegir amb el rol corresponent.

### Justificació dels permisos (principi de mínim privilegi)

Cada usuari només té els permisos que necessita per fer la seva feina:

- **Directora:** administrador de Vendes, Compres i Facturació perquè ha d’aprovar comandes, validar factures i registrar pagaments, i configurar aquestes àrees. No té accés a Projecte ni a la configuració del sistema.
- **Comercial:** rol d’usuari a Vendes amb accés **només als seus documents**, de manera que no veu els pressupostos d’altres comercials. No té accés a Compres ni a Facturació, per separar funcions: qui ven no gestiona pagaments ni compres.
- **CTO:** administrador de Projecte i Fulls d’hores per gestionar projectes, tasques i hores de l’equip, i administració del sistema per instal·lar mòduls i gestionar usuaris. És el permís més alt i es limita a una sola persona. No accedeix a Vendes, Compres ni Facturació.
- **Desenvolupadora Backend:** usuari de Projecte per treballar les tasques assignades, i usuari de Fulls d’hores limitat als **seus propis fulls d’hores**, de manera que no veu les hores dels companys.

**Lliurable:** captura dels mòduls instal·lats i dels usuaris creats amb els seus permisos.

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20223704.png)

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20224032.png)

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20225651.png)

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20225818.png)


![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20225945.png)

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20230124.png)

---

## **3.3 Operacions de venda**

**Client:** Escola Digital BCN (CIF B08765430, dada inventada).

Procés seguit, repartit segons els rols definits:

1. **Pressupost (Júlia Serra, Comercial):** *Ventas → Presupuestos → Nuevo*. Client: Escola Digital BCN. Línies:

   | Producte | Quantitat | Preu unitari | Impostos | Subtotal |
   | ----- | ----- | ----- | ----- | ----- |
   | Llicència Software Pro | 1 unitat | 1.200,00 € | IVA 21 % | 1.200,00 € |
   | Suport tècnic per hores | 5 hores | 60,00 € | IVA 21 % | 300,00 € |

   Base imposable: 1.500,00 €. IVA 21 %: 315,00 €. **Total: 1.815,00 €.**

2. **Confirmació de la comanda (Júlia Serra):** el pressupost passa a comanda de venda.
3. **Factura (Laura Martínez, Directora):** botó *Crear factura* → factura normal. L’esborrany es revisa i es **confirma**, i queda en estat *Publicada*.
4. **Pagament (Laura Martínez):** botó *Registrar pago* pel total de 1.815,00 € amb el diari de banc. La factura passa a l’estat **Pagada**.

**Lliurable:** captura de la factura pagada.

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20231116.png)

---

## **3.4 Operacions de compra**

**Proveïdor:** CloudWare (CIF B28456788, dada inventada).

### Creació del producte

*Compras → Productos → Nuevo*:

| Camp | Valor |
| ----- | ----- |
| Nombre | Hosting anual premium |
| Tipo de producto | Servicio (`service`) |
| Se puede comprar | Sí |
| Se puede vender | No |
| Coste | 960,00 € (dada inventada) |
| Política de control | En cantidades pedidas (`purchase`) |

Es tria **«en quantitats demanades»** perquè és un servei: no hi ha recepció de mercaderia ni mòdul d’Inventari, de manera que no hi ha «quantitats rebudes» sobre les quals controlar la factura. Així, la factura del proveïdor es pot fer directament sobre el que s’ha demanat a la comanda.

### Procés

1. **Sol·licitud de pressupost (Laura Martínez, Directora):** *Compras → Pedidos → Nuevo*. Proveïdor: CloudWare. Línia: Hosting anual premium, quantitat 1, preu 960,00 €, IVA 21 % suportat.

   Base imposable: 960,00 €. IVA 21 %: 201,60 €. **Total: 1.161,60 €.**

2. **Confirmar la comanda de compra.**
3. **Factura del proveïdor:** botó *Crear factura*. S’informa la referència de la factura del proveïdor (FAC-2026-0412, dada inventada) i la data de factura, i es **confirma**.
4. **Pagament:** *Registrar pago* pel total de 1.161,60 €. La factura passa a l’estat **Pagada**.

**Lliurable:** captura de la factura del proveïdor pagada.

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20231406.png)

---

## **3.5 Projectes**

*Proyecto → Proyectos → Nuevo*:

| Camp | Valor |
| ----- | ----- |
| Nombre | Implementació Software per FinanCorp |
| Cliente | FinanCorp |
| Responsable del proyecto | Marc Vidal |
| Hojas de horas | Activades |

Tasques creades i assignades segons el rol:

| Tasca | Assignada a | Motiu |
| ----- | ----- | ----- |
| Anàlisi inicial | Marc Vidal (CTO) | L’anàlisi de requisits i el disseny de la solució corresponen al perfil tècnic de més responsabilitat |
| Desenvolupament del mòdul principal | Clara Benet (Desenvolupadora Backend) | El desenvolupament del nucli del programari correspon a un perfil de desenvolupament backend |

Només es poden assignar tasques a usuaris d’Odoo, i per això aquests dos treballadors són dels 4 que tenen usuari (apartat 3.2). La Directora i la Comercial no hi participen: l’anàlisi i el desenvolupament no són les seves funcions.

**Lliurable:** captura del projecte amb les tasques.

![](/SGE/imatges/Captura%20de%20pantalla%202026-11-15%20231737.png)

---

## **3.6 Pregunta final**

**Per què és important configurar correctament els permisos i rols dels usuaris en un ERP?**

Un ERP concentra les dades més sensibles de l’empresa (clients, preus, factures, costos i projectes), i configurar bé els permisos garanteix que cada persona només veu i fa el que li correspon. Aplicar el principi de mínim privilegi redueix els errors accidentals, els fraus i les fuites d’informació. També permet separar funcions: qui ven no aprova compres ni pagaments. Uns rols ben definits donen traçabilitat, és a dir, es pot saber qui ha fet cada operació, cosa clau per a les auditories i per complir la normativa fiscal i de protecció de dades. A més, evita que un usuari amb massa permisos modifiqui la configuració o dades d’altres departaments, i facilita el creixement: incorporar una persona nova és assignar-li un rol, no reconfigurar res.

---

## Annex. Fitxers d’importació (CSV)

Els fitxers s’han de desar en **UTF-8 sense BOM**. Amb BOM, Odoo no reconeix el nom de la primera columna i dona l’error «Los contactos requieren un nombre». Es pot comprovar amb `head -c3 contactes.csv | xxd` (si apareix `efbbbf`, té BOM). Atenció: l’opció «CSV UTF-8» d’Excel afegeix BOM.

### contactes.csv

Al camp País s’escriu «España» (no «Spain») perquè la interfície és en castellà. Tots els CIF, adreces, correus i telèfons són dada inventada, i els CIF tenen el dígit de control vàlid.

```csv
Nombre,Es una empresa,NIF,Calle,Código postal,Ciudad,País,Correo electrónico,Teléfono
Escola Digital BCN,1,B08765430,Carrer de Provença 250,08008,Barcelona,España,info@escoladigitalbcn.cat,932111222
FinanCorp,1,A08234569,Passeig de Gràcia 50,08007,Barcelona,España,contacte@financorp.com,934222333
CloudWare,1,B28456788,Calle de Alcalá 120,28009,Madrid,España,facturacion@cloudware.es,910333444
HardTech,1,B08999120,Carrer de Pallars 180,08005,Barcelona,España,comandes@hardtech.cat,933555666
```

### productes.csv

El tipus de producte s’indica amb el valor tècnic en minúscules (`service`) i la política de control amb `purchase`. Les unitats de mesura «Horas» dels dos serveis per hores s’assignen després a mà. Preus i costos són dada inventada.

```csv
Nombre,Tipo de producto,Precio de venta,Coste,Se puede vender,Se puede comprar,Política de control
Llicència Software Pro,service,1200,0,1,0,
Pack de manteniment anual,service,600,0,1,0,
Suport tècnic per hores,service,60,0,1,0,
Desenvolupament de software a mida,service,75,0,1,0,
Hosting anual premium,service,0,960,0,1,purchase
```

### empleados.csv

Conté els 10 empleats de la plantilla de l’enunciat. Si els departaments no existeixen abans d’importar, a la pantalla d’importació s’escull «Crear nuevo valor» al desplegable «Cuando un valor no puede coincidir»; així Odoo els crea amb el nom del fitxer. La columna *Cargo* s’assigna al camp *Título del puesto*. Departaments i correus són dada inventada.

```csv
Nombre del empleado,Cargo,Departamento,Correo electrónico del trabajo
Laura Martínez,Directora,Administració,laura.martinez@technova.com
Marc Vidal,CTO,Desenvolupament,marc.vidal@technova.com
Júlia Serra,Comercial,Vendes,julia.serra@technova.com
David Romero,Tècnic,Desenvolupament,david.romero@technova.com
Clara Benet,Desenvolupadora Backend,Desenvolupament,clara.benet@technova.com
Oriol Casellas,Desenvolupador Frontend,Desenvolupament,oriol.casellas@technova.com
Núria Pons,Suport N1,Desenvolupament,nuria.pons@technova.com
Jordi Riera,Administrador de sistemes,Desenvolupament,jordi.riera@technova.com
Eva Soler,Màrqueting digital,Màrqueting,eva.soler@technova.com
Pau Ferrer,Comercial júnior,Vendes,pau.ferrer@technova.com
```
