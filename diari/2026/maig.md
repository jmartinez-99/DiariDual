# Diari de pràctiques — Maig 2026

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Millores d'UX, redisseny visual i refactorització del projecte

**Durada:** 1 setmana
**Persones implicades:** Jan Martínez

Després d'una reunió amb l'equip on es van recollir els comentaris dels usuaris, vaig implementar un conjunt important de millores. Entre les més destacades: filtrat dels pedidos de venda per client (el rol Commissioning ara només veu els seus propis PV), possibilitat d'editar commissionings que encara no han passat a producció des de la vista de client, funció "Usar com a plantilla" per agilitzar la introducció de nous commissionings similars, login dual (els usuaris interns accedeixen per nom d'usuari i els clients per codi de client), redisseny complet de la paleta de colors a la identitat visual de Circutor (a partir d'ara a Circontrol només tindrem el client Circutor i Circutor serà qui rebi les comandes), i correcció de bugs de perpelleig, cerca i claus foranes de versió OCPP i tipus CBID. Vaig afegir també un botó al footer per accedir al manual d'usuari.

A continuació vaig fer una refactorització completa de l'estructura del projecte: vaig extreure lògica a hooks i utilitats reutilitzables (`useCatalogos`, `lineas.ts`, `validators.ts`), vaig reorganitzar els components i vaig millorar la separació de responsabilitats entre capes. A més, vaig fer la web completament *responsive* perquè funcionés correctament en pantalles de qualsevol mida i dispositius móvils.

Per fer aquesta tasca he aplicat coneixements de disseny de programari, patrons de components i experiència d'usuari apresos a l'institut, a més de l'experiència acumulada amb React al llarg del projecte.

He après com estructurar correctament un projecte React a mesura que creix: quan extreure lògica a hooks, com evitar la duplicació de codi i com mantenir els components llegibles i mantenibles.

Els coneixements de l'institut han estat d'utilitat alta per als principis de disseny i separació de responsabilitats, tot i que els patrons concrets de React els he après al projecte.

La valoració de la tasca és que té una importància alta dins l'empresa perquè millora significativament l'usabilitat per als clients i la mantenibilitat del codi. Per al meu aprenentatge ha estat molt valuosa perquè m'ha ensenyat a pensar en la qualitat del codi a llarg termini, no només en fer que les coses funcionin.

---

## Tasca 2 — Migració a JWT httpOnly i hardening de seguretat

**Durada:** 1 setmana
**Persones implicades:** Jan Martínez

Vaig migrar el sistema d'autenticació de sessió basada en cookie simple a **JWT (JSON Web Token)** guardat en una cookie `httpOnly`, que és inaccessible des de JavaScript i per tant protegida contra atacs XSS. Vaig refactoritzar el frontend per adaptar-lo al nou sistema i vaig millorar l'interceptor d'Axios per gestionar errors 401 i 403 de manera unificada.

A continuació vaig fer un *hardening* complet de la seguretat del backend: vaig implementar el middleware `requireRole` perquè els endpoints d'escriptura de commissionings només acceptin rols autoritzats, i el middleware `requirePvOwnership` perquè el rol Commissioning quedi acotat a les comandes de venda del seu propi client (tancant una vulnerabilitat IDOR). Vaig afegir *rate limiting* als endpoints sensibles (login, registre, recuperació de contrasenya) per mitigar atacs de força bruta, i missatges genèrics anti-enumeració al login i al *forgot-password* per no revelar si un compte existeix.

Per fer aquesta tasca he aplicat coneixements de seguretat informàtica, criptografia i protocols d'autenticació apresos a l'institut.

He adquirit nous coneixements molt rellevants: implementació de JWT amb cookies httpOnly, disseny de middleware d'autorització per rols, control d'accés a dades per propietari (IDOR prevention) i *rate limiting* en una API REST.

Els coneixements de l'institut han estat d'utilitat alta: els conceptes de seguretat, criptografia i autenticació els havia vist, però la implementació pràctica en una API real la he après al projecte.

La valoració de la tasca és que té una importància molt alta dins l'empresa, ja que l'aplicació gestiona dades de clients i les vulnerabilitats de control d'accés podrien exposar informació sensible. Per al meu aprenentatge ha estat la tasca on més he après sobre seguretat web real.

---

## Tasca 3 — Pipeline CI/CD, tests i documentació

**Durada:** 2 dies
**Persones implicades:** Jan Martínez

Vaig configurar un pipeline CI/CD a GitLab amb tres etapes: tests, *linting* i build, amb jobs independents per al backend i el frontend. Vaig afegir ESLint al backend i vaig ampliar la suite de tests unitaris amb Vitest, cobrint middleware d'autenticació i autorització, rutes principals i components de React. Finalment, vaig reescriure completament el README del projecte amb documentació tècnica exhaustiva: stack, bases de dades, endpoints, rols, fluxos principals, instruccions d'instal·lació i informació de seguretat.

Per fer aquesta tasca he aplicat coneixements de proves de programari i de documentació tècnica apresos a l'institut.

He adquirit nous coneixements sobre configuració de pipelines CI/CD amb GitLab CI, integració de linters en el flux de treball i escriptura de tests unitaris per a APIs REST i components React.

Els coneixements de l'institut han estat d'utilitat alta per entendre la importància dels tests i la documentació, tot i que les eines concretes (GitLab CI, Vitest, ESLint) les he après al projecte.

La valoració de la tasca és que té una importància alta dins l'empresa perquè garanteix que qualsevol canvi futur al codi passi per una validació automàtica. Per al meu aprenentatge ha estat molt valuosa: havia estudiat gitlab a l'institut però no haviem vist res de CI/CD i és la primera vegada que l'he configurat i posat en funcionament en un projecte real i m'ha semblat una eina molt útil.

---

## Tasca 4 — Historial de canvis, detecció de concurrència i suport multiidioma

**Durada:** 2 dies
**Persones implicades:** Jan Martínez

Vaig implementar un sistema d'historial de canvis que guarda un *snapshot* JSON de l'estat de cada commissioning cada vegada que s'edita, i permet als usuaris visualitzar versions anteriors des d'una vista de només lectura. Vaig afegir també un mecanisme de detecció de concurrència: si dos usuaris editen el mateix commissioning simultàniament, el segon rep un avís abans de sobreescriure els canvis de l'altre.

Per acabar el projecte, vaig implementar suport multiidioma complet (castellà/anglès) tant al frontend com al backend, incloent les plantilles d'email i un selector d'idioma persistent per usuari guardat a la base de dades.

Per fer aquesta tasca he aplicat coneixements de bases de dades (per als snapshots JSON i la preferència d'idioma), de disseny de sistemes (detecció de concurrència) i de localització d'interfícies apresos a l'institut.

He adquirit nous coneixements sobre implementació de sistemes d'historial de versions en aplicacions web, gestió de concurrència optimista i internacionalització (*i18n*) amb `react-i18next` i localització al backend.

Els coneixements de l'institut han estat d'utilitat alta, especialment els de bases de dades per al disseny de les taules d'historial.

La valoració de la tasca és que té una importància alta dins l'empresa, ja que l'historial de canvis és una funcionalitat molt útil per al departament de Qualitat i el suport multiidioma obre l'eina als clients internacionals. Per al meu aprenentatge, tanca el projecte de la manera que m'hauria agradat: amb l'aplicació madura, ben documentada, segura i preparada per créixer.
