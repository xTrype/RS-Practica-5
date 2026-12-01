# TASKS.md — Tasks_app

Pla de treball i seguiment dels tres sprints. Les referències RF i GS corresponen als requisits i escenaris de [SPECIFICATIONS.md](./SPECIFICATIONS.md).

**Estats de la llista.** `[ ]` pendent · `[/]` en curs · `[x]` completada i verificada.

## Sprint 1 · Creació i llistat

Disposar d'una CLI que permeti afegir tasques i consultar el registre JSON.

- [x] **1.1 · Estructura inicial.** Crear els directoris `src/`, `test/` i `data/`, amb `data/tasks.json` inicialitzat a `[]`.
  - **Dependències** cap · **Traçabilitat** RF-01–RF-02 · GS-01–GS-02.
- [x] **1.2 · Model de tasca.** Implementar `Task` a `src/models.py` amb els camps del model i la conversió a JSON.
  - **Dependències** 1.1 · **Traçabilitat** RF-01, RF-03–RF-04.
- [x] **1.3 · Alta i llistat.** Implementar `add` i `list` a `src/tasks_app.py` sobre el registre local.
  - **Dependències** 1.2 · **Traçabilitat** RF-01–RF-04 · GS-01–GS-03.
- [x] **1.4 · Proves d'integració.** Afegir a `test/test_tasks_app.py` els casos d'alta, registre buit i llistat amb tasques.
  - **Dependències** 1.3 · **Traçabilitat** RF-01–RF-04 · GS-01–GS-03.
- [x] **1.5 · Validació del sprint.** Executar `python3 -m pytest test` per validar el flux inicial amb OpenCode.
  - **Dependències** 1.4 · **Traçabilitat** RF-01–RF-04 · GS-01–GS-03.

## Sprint 2 · Data límit, edició i priorització

Gestionar terminis i estats de les tasques, mantenint la compatibilitat amb el registre inicial.

- [x] **2.1 · Model amb data límit.** Afegir el camp opcional `data_límit` a `Task` i al registre JSON, amb lectura dels registres del sprint 1.
  - **Dependències** 1.5 · **Traçabilitat** RF-05, RF-08–RF-09 · GS-04–GS-05.
- [x] **2.2 · Alta amb data límit.** Afegir i validar `--due YYYY-MM-DD` a `add` abans de desar la tasca.
  - **Dependències** 2.1 · **Traçabilitat** RF-06–RF-07, RF-10–RF-11 · GS-04, GS-06–GS-07.
- [x] **2.3 · Edició per identificador.** Implementar `edit --id ID` amb edició parcial i validació de la data i de l'identificador.
  - **Dependències** 2.2 · **Traçabilitat** RF-10–RF-15, RF-18–RF-19 · GS-08–GS-10, GS-20.
- [x] **2.4 · Finalització per identificador.** Implementar `complete --id ID` per marcar la tasca com a `completada`.
  - **Dependències** 2.1 · **Traçabilitat** RF-16–RF-19 · GS-11–GS-12.
- [x] **2.5 · Etiquetes al llistat.** Mostrar `[CADUCADA]` i `[URGENT]` a `list` segons la data de referència `TASKS_TODAY` o la del sistema.
  - **Dependències** 2.2, 2.4 · **Traçabilitat** RF-20–RF-25 · GS-13–GS-19, GS-21–GS-22.
- [x] **2.6 · Proves d'integració.** Afegir els casos del sprint amb registres JSON aïllats i una data de referència controlada quan calgui.
  - **Dependències** 2.3, 2.5 · **Traçabilitat** RF-05–RF-25 · GS-04–GS-22.
- [x] **2.7 · Validació i regressió.** Executar `python3 -m pytest test` per validar els dos primers sprints.
  - **Dependències** 2.6 · **Traçabilitat** RF-01–RF-25 · GS-01–GS-22.

## Sprint 3 · Resum, filtratge i cerca

Ampliar les consultes del registre amb el resum, el filtre per assignatura i la cerca al títol.

- [x] **3.1 · Resum estadístic.** Implementar `list --summary` amb els cinc recomptes del registre i el rebuig de les combinacions amb filtres.
  - **Dependències** 2.7 · **Traçabilitat** RF-02, RF-26–RF-32, RF-38, RF-41–RF-42 · GS-23–GS-26, GS-35–GS-37, GS-40.
- [x] **3.2 · Filtre per assignatura.** Afegir `list --subject ASSIGNATURA` amb coincidència exacta i el format de llistat del sprint 2.
  - **Dependències** 2.7 · **Traçabilitat** RF-02, RF-33–RF-34, RF-39–RF-40, RF-42 · GS-27–GS-29, GS-38–GS-39, GS-41.
- [x] **3.3 · Cerca al títol.** Afegir `list --keyword PARAULA` amb coincidència parcial, amb opció de combinar-la amb `--subject`.
  - **Dependències** 3.2 · **Traçabilitat** RF-02, RF-35–RF-37, RF-39–RF-40, RF-42 · GS-30–GS-34, GS-38–GS-39, GS-42–GS-43.
- [x] **3.4 · Proves d'integració.** Afegir els casos de resum, filtres i combinacions amb registres JSON aïllats.
  - **Dependències** 3.1, 3.3 · **Traçabilitat** RF-02, RF-26–RF-43 · GS-02, GS-23–GS-43.
- [x] **3.5 · Validació i regressió.** Executar `python3 -m pytest test -v` per validar els tres sprints.
  - **Dependències** 3.4 · **Traçabilitat** RF-01–RF-43 · GS-01–GS-43.
- [x] **3.6 · Revisió final de la CLI.** Documentar i provar els estats no vàlids, rebutjar les opcions llargues abreujades i validar el conjunt de proves al contenidor.
  - **Dependències** 3.5 · **Traçabilitat** RF-44–RF-46 · GS-44–GS-45.
