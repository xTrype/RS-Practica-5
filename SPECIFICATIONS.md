# SPECIFICATIONS.md — Tasks_app

## 1. Visió general

`tasks_app` és una aplicació de línia de comandes per gestionar tasques acadèmiques. Desa el registre localment a `data/tasks.json`. En tres sprints incorpora la creació i el llistat, la gestió de terminis i les consultes amb resum o filtres.

## 2. Model de dades

El fitxer `data/tasks.json` conté una llista de tasques.

```mermaid
classDiagram
    class Tasca {
        +int id
        +string títol
        +string assignatura
        +string estat
        +string data_límit
    }
    note for Tasca "data_límit és opcional"
```

L'`id` es manté en editar la tasca. L'estat admet els valors `pendent` (en crear la tasca) i `completada`. La `data_límit` és opcional i té format `YYYY-MM-DD`. Si el camp no hi és, la tasca es considera sense data límit.

## 3. Especificació dels tres sprints

Les comandes dels escenaris s'executen amb `python src/tasks_app.py`. Els requisits segueixen el patró SOPHIST «[condició] + el sistema tasks_app + ha de + [donar a l'estudiant la possibilitat de / ser capaç de] + verb en infinitiu + objecte + [detalls]».

### Sprint 1 · Creació i llistat

L'estudiant pot afegir tasques i consultar el registre.

**Històries d'usuari**

- **US-01.** Com a estudiant, vull afegir tasques amb títol i assignatura per tal de recordar els meus deures.
- **US-02.** Com a estudiant, vull consultar les tasques registrades per tal d'organitzar el meu temps.

**Requisits SOPHIST**

| ID | Requisit |
| --- | --- |
| RF-01 | El sistema `tasks_app` ha de desar les tasques a `data/tasks.json`. |
| RF-02 | Quan una operació accedeix al registre i el fitxer encara no existeix, el sistema `tasks_app` ha de crear-lo amb la llista buida `[]`. |
| RF-03 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat de crear una tasca pendent amb `add --title TÍTOL --subject ASSIGNATURA`. |
| RF-04 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat de consultar totes les tasques registrades amb `list`, amb una línia per tasca en el format `[<id>] <títol> (<assignatura>) - estat: <estat>`. |

**Escenaris Gherkin**

| ID | Atès que | Quan | Aleshores | Requisits |
| --- | --- | --- | --- | --- |
| GS-01 | El registre és buit. | `add --title "Pràctica 1" --subject RS` | Es desa la tasca amb ID 1 i estat `pendent`, i es mostra `Tasca [ID: 1] creada amb èxit`. | RF-01, RF-02, RF-03 |
| GS-02 | `data/tasks.json` encara no existeix. | `list` | Es mostra `Registre de tasques buit.` i es crea el fitxer amb `[]`. | RF-02, RF-43 |
| GS-03 | Hi ha dues tasques pendents sense data límit, `Pràctica 1` (RS, ID 1) i `Examen parcial` (SO, ID 2), en aquest ordre al fitxer. | `list` | Es mostren, en aquest ordre, `[1] Pràctica 1 (RS) - estat: pendent` i `[2] Examen parcial (SO) - estat: pendent`, una per línia. | RF-04 |

### Sprint 2 · Data límit, edició i priorització

L'estudiant pot editar i completar tasques. El llistat indica quines tasques pendents han vençut o vencen aviat.

**Històries d'usuari**

- **US-03.** Com a estudiant, vull assignar una data límit per tal de planificar el meu temps d'estudi.
- **US-04.** Com a estudiant, vull editar les dades d'una tasca per tal de corregir-la.
- **US-05.** Com a estudiant, vull marcar una tasca com a completada per tal de seguir el meu progrés.
- **US-06.** Com a estudiant, vull veure quines tasques són urgents o han caducat per tal de prioritzar-les.
- **US-07.** Com a estudiant, vull rebre missatges d'error clars per tal de corregir les dades introduïdes.
- **US-08.** Com a estudiant, vull fixar una data de referència per tal de consultar la prioritat de les tasques en una data concreta.

**Requisits SOPHIST**

