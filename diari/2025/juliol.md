# Diari de pràctiques — Juliol 2025

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Adaptar programes de configuració i verificació per al SONIC

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez, David B.

A producció fan servir dos programes de configuració, el CirSetup i el Sim7Up, i dos programes de verificació anomenats Sequenciadors, un per a equips AC (Corrent Alterna) i l'altre per a DC (Corrent Contínua). Tots aquests programes són desenvolupats pel departament IDP. Ha entrat a producció un nou model de carregador DC, el SONIC. La meva tasca consistia en crear una nova màquina d'estats per al SONIC i adaptar tot el procés de verificació. Tabé vaig fer junt amb el David la part del Sim7Up i ell va fer el Sequenciador AC.

Per fer aquesta tasca he aplicat les bases de programació i la programació orientada a objectes apreses a l'institut. A l'empresa he après a dissenyar i implementar màquines d'estats en Windows Forms aplicades a un procés industrial real.

Els coneixements adquirits a l'institut han tingut un grau d'utilitat alt, ja que la programació orientada a objectes és fonamental per estructurar correctament una màquina d'estats.

Quant a la valoració de la tasca, considero que té una importància alta dins l'empresa perquè sense aquestes modificacions no podrien produir equips SONIC. Per al meu aprenentatge també ha estat molt positiva, ja que m'ha permès practicar en un context real i amb un impacte directe a la producció.

---

## Tasca 2 — Crear report per a Circutor al Sequenciador DC

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez, Miguel Ángel L.

El Sequenciador AC, al final del procés de verificació, a més de guardar el registre al Checklist, genera un report per a Circutor amb unes dades concretes i el puja al seu servidor FTP. La tasca consistia en implementar el mateix comportament al Sequenciador DC.

Com que no disposàvem de la informació concreta que volien a Circutor, el Miguel Ángel i jo vam crear una plantilla inicial amb les dades que creiem que podrien necessitar. Mentre el Miguel Ángel es comunicava amb Circutor per determinar la plantilla definitiva, jo vaig investigar el codi del Sequenciador DC, ja que encara no n'estava familiaritzat i em va costar entendre com encaixar el nou procés. Un cop ho vaig tenir clar vaig anar creant els mètodes necessaris amb la plantilla inicial. Quan vam rebre la plantilla definitiva vaig fer els ajustos finals i vaig acabar la tasca. Però una vegada acabada ens vam trobar que el servidor FTP de Circutor no funcionava correctament i el tema va quedar aturat.

Per fer aquesta tasca he aplicat els coneixements de depuració apresos durant el primer mes de pràctiques, i els coneixements d'accés a xarxes i transferència de fitxers adquirits a l'institut.

He adquirit nous coneixements que no havia vist a l'institut, com ara la integració amb servidors FTP des d'una aplicació de Windows Forms i la capacitat d'entendre i modificar projectes de codi complex sense haver-los creat des de zero.

Els coneixements de l'institut han estat d'utilitat mitjana: el concepte de transferència de fitxers per xarxa el tenia present, però la implementació concreta la vaig haver d'aprendre a l'empresa.

La valoració de la tasca és que té una importància baixa dins l'empresa, ja que no era per a ús intern sinó per a Circutor i tampoc era una funcionalitat essencial per a ells, sinó una millora. Per a mi ha estat útil per seguir practicant la depuració i per aprendre a moure'm per l'estructura de programes complexos que no he creat jo.
