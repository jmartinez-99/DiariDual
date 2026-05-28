# Diari de pràctiques — Novembre 2025

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Disseny i implementació de la versió inicial del Commissioning Web

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez

A producció poden arribar equips amb commissioning, és a dir, que el client demana una configuració específica dels equips. Fins ara això es gestionava amb fitxers Excel. Des del departament de Customer els enviaven una plantilla Excel al client i el client la retornava omplerta, moltes vegades amb errors. Després ens feien arribar el fitxer a nosaltres i nosaltres ho passàvem a producció. Una vegada a producció havien de mirar quines configuracions havia demanat el client, indicar-les al programa de configuració i després les havien de verificar manualment entrant a la web del router o per SSH. L'objectiu era automatitzar tot aquest procés utilitzant una base de dades. Per tant, vam decidir fer el projecte de Commissioning Web.

Commissioning Web és una aplicació web fullstack per gestionar el procés de comissionament dels equips de recàrrega de Circontrol. Permet als equips d'IDP, Producció, Qualitat i als clients registrar, visualitzar i editar les configuracions tècniques (OCPP, SIM, CBID, IP, etc.) associades a cada comanda de venda.

Durant les primeres setmanes del mes vaig dissenyar l'arquitectura del projecte i vaig implementar la primera versió funcional (v1.0.0.0). El backend el vaig fer amb Node.js, Express i TypeScript, connectat a dues instàncies de SQL Server: una base de dades pròpia de l'empresa (Fourier) per a usuaris i commissionings, i la base de dades de Navision (Hope), de només lectura, per consultar clients i pedidos de venda. El frontend el vaig fer amb React i Vite, també en TypeScript. Vaig implementar el sistema de login amb sessió basada en cookie i les pantalles bàsiques per crear i visualitzar commissionings.

Per fer aquesta tasca he aplicat coneixements d'SQL, de programació orientada a objectes i de client-servidor apresos a l'institut.

He adquirit nous coneixements que no havia vist a l'institut: React i el paradigma de components, Node.js i Express per a backends REST i disseny d'APIs, TypeScript aplicat a projectes fullstack reals, i la connexió simultània a múltiples bases de dades SQL Server des d'un servidor Node.

Els coneixements de l'institut han estat d'utilitat alta, especialment els de bases de dades i les bases de la programació, ja que sense ells no hauria pogut estructurar correctament les crides SQL ni la lògica de negoci.

La valoració de la tasca és que té una importància molt alta dins l'empresa, ja que cobreix una necessitat real que fins ara es gestionava de forma manual amb excel. Per al meu aprenentatge ha estat la tasca més important de tota l'estada: he après a liderar un projecte complet des de zero, prenent totes les decisions tècniques i d'arquitectura de manera autònoma i he aprofitat per aprendre i utilitzar tecnologíes modernes que son molt demandades al mon laboral com pot ser react, typescript o node.

---

## Tasca 2 — Iteració de millores i funcionalitats de la v1.1

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez

Un cop publicada la versió inicial, vaig incorporar ràpidament un gran nombre de millores basades en l'ús real de l'aplicació. Entre les més destacades: nou disseny per visualitzar les dades dels commissionings, sistema de cerca i navegació millorada, control de botons per rol d'usuari, verificació de ICCID duplicats, script de desplegament automatitzat, comprovació de doble mòdem i ICCID2, camp Partner automatitzat a partir del PV, marcatge de camps obligatoris i validacions prèvies a l'enviament del formulari.

Per fer aquestes millores he aplicat coneixements de validació de dades i d'experiència d'usuari (UX) apresos a l'institut, a més d'anar aprofundint en React i TypeScript a mesura que el projecte creixia.

He adquirit nous coneixements sobre gestió de rols en aplicacions web, automatització de desplegaments i la importància del feedback dels usuaris per prioritzar funcionalitats.

Els coneixements de l'institut han estat d'utilitat mitjana per a aquesta tasca concreta, ja que la majoria d'eines i patrons els he après directament treballant en el projecte.

La valoració de la tasca és que té una importància alta dins l'empresa, ja que cada millora feia l'eina més usable i fiable per als equips. Per al meu aprenentatge ha estat molt positiva, ja que he après a iterar ràpid sobre un producte real i a prendre decisions de disseny sota pressió.

---

## Tasca 3 — Eina C# per importar dades d'Excel a la base de dades del Commissioning

**Durada:** [3 dies]
**Persones implicades:** Jan Martínez

Mentre es desenvolupava el commissioning web, els clients encara no podien utilitzar-lo per introduir les seves configuracions. Per no bloquejar la producció durant la transició, vaig crear una eina d'escriptori en C# que permetia al departament IDP importar les dades dels fitxers Excel dels clients directament a la base de dades del Commissioning, sense haver-les d'introduir manualment camp per camp. L'eina llegia el fitxer Excel, validava les dades i les insertava a la base de dades en el format esperat per l'aplicació web.

Per fer aquesta tasca he aplicat coneixements de C#, Windows Forms i SQL apresos tant a l'institut com durant els mesos anteriors de l'estada, a més de l'experiència de treballar amb l'estructura de la base de dades del Commissioning que havia dissenyat jo mateix.

He adquirit nous coneixements sobre la lectura i processament de fitxers Excel des de C# i sobre com dissenyar eines de migració de dades que facin de pont entre un sistema antic i un de nou durant una transició.

Els coneixements de l'institut han estat d'utilitat alta, ja que el projecte combinava programació i SQL, continguts treballats al cicle.

La valoració de la tasca és que té una importància alta dins l'empresa, ja que va permetre que la producció continués funcionant amb les dades del Commissioning sense esperar que els clients adoptessin la web. Per al meu aprenentatge ha estat interessant perquè he hagut d'integrar en un mateix projecte les dues tecnologies principals que he après durant l'estada: C# i la base de dades del Commissioning.

---

## Tasca 4 — Resolució d'incidències a producció

**Durada:** Paral·lel al desenvolupament del commissioning web
**Persones implicades:** Jan Martínez

Durant tot el mes, en paral·lel al desenvolupament del commissioning web, vaig continuar donant suport a la línia de producció resolent incidències puntuals amb els programes de configuració i verificació existents.

Per fer aquesta tasca he aplicat les tècniques de depuració i resolució de problemes consolidades durant els mesos anteriors.

Els coneixements de l'institut han estat d'utilitat mitjana, ja que el raonament analític hi és present però el context tècnic específic l'he après a l'empresa.

La valoració de la tasca és que té una importància alta dins l'empresa per garantir la continuïtat de la producció, i per a mi ha estat útil per mantenir els coneixements de C# i depuració actius mentre treballava en un projecte molt diferent.
