# Diari de pràctiques — Gener 2026

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Manteniment i estabilització del Commissioning Web

**Durada:** 1 mes
**Persones implicades:** Jan Martínez

Durant el gener el commissioning web ja estava en ús diari pels equips d'IDP, Producció i Qualitat. El mes va estar dedicat principalment a fer-ne el seguiment, resoldre dubtes dels usuaris, corregir petits problemes detectats en l'ús real i assegurar-me que l'aplicació funcionava correctament en l'entorn de producció amb Docker. No hi va haver grans canvis de funcionalitat, sinó un treball de consolidació i estabilització del producte.

Per fer aquesta tasca he aplicat tots els coneixements tècnics acumulats durant el desenvolupament del projecte: React, Node.js, TypeScript, SQL Server i Docker.

He adquirit experiència en el manteniment d'una aplicació en producció: aprendre a prioritzar els problemes, comunicar-me amb els usuaris per entendre les seves necessitats i actuar amb cura per no introduir errors en un sistema en ús actiu.

Els coneixements de l'institut han estat d'utilitat mitjana en aquest context, ja que les habilitats més rellevants les he adquirit durant el propi projecte.

La valoració de la tasca és que té una importància alta dins l'empresa per garantir la continuïtat del servei. Per al meu aprenentatge ha estat valuosa perquè m'ha ensenyat una fase del cicle de vida del software que no s'aprèn a l'aula: el manteniment d'un producte real en producció.

---

## Tasca 2 — Integració dels programes de configuració i verificació amb la base de dades del Commissioning

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez, David B., Miguel Ángel L.

Fins a aquest punt, el commissioning web emmagatzemava les configuracions demanades pels clients, però els operaris de producció les havien de llegir manualment de la web i introduir-les al Sim7Up a mà. De la mateixa manera, la verificació seguia sent manual. L'objectiu d'aquesta tasca era tancar el cercle d'automatització: que els programes de configuració i verificació llegissin les dades directament de la base de dades del Commissioning i les apliquessin sense intervenció manual.

Durant el gener vam repartir la feina de la manera següent: el Miguel Ángel va crear una DLL de Commissioning que encapsulava tota la lògica d'accés a la base de dades —consultes, models i gestió d'errors. Un cop la DLL estava disponible, el David i jo la vam integrar als programes de configuració i verificació, afegint els nous processos que llegien les dades directament d'aquesta biblioteca. A continuació vaig anar fent millores progressives a la DLL a mesura que apareixien nous requisits o casos no contemplats inicialment.

Per fer aquesta tasca he aplicat coneixements d'SQL i d'accés a bases de dades apresos a l'institut, a més de l'experiència amb DLLs adquirida al setembre i el coneixement de l'estructura de la base de dades del Commissioning que ja tenia del seu desenvolupament.

He adquirit nous coneixements sobre com dissenyar una DLL com a capa d'abstracció compartida entre múltiples aplicacions, i sobre els avantatges de centralitzar la lògica d'accés a dades en una biblioteca reutilitzable en lloc de duplicar-la a cada programa.

Els coneixements de l'institut han estat d'utilitat alta, ja que SQL i la connexió a bases de dades des de codi eren continguts treballats al cicle.

La valoració de la tasca és que té una importància molt alta dins l'empresa, ja que és el pas que completa l'automatització del procés de commissioning d'extrem a extrem: del client a la producció sense intervenció manual. Per al meu aprenentatge ha estat molt enriquidora perquè he hagut de treballar alhora en dues tecnologies molt diferents (C# i SQL Server) i coordinar-me amb altres membres de l'equip.

---

## Tasca 3 — Resolució d'incidències a producció

**Durada:** Paral·lel al manteniment del commissioning web
**Persones implicades:** Jan Martínez

En paral·lel, vaig continuar resolent incidències puntuals amb els programes de configuració i verificació de la línia de producció. En aquest punt ja gestionava les incidències amb total autonomia.

Per fer aquesta tasca he aplicat les tècniques de depuració i resolució de problemes consolidades durant els mesos anteriors.

Els coneixements de l'institut han estat d'utilitat mitjana, especialment el raonament lògic i analític.

La valoració de la tasca és que té una importància alta dins l'empresa i per a mi ha servit per consolidar la capacitat de resoldre problemes tècnics en un entorn industrial de manera completament autònoma.
