# Diari de pràctiques — Febrer 2026

[← Tornar a la memòria principal](../../README.md)

---

## Tasca 1 — Correccions finals i millores d'ordenació al Commissioning Web

**Durada:** 1 setmana
**Persones implicades:** Jan Martínez

Durant el febrer vaig tancar la fase principal de desenvolupament del commissioning web amb una darrera versió (v1.1.12.1) que incloïa la correcció d'alguns errors de text i un canvi en l'ordenació de les comandes de venda, que ara es mostren de més recent a més antic per facilitar la feina dels usuaris. Tot i ser canvis aparentment menors, l'ordenació correcta és molt important per als equips que gestionen volums elevats de commissionings.

Per fer aquesta tasca he aplicat coneixements de SQL (ORDER BY i gestió de dates) apresos a l'institut, aplicats al context concret del commissioning web.

He consolidat la capacitat d'identificar millores d'usabilitat a partir del feedback dels usuaris i de traduir-les en canvis concrets i ben delimitats al codi.

Els coneixements de l'institut han estat d'utilitat alta per a la part de SQL, que era directament aplicable a la millora d'ordenació.

La valoració de la tasca és que té una importància mitjana dins l'empresa, ja que millora l'experiència d'ús d'una eina ja en producció. Per al meu aprenentatge ha servit per tancar el cicle complet del projecte: des del disseny inicial fins al refinament basat en l'ús real.

---

## Tasca 2 — Finalització de la integració dels programes amb el Commissioning

**Durada:** 3 setmanes
**Persones implicades:** Jan Martínez, David B., Miguel Ángel L.

Durant el febrer vam acabar la integració iniciada al gener. Un cop implementada la automatització, vam fer proves exhaustives a la línia de producció per assegurar que els programes llegien correctament les configuracions i que el procés de verificació automàtic funcionava sense errors. Vam haver de resoldre casos especials, com ara equips que arriben a producció sense commissioning associat, i vam ajustar la lògica de consulta per gestionar correctament les línies SIM.

Per fer aquesta tasca he aplicat tots els coneixements de C#, SQL i depuració acumulats durant l'estada, integrant-los en un sistema complex que combina aplicacions de Windows Forms amb una base de dades compartida amb una aplicació web.

He consolidat la capacitat de treballar en equip en un projecte tècnic complex, coordinant-me amb el David i el Miguel Ángel per integrar parts desenvolupades en paral·lel sense conflictes.

Els coneixements de l'institut han estat d'utilitat alta, especialment SQL i la lògica de programació estructurada.

La valoració de la tasca és que té una importància molt alta dins l'empresa: amb aquesta integració, tot el cicle de commissioning queda automatitzat. El client introdueix les configuracions a la web, producció les rep automàticament als programes i les aplica i verifica sense intervenció manual, eliminant els errors que es produïen amb el procés basat en Excel. Per al meu aprenentatge ha estat una de les tasques més completes, ja que ha unit tot el que he après durant l'estada en un resultat tangible i funcional.

---

## Tasca 3 — Resolució d'incidències a producció

**Durada:** Paral·lel al treball sobre el commissioning web
**Persones implicades:** Jan Martínez

Durant tot el mes vaig continuar donant suport a la línia de producció resolent incidències amb els programes de configuració i verificació.

Per fer aquesta tasca he aplicat les tècniques de depuració consolidades durant tota l'estada.

Els coneixements de l'institut han estat d'utilitat mitjana.

La valoració de la tasca és que té una importància alta dins l'empresa i per a mi ha representat la consolidació definitiva de la capacitat de resoldre problemes tècnics en un entorn industrial de manera autònoma i eficient.