| ID | Requisit |
| --- | --- |
| RF-05 | Quan una tasca té data límit, el sistema `tasks_app` ha de desar-la en el camp `data_límit` amb format `YYYY-MM-DD`. |
| RF-06 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat d'indicar la data límit d'una tasca nova amb l'opció `--due YYYY-MM-DD` d'`add`. |
| RF-07 | Quan es crea una tasca amb data límit, el sistema `tasks_app` ha de mostrar `Tasca [ID: <id>] creada amb èxit`. |
| RF-08 | El sistema `tasks_app` ha de ser capaç de llegir les tasques del primer sprint que no contenen el camp `data_límit`. |
| RF-09 | Quan un registre no conté el camp `data_límit`, el sistema `tasks_app` ha de tractar-lo com una tasca sense data límit. |
| RF-10 | Quan `add` o `edit` rep una data inexistent o amb un format diferent de `YYYY-MM-DD`, el sistema `tasks_app` ha de mostrar `Error: data límit no vàlida. Format esperat: YYYY-MM-DD.` |
| RF-11 | Quan `add` o `edit` rep una data límit no vàlida, el sistema `tasks_app` ha de mantenir intacte `data/tasks.json`. |
| RF-12 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat d'editar una tasca amb `edit --id ID` i les opcions `--title`, `--subject`, `--due` o `--status`. |
| RF-13 | Quan es modifica una tasca, el sistema `tasks_app` ha de conservar-ne l'ID. |
| RF-14 | Quan l'estudiant només indica alguns camps amb `edit`, el sistema `tasks_app` ha de conservar els valors dels camps omesos. |
| RF-15 | Quan l'edició és correcta, el sistema `tasks_app` ha de mostrar `Tasca [ID: <id>] actualitzada amb èxit`. |
| RF-16 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat de marcar una tasca com a `completada` amb `complete --id ID`. |
| RF-17 | Quan es completa una tasca, el sistema `tasks_app` ha de mostrar `Tasca [ID: <id>] completada amb èxit`. |
| RF-18 | Quan l'ID indicat a `edit` o `complete` no existeix, el sistema `tasks_app` ha de mostrar `Error: no existeix la tasca amb ID <id>.` |
| RF-19 | Quan l'ID indicat a `edit` o `complete` no existeix, el sistema `tasks_app` ha de mantenir intacte `data/tasks.json`. |
| RF-20 | Quan una tasca pendent venç abans de la data de referència, el sistema `tasks_app` ha de mostrar l'etiqueta `[CADUCADA]` al llistat. |
| RF-21 | Quan una tasca pendent venç entre la data de referència i els sis dies següents, ambdós inclosos, el sistema `tasks_app` ha de mostrar l'etiqueta `[URGENT]` al llistat. |
| RF-22 | Quan una tasca no té data límit, el sistema `tasks_app` ha de mostrar-la al llistat sense etiqueta. |
| RF-23 | Quan una tasca està completada, el sistema `tasks_app` ha de mostrar-la al llistat sense etiqueta. |
| RF-24 | Quan una tasca pendent venç a set dies o més de la data de referència, el sistema `tasks_app` ha de mostrar-la al llistat sense etiqueta. |
| RF-25 | Quan comprova els terminis, el sistema `tasks_app` ha de prendre com a referència el valor vàlid de `TASKS_TODAY` en format `YYYY-MM-DD` o, si no n'hi ha cap, la data actual del sistema. |

Si una tasca té data límit, `list` afegeix ` - data límit: <YYYY-MM-DD>` al format del primer sprint i, si escau, un espai seguit de l'etiqueta.

**Escenaris Gherkin**

