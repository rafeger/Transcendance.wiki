

    dans backend : npx tsc --noEmit -> le typescript compile
    dans backend: npx vitest run src/questions -> lance un test de bon fonctionnement avec des donnees factices (tout doit etre au vert)
    make dev puis make logs-dev ->. le backend tourne
    SQL pour verifier que les requetes fonctionnent bien :
    make
    docker compose -f compose.yml -p transcendance_prod sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
    BEGIN;
    \set ON_ERROR_ROLLBACK interactive

#inserer des donnees test dans Game
INSERT INTO "Game" ("title","categoryId", "mode" ) VALUES ('test1', 1, 'SOLO'), ('test2', 9, 'SOLO');

#verifier le gameId donne dans la table Game - choisir le ${gameId} pour la commande suivante
SELECT * FROM "Game";

#tester le remplissage de la table GameQuestion
INSERT INTO "GameQuestion" ("gameId", "questionId", "position") SELECT "Game"."id", "Question"."id",
ROW_NUMBER()OVER(ORDER BY random()) - 1 AS position
FROM "Question" INNER JOIN "Game" USING ("difficulty", "categoryId")
WHERE "Game"."id" = ${gameId}
ORDER BY position
LIMIT 5;

#tester l'extraction des donnees qui servira a la creation du tableau d'objets qui est retourne au module appelant pickQuestion
SELECT "GameQuestion"."position" AS position, "Category"."name" AS "categoryName", "Question"."id" AS "qId", "Question"."text" AS question, "Question"."difficulty",
"Question"."type", "Answer"."id" AS "aId", "Answer"."text" AS answer, "Answer"."isCorrect" FROM "GameQuestion"
INNER JOIN "Question" ON "GameQuestion"."questionId" = "Question"."id"
INNER JOIN "Category" ON "Question"."categoryId" = "Category"."id"
INNER JOIN "Answer" ON "Answer"."questionId" = "Question"."id"
WHERE "gameId" = ${gameId}
ORDER BY position, md5("GameQuestion"."gameId"::text || '-' || "Answer"."id"::text);