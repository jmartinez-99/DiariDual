# Diari de pràctiques — Març 2026

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Correccions de bugs i millores de seguretat bàsica

**Durada:** 1 setmana
**Persones implicades:** Jan Martínez

Al començament del mes vaig resoldre dos bugs importants que havien estat detectats en l'ús real de l'aplicació. El primer permetia que un usuari amb rol Commissioning pogués editar un commissioning que ja havia passat per producció des de la pantalla de client, cosa que no havia de ser possible. El segon afectava el login: els usuaris amb contrasenya guardada en text pla (migrats del sistema que vaig dissenyar anteriorment) no eren forçats a canviar-la correctament. Vaig modificar el mètode de login perquè detectés qualsevol contrasenya no xifrada i generés un token de restabliment obligatori.

Per fer aquesta tasca he aplicat coneixements de lògica de control d'accés i de gestió de sessions apresos a l'institut, aplicats al context de JWT i rols en una API REST.

He après com es gestionen correctament les migracions de seguretat en un sistema en producció sense interrompre el servei ni forçar un reinici general.

Els coneixements de l'institut han estat d'utilitat alta, ja que els conceptes de control d'accés i autenticació els havia vist al cicle, tot i que la implementació concreta amb JWT la vaig aprendre al projecte.

La valoració de la tasca és que té una importància alta dins l'empresa, ja que una aplicació amb dades de clients ha de tenir els controls d'accés correctes. Per al meu aprenentatge ha estat molt valuosa perquè m'ha ensenyat a pensar en la seguretat no com una fase final sinó un apartat que necessita millora continua.

---

## Tasca 2 — Sistema de registre d'usuaris amb verificació d'email i restabliment de contrasenya

**Durada:** 3 setmanes
**Persones implicades:** Jan Martínez

Fins a aquest punt, els usuaris es creaven manualment a la base de dades. Vaig implementar un sistema de registre complet perquè els clients poguessin donar-se d'alta per compte propi. El flux és el següent: l'usuari introdueix el seu codi de client (validat contra Navision), un email i una contrasenya; el backend crea el compte amb `EmailVerified = 0` i envia un correu amb un enllaç de verificació vàlid durant 8 hores; quan l'usuari fa clic a l'enllaç, el compte s'activa i ja pot fer login.

A més, vaig implementar el flux de restabliment de contrasenya: l'usuari sol·licita un email de recuperació, rep un token amb validesa d'una hora, i el fa servir per establir una nova contrasenya. També vaig afegir un interceptor al frontend que tanca la sessió automàticament si el compte de l'usuari ha estat desactivat per un administrador. Per a les alertes de tota l'aplicació vaig integrar SweetAlert2, substituint els alerts natius del navegador.

Per fer aquesta tasca he aplicat coneixements de protocols de xarxa (SMTP), de criptografia bàsica (tokens, hashes) i de disseny de fluxos d'autenticació apresos a l'institut.

He adquirit nous coneixements que no havia vist a l'institut: implementació d'un servei d'enviament de correus transaccionals amb Nodemailer, gestió de tokens de verificació amb caducitat i l'ús de SweetAlert2 per millorar l'experiència d'usuari en les alertes.

Els coneixements de l'institut han estat d'utilitat alta per entendre els conceptes subjacents (SMTP, tokens, hashes), tot i que la implementació pràctica l'he après al projecte.

La valoració de la tasca és que té una importància molt alta dins l'empresa, ja que permet que els clients s'autogestionin sense dependre del departament IDP per crear comptes. Per al meu aprenentatge ha estat una de les tasques més completes de tota l'estada: he implementat un sistema d'autenticació real de principi a fi.

---

## Tasca 3 — Resolució d'incidències a producció

**Durada:** Paral·lel al desenvolupament de la commissioning web
**Persones implicades:** Jan Martínez

Durant el mes vaig continuar donant suport puntual a la línia de producció. A partir d'aquest mes el meu horari va canviar a jornada completa (8:00–17:00), cosa que em va permetre estar més disponible per atendre incidències sense que afectés el ritme de desenvolupament.

Per fer aquesta tasca he aplicat les tècniques de depuració consolidades durant tota l'estada.

Els coneixements de l'institut han estat d'utilitat mitjana.

La valoració de la tasca és que té una importància alta dins l'empresa i per a mi ha servit per mantenir actius els coneixements de C# en paral·lel al treball en JavaScript i TypeScript.