| ID | Atès que | Quan | Aleshores | Requisits |
| --- | --- | --- | --- | --- |
| GS-04 | El registre no conté tasques. | `add --title "Pràctica 1" --subject RS --due 2026-06-20` | Es mostra `Tasca [ID: 1] creada amb èxit` i es desa `Pràctica 1` (RS, ID 1, estat `pendent`) amb data límit `2026-06-20`. | RF-01, RF-03, RF-05, RF-06, RF-07 |
| GS-05 | El registre conté una tasca del primer sprint, `Pràctica 1` (RS, ID 1, estat `pendent`), sense el camp `data_límit`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent`. | RF-04, RF-08, RF-09 |
| GS-06 | `data/tasks.json` conté `[]`. | `add --title "Pràctica 1" --subject RS --due 15/06/2026` | Es mostra `Error: data límit no vàlida. Format esperat: YYYY-MM-DD.` i el fitxer queda intacte. | RF-10, RF-11 |
| GS-07 | `data/tasks.json` conté `[]`. | `add --title "Pràctica 1" --subject RS --due 2026-02-30` | Es mostra `Error: data límit no vàlida. Format esperat: YYYY-MM-DD.` i el fitxer queda intacte. | RF-10, RF-11 |
| GS-08 | La tasca `1` és `Pràctica 1` (`RS`), està `pendent` i venç el `2026-06-20`. | `edit --id 1 --title "Pràctica 2" --subject SO --due 2026-06-21 --status completada` | Es mostra `Tasca [ID: 1] actualitzada amb èxit`.<br>Es desa amb l'ID `1`, el títol `Pràctica 2`, l'assignatura `SO`, l'estat `completada` i la data `2026-06-21`. | RF-12, RF-13, RF-15 |
| GS-09 | La tasca `1` és `Pràctica 1` (`RS`), està `pendent` i venç el `2026-06-20`. | `edit --id 1 --title "Pràctica 2"` | Es mostra `Tasca [ID: 1] actualitzada amb èxit`.<br>Es desa amb el títol `Pràctica 2` i conserva l'ID `1`, l'assignatura `RS`, l'estat `pendent` i la data `2026-06-20`. | RF-12, RF-13, RF-14, RF-15 |
| GS-10 | El registre conté una única tasca amb ID 1. | `edit --id 99 --title Inexistent` | Es mostra `Error: no existeix la tasca amb ID 99.` i el fitxer queda intacte. | RF-18, RF-19 |
| GS-11 | La tasca 1 està pendent. | `complete --id 1` | Es mostra `Tasca [ID: 1] completada amb èxit`. L'estat passa a `completada` i la resta de camps es mantenen. | RF-16, RF-17 |
| GS-12 | El registre conté una única tasca amb ID 1. | `complete --id 99` | Es mostra `Error: no existeix la tasca amb ID 99.` i el fitxer queda intacte. | RF-18, RF-19 |
| GS-13 | `TASKS_TODAY=2026-06-15`. `Pràctica 1` (RS, ID 1) està pendent i venç el `2026-06-14`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-14 [CADUCADA]`. | RF-20 |
| GS-14 | `TASKS_TODAY=2026-06-15`. `Pràctica 1` (RS, ID 1) està pendent i venç el `2026-06-15`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-15 [URGENT]`. | RF-21 |
| GS-15 | `TASKS_TODAY=2026-06-15`. `Pràctica 1` (RS, ID 1) està pendent i venç el `2026-06-21`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-21 [URGENT]`. | RF-21 |
| GS-16 | `TASKS_TODAY=2026-06-15`. `Pràctica 1` (RS, ID 1) està pendent i venç el `2026-06-22`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-22`. | RF-24 |
| GS-17 | `Pràctica 1` (RS, ID 1) està pendent i no té data límit. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent`. | RF-22 |
| GS-18 | `TASKS_TODAY=2026-06-15`. `Pràctica 1` (RS, ID 1) està completada i té com a data límit el `2026-06-10`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: completada - data límit: 2026-06-10`. | RF-23 |
| GS-19 | Una tasca pendent venç el `2026-06-20`. | `list` amb `TASKS_TODAY=2026-06-15` i després amb `TASKS_TODAY=2026-06-10`. | La tasca es mostra amb `[URGENT]` en la primera consulta i sense etiqueta en la segona. | RF-21, RF-24, RF-25 |
| GS-20 | La tasca 1 és `Pràctica 1` (RS, estat `pendent`) i venç el `2026-06-20`. | `edit --id 1 --due 2026-02-30` | Es mostra `Error: data límit no vàlida. Format esperat: YYYY-MM-DD.` i el fitxer queda intacte. | RF-10, RF-11 |
| GS-21 | `TASKS_TODAY=2026-06-15`. `Pràctica 1` (RS, ID 1) està pendent i venç el `2026-06-23`. | `list` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-23`. | RF-24 |
| GS-22 | Una tasca pendent venç el `1970-01-01` i `TASKS_TODAY` no està definida. | `list` | La tasca es mostra amb `[CADUCADA]` en relació amb la data del sistema. | RF-20, RF-25 |

