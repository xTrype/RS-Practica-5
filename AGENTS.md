# AGENTS.md — Directives per a OpenCode

## Entorn del projecte

- Treballa amb OpenCode dins del contenidor de desenvolupament Docker del projecte, amb Python 3.11.
- `tasks_app` és una aplicació de línia d'ordres amb `argparse` que desa el registre a `data/tasks.json`.
- Consulta [SPECIFICATIONS.md](./SPECIFICATIONS.md) per al comportament esperat i [TASKS.md](./TASKS.md) per al pla de treball.

## Comandes de desenvolupament

Executa les comandes des de l'arrel del repositori.

- Mostrar l'ajuda amb `python3 src/tasks_app.py --help`.
- Consultar el registre amb `python3 src/tasks_app.py list`.
- Executar totes les proves amb `python3 -m pytest test`.
- Executar el fitxer de proves d'integració amb `python3 -m pytest test/test_tasks_app.py`.

## Flux de treball

1. Llegeix `TASKS.md` i selecciona la primera tasca pendent `[ ]` amb les dependències completades. Si totes estan completades, comunica-ho i atura't.
2. Marca la tasca com a `[/]` abans de començar.
3. Implementa una sola tasca per torn. Limita els canvis al seu abast.
4. Verifica els requisits RF i els escenaris GS vinculats a la tasca amb les proves corresponents. Si alguna prova falla, mantén l'estat `[/]` fins que la tasca quedi verificada.
5. Marca la tasca amb `[x]` quan estigui completada i verificada. Vincula el commit a l'identificador de la tasca.
6. Resumeix el canvi i les proves executades. Atura't i demana confirmació abans de passar a la tasca següent.

## Convencions i proves

- Segueix PEP 8 i mantén el català i les convencions dels noms existents al codi i als comentaris.
- Aïlla les proves que fan servir `data/tasks.json` amb `tmp_path`. El registre original queda fora de l'entorn de prova.
- Fixa la data de referència amb `TASKS_TODAY` en format `YYYY-MM-DD` quan l'escenari depengui dels venciments.
- Per a `GS-22`, executa la prova amb `TASKS_TODAY` sense definir per verificar l'ús de la data del sistema.

## Límits de desenvolupament

- Instal·la biblioteques externes només amb autorització.
- Limita els canvis de configuració als directoris `src/` i `test/` i a l'abast de la tasca.
