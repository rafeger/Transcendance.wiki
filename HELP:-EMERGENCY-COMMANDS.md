### PODMAN DOWN

If you get this error message when you make:
```
failed to connect to the docker API at unix:///run/user/44517609/podman/podman.sock; check if the path is correct and if the daemon is running: dial unix /run/user/44517609/podman/podman.sock: connect: no such file or directory
Error: executing /usr/libexec/docker/cli-plugins/docker-compose -f dev/compose.yml -p transcendance_dev up -d --build: exit status 1
make: *** [Makefile:25: dev] Error 1
```

Do this:

systemctl --user start podman.socket

### UPDATE SCHEMA PRISMA

1. modifier et appliquer
- modifier backend/prisma/schema.prisma
- **make dev** pour lancer les conteneurs;
- **make dev-prisma name=nom_explicite_de_la_migration**;
=> un nouveau repertoire est cree dans backend/prisma/migrations/

2. verifier que la migration est effective:
- **docker compose -f dev/compose.yml -p transcendance_dev exec backend npx prisma migrate status

3. commiter:
- le fichier schema.prisma
- la migration

!!!!!!precautions:
- annoncer sur discord toute modification du  schema = eviter que deux personnes modifient en meme temps
- partir d'un MAIN A JOUR avant de lancer make dev-prisma
- ne pas modifier ni supprimer une migration du MAIN
- migration.sql = table des migrations, verifier qu'il n'y a pas de pertes de donnees


### Acceder à Postgres
```
docker compose -f dev/compose.yml -p transcendance_dev exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```
\l : liste databases

\d : liste tables


### Commande pour tester si la PR est mergeable 

=> git merge-tree --write-tree --name-only origin/main <branche>

Doit renvoyer un hash:
49f0e088d399adbf3a949234cbb4fce75907d7a2

sinon message d'erreur.