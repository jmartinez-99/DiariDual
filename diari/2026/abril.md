# Diari de pràctiques — Abril 2026

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Estabilització i publicació de la v1.2: registre, verificació i restabliment de contrasenya

**Durada:** 2 setmanes
**Persones implicades:** Jan Martínez

Durant l'abril vaig consolidar totes les funcionalitats implementades al març en una versió estable (v1.2.0.1). Vaig fer proves exhaustives de tot el flux d'autenticació —registre, verificació d'email, login, restabliment de contrasenya i tancament de sessió per compte desactivat— i vaig corregir els problemes que anaven apareixent. A més, vaig refinar les comprovacions del codi de client per assegurar que el camp s'introduïa correctament i que s'associava bé a l'usuari en totes les operacions.

Per fer aquesta tasca he aplicat coneixements de proves de programari i de disseny de casos de prova apresos a l'institut, aplicats a un sistema d'autenticació real.

He après la importància de fer proves de cap a cap (*end-to-end*) en fluxos crítics com el registre i la recuperació de contrasenya, on un error pot deixar un usuari sense accés.

Els coneixements de l'institut han estat d'utilitat alta per estructurar les proves i pensar en casos límit, tot i que les eines concretes les he après al projecte.

La valoració de la tasca és que té una importància molt alta dins l'empresa, ja que era la primera versió de l'aplicació que els clients podien fer servir de manera autònoma. Per al meu aprenentatge ha estat valuosa per entendre com es valida i estabilitza una funcionalitat crítica abans de posar-la en producció.

---

## Tasca 2 — Resolució d'incidències a producció

**Durada:** Paral·lel al treball sobre el commissioning web
**Persones implicades:** Jan Martínez

Durant el mes vaig continuar donant suport a la línia de producció resolent incidències puntuals amb els programes de configuració i verificació.

Per fer aquesta tasca he aplicat les tècniques de depuració consolidades durant tota l'estada.

Els coneixements de l'institut han estat d'utilitat mitjana.

La valoració de la tasca és que té una importància alta dins l'empresa per a la continuïtat de la producció, i per a mi ha servit per mantenir els coneixements de C# actius.