### Sprint 3 · Resum, filtratge i cerca

L'estudiant pot consultar els recomptes del registre o localitzar tasques per assignatura i títol.

**Històries d'usuari**

- **US-09.** Com a estudiant, vull veure un resum per tal de saber com porto les tasques.
- **US-10.** Com a estudiant, vull filtrar per assignatura per tal de centrar-me en una matèria.
- **US-11.** Com a estudiant, vull cercar per paraula clau al títol per tal de trobar una tasca.
- **US-12.** Com a estudiant, vull combinar els filtres per tal d'afinar els resultats.
- **US-13.** Com a estudiant, vull rebre un missatge quan una consulta no té coincidències o quan les opcions són incompatibles per tal d'entendre el resultat.

**Requisits SOPHIST**

| ID | Requisit |
| --- | --- |
| RF-26 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat de consultar el resum amb `list --summary`. |
| RF-27 | Quan l'estudiant executa `list --summary`, el sistema `tasks_app` ha de mostrar al resum el nombre total de tasques registrades. |
| RF-28 | Quan l'estudiant executa `list --summary`, el sistema `tasks_app` ha de mostrar al resum el nombre de tasques pendents. |
| RF-29 | Quan l'estudiant executa `list --summary`, el sistema `tasks_app` ha de mostrar al resum el nombre de tasques completades. |
| RF-30 | Quan l'estudiant executa `list --summary`, el sistema `tasks_app` ha de mostrar al resum el nombre de tasques pendents caducades segons els criteris del sprint 2. |
| RF-31 | Quan l'estudiant executa `list --summary`, el sistema `tasks_app` ha de mostrar al resum el nombre de tasques pendents urgents segons els criteris del sprint 2. |
| RF-32 | Quan s'executa `list --summary`, el sistema `tasks_app` ha d'excloure del resum les tasques completades dels recomptes de caducades i urgents. |
| RF-33 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat de filtrar per assignatura amb `list --subject ASSIGNATURA`. |
| RF-34 | Quan s'indica `--subject`, el sistema `tasks_app` ha d'aplicar una coincidència exacta d'assignatura sense distingir majúscules de minúscules. |
| RF-35 | El sistema `tasks_app` ha de donar a l'estudiant la possibilitat de cercar al títol amb `list --keyword PARAULA`. |
| RF-36 | Quan s'indica `--keyword`, el sistema `tasks_app` ha d'admetre coincidències parcials al títol sense distingir majúscules de minúscules. |
| RF-37 | Quan s'indiquen els dos filtres, el sistema `tasks_app` ha de mostrar només les tasques que compleixin totes dues condicions. |
| RF-38 | Quan l'estudiant combina `list --summary` amb `--subject`, `--keyword` o tots dos, el sistema `tasks_app` ha de mostrar únicament `Error: --summary no es pot combinar amb --subject ni --keyword.` |
| RF-39 | Quan cap tasca compleix els filtres indicats, el sistema `tasks_app` ha de mostrar `No s'han trobat tasques que compleixin els filtres.` |
| RF-40 | Quan es llisten resultats filtrats, el sistema `tasks_app` ha de mostrar-los amb el format i les etiquetes del llistat del sprint 2, sense capçalera. |
| RF-41 | Quan l'estudiant executa `list --summary`, el sistema `tasks_app` ha de mostrar el resum en el format indicat a continuació, amb els cinc recomptes a zero si el registre és buit. |
| RF-42 | Quan `data/tasks.json` ja existeix i l'estudiant executa una consulta vàlida amb `--summary`, `--subject`, `--keyword` o tots dos filtres, el sistema `tasks_app` ha de conservar intacte el fitxer. |
| RF-43 | Quan el registre és buit i s'executa `list` sense opcions, el sistema `tasks_app` ha de mostrar `Registre de tasques buit.` |

