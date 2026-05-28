# Diari de pràctiques — Desembre 2025

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Millores i correcció de bugs del Commissioning Web

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez

Durant la primera part del mes vaig continuar millorant el commissioning web a partir dels errors i suggeriments detectats en l'ús diari per part dels equips. Les principals aportacions van ser: reducció del temps de validesa de la cookie de sessió a 24 hores per motius de seguretat, correccions visuals diverses, i resolució d'un bug en l'edició del camp String que impedia desar correctament certes configuracions. També vaig afegir una alerta al login per indicar a l'usuari quan les credencials introduïdes eren incorrectes.

Per fer aquesta tasca he aplicat coneixements de seguretat web i de gestió de sessions apresos a l'institut, a més de l'experiència acumulada amb React i Node.js durant el mes anterior.

He après la importància de la seguretat en la gestió de sessions web i com petits errors de lògica en camps de formulari poden afectar l'experiència dels usuaris finals en un entorn real.

Els coneixements de l'institut han estat d'utilitat mitjana: els conceptes de seguretat en aplicacions web els havia vist, però la implementació pràctica la vaig haver d'aprendre al projecte.

La valoració de la tasca és que té una importància alta dins l'empresa perquè manté l'eina estable i segura. Per al meu aprenentatge ha estat útil per entendre com evoluciona una aplicació un cop posada en producció.

---

## Tasca 2 — Migració del sistema de desplegament de pm2 a Docker

**Durada:** 1 setmana
**Persones implicades:** Jan Martínez, Blai B.

Una de les millores més rellevants del mes va ser canviar el mètode de desplegament de l'aplicació. Fins aleshores el backend s'executava amb pm2 (un gestor de processos de Node.js) en un petit servidor que tenim al departament. Vaig migrar el sistema per desplegar tant el backend com el frontend en contenidors Docker, gestionats amb Docker Compose en el servidor de dockers de l'empresa amb l'ajuda del Blai d'IT. Vaig crear dos fitxers de composició: un per a l'entorn de desenvolupament (amb reconstrucció en calent) i un per a producció (amb els artefactes precompilats). A més, vaig implementar un script de build i empaquetament que compila el backend i el frontend i els empaqueta en una carpeta llesta per pujar al servidor.

Per fer aquesta tasca he aplicat els coneixements de sistemes i xarxes apresos a l'institut, que m'han ajudat a entendre els conceptes de contenidors, ports i serveis.

He adquirit nous coneixements sobre Docker i Docker Compose que no havia vist a l'institut: creació d'imatges personalitzades, configuració de serveis en xarxa interna, gestió de variables d'entorn en contenidors i estratègies de desplegament en entorns de producció.

Els coneixements de l'institut han estat d'utilitat alta per entendre el concepte de virtualització i aïllament de serveis, tot i que Docker en concret l'he après íntegrament a l'empresa.

La valoració de la tasca és que té una importància alta dins l'empresa, ja que Docker facilita el desplegament consistent i reproducible de l'aplicació en qualsevol servidor. Per al meu aprenentatge ha estat molt valuosa, ja que Docker és una eina fonamental en el desenvolupament professional modern.

---

## Tasca 3 — Resolució d'incidències a producció

**Durada:** Paral·lel al desenvolupament del commissioning web
**Persones implicades:** Jan Martínez

Al llarg del mes vaig continuar resolent incidències puntuals a la línia de producció, en paral·lel al treball sobre el commissioning web.

Per fer aquesta tasca he aplicat les tècniques de depuració i resolució de problemes consolidades durant els mesos anteriors.

Els coneixements de l'institut han estat d'utilitat mitjana, com en mesos anteriors.

La valoració de la tasca és que té una importància alta dins l'empresa per a la continuïtat de la producció, i per a mi ha servit per mantenir actius els coneixements de C# mentre treballava en un context tecnològic diferent.