El resum segueix aquest format, amb cada `<n>` expressat com un enter.

```text
Resum de tasques:
- Total: <n>
- Pendents: <n>
- Completades: <n>
- Caducades: <n>
- Urgents: <n>
```

**Escenaris Gherkin**

| ID | Atès que | Quan | Aleshores | Requisits |
| --- | --- | --- | --- | --- |
| GS-23 | `TASKS_TODAY=2026-06-15`. Hi ha tres tasques pendents: una venç el `2026-06-14`, una el `2026-06-16` i una no té data límit. Hi ha una tasca completada amb data límit `2026-06-10`. | `list --summary` | El resum mostra 4 tasques en total, 3 pendents, 1 completada, 1 caducada i 1 urgent. | RF-26, RF-27, RF-28, RF-29, RF-30, RF-31, RF-32, RF-41, RF-42 |
| GS-24 | El registre és buit. | `list --summary` | El resum mostra els cinc recomptes a zero. | RF-26, RF-27, RF-28, RF-29, RF-30, RF-31, RF-41, RF-42 |
| GS-25 | `TASKS_TODAY=2026-06-15`. Hi ha tres tasques pendents amb data límit el `2026-06-15`, el `2026-06-21` i el `2026-06-22`, i una de completada amb data límit el `2026-06-16`. | `list --summary` | El resum mostra 4 tasques en total, 3 pendents, 1 completada, 0 caducades i 2 urgents. | RF-30, RF-31, RF-32 |
| GS-26 | `TASKS_TODAY=2026-06-15`. El fitxer conté una tasca pendent amb data límit `2026-06-16`. | `list --summary` | El resum mostra 1 tasca en total, 1 pendent, 0 completades, 0 caducades i 1 urgent. El fitxer queda intacte. | RF-42 |
| GS-27 | `TASKS_TODAY=2026-06-15`. Hi ha quatre tasques pendents: `Pràctica 1` (RS, ID 1, `2026-06-14`), `Pràctica 2` (rs, ID 2, `2026-06-20`), `Examen` (SO, ID 3) i `Pràctica 4` (RST, ID 4), aquestes dues últimes sense data límit. | `list --subject rs` | Es mostren només `[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-14 [CADUCADA]` i `[2] Pràctica 2 (rs) - estat: pendent - data límit: 2026-06-20 [URGENT]`, una per línia. | RF-33, RF-34, RF-40, RF-42 |
| GS-28 | El registre només conté una tasca de `SO`. | `list --subject RS` | Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-33, RF-39 |
| GS-29 | El registre és buit. | `list --subject RS` | Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-33, RF-39 |
| GS-30 | `TASKS_TODAY=2026-06-15`. Hi ha tres tasques pendents: `Pràctica de Xarxes` (RS, ID 1, `2026-06-16`), `Xarxa avançada` (SO, ID 2, `2026-06-30`) i `Examen` (RS, ID 3, sense data límit). | `list --keyword xar` | Es mostren només `[1] Pràctica de Xarxes (RS) - estat: pendent - data límit: 2026-06-16 [URGENT]` i `[2] Xarxa avançada (SO) - estat: pendent - data límit: 2026-06-30`, una per línia. | RF-35, RF-36, RF-40, RF-42 |
| GS-31 | El registre només conté `Pràctica 1`. | `list --keyword examen` | Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-35, RF-39 |
| GS-32 | El registre és buit. | `list --keyword pràctica` | Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-35, RF-39 |
| GS-33 | La referència és `2026-06-15` i hi ha quatre tasques pendents.<br>`1` Pràctica 1 (RS), venç el `2026-06-14`.<br>`2` Pràctica 2 (RS), venç el `2026-06-20`.<br>`3` Pràctica 3 (SO) i `4` Examen (RS), sense data límit. | `list --subject rs --keyword pràctica`<br>Es repeteix amb `list --keyword pràctica --subject rs`. | Les dues comandes mostren només aquestes dues línies, en aquest ordre.<br>`[1] Pràctica 1 (RS) - estat: pendent - data límit: 2026-06-14 [CADUCADA]`<br>`[2] Pràctica 2 (RS) - estat: pendent - data límit: 2026-06-20 [URGENT]` | RF-34, RF-36, RF-37, RF-40, RF-42 |
| GS-34 | Hi ha dues tasques pendents sense data límit, `1` Pràctica 1 (RS) i `2` Examen (SO). | `list --subject so --keyword pràctica` | Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-37, RF-39 |
| GS-35 | El registre conté `Pràctica 1` (RS) o el fitxer encara no existeix. | `list --summary --subject RS` | Només es mostra `Error: --summary no es pot combinar amb --subject ni --keyword.` Si el fitxer no existeix, no es crea. | RF-38 |
| GS-36 | El registre conté `Pràctica 1` (RS) o el fitxer encara no existeix. | `list --summary --keyword pràctica` | Només es mostra `Error: --summary no es pot combinar amb --subject ni --keyword.` Si el fitxer no existeix, no es crea. | RF-38 |
| GS-37 | El registre conté `Pràctica 1` (RS) o el fitxer encara no existeix. | `list --summary --subject RS --keyword pràctica` | Només es mostra `Error: --summary no es pot combinar amb --subject ni --keyword.` Si el fitxer no existeix, no es crea. | RF-38 |
| GS-38 | `TASKS_TODAY=2026-06-15`. Hi ha tres tasques de RS: una de pendent amb data límit `2026-06-14`, una de completada amb data límit `2026-06-10` i una de pendent sense data. | `list --subject rs` | Les tres línies segueixen el format del sprint 2, sense capçalera. `[CADUCADA]` és l'única etiqueta i apareix a la primera línia. | RF-40 |
| GS-39 | El registre conté `Pràctica 1` (RS, ID 1, estat `pendent`) sense data límit. | `list --subject rs --keyword pràctica` | Es mostra `[1] Pràctica 1 (RS) - estat: pendent` i el fitxer queda intacte. | RF-37, RF-40, RF-42 |
| GS-40 | `data/tasks.json` encara no existeix. | `list --summary` | Es crea el fitxer amb `[]`. El resum mostra els cinc recomptes a zero. | RF-02, RF-26, RF-41 |
| GS-41 | `data/tasks.json` encara no existeix. | `list --subject RS` | Es crea el fitxer amb `[]`. Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-02, RF-33, RF-39 |
| GS-42 | `data/tasks.json` encara no existeix. | `list --keyword pràctica` | Es crea el fitxer amb `[]`. Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-02, RF-35, RF-39 |
| GS-43 | `data/tasks.json` encara no existeix. | `list --subject RS --keyword pràctica` | Es crea el fitxer amb `[]`. Es mostra `No s'han trobat tasques que compleixin els filtres.` | RF-02, RF-37, RF-39 |

## 4. Validació de la línia de comandes

| ID | Requisit |
| --- | --- |
| RF-44 | Quan l'estudiant indica a `edit --status` un valor diferent de `pendent` o `completada`, el sistema `tasks_app` ha de mostrar `Error: estat no vàlid. Valors permesos: pendent, completada.` |
| RF-45 | Quan `edit` rep un estat no vàlid, el sistema `tasks_app` ha de deixar intacte `data/tasks.json`. |
| RF-46 | Quan una comanda conté una opció llarga abreujada, el sistema `tasks_app` ha de rebutjar-la amb un error a la sortida d'errors i codi de sortida `2` abans d'accedir al registre. |

**Escenaris Gherkin**

| ID | Atès que | Quan | Aleshores | Requisits |
| --- | --- | --- | --- | --- |
| GS-44 | El registre conté `Pràctica 1` (RS, ID 1) amb estat `pendent`. | `edit --id 1 --status en_curs` | Es mostra `Error: estat no vàlid. Valors permesos: pendent, completada.` i el fitxer queda intacte. | RF-44, RF-45 |
| GS-45 | El registre conté `Pràctica 1` (RS, ID 1) amb estat `pendent`. | S'executa, per separat, `--hel`, `add --tit "Pràctica 2" --subject RS`, `edit --id 1 --stat completada`, `complete --i 1`, `list --sum --subject RS` o `list --summary --subject RS --key xar`. | Cada comanda acaba amb codi `2` i un error a `stderr`. La sortida estàndard és buida i el fitxer queda intacte. | RF-46 |
