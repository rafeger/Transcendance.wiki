Ce qui change
Backend

Nouveau module users :
POST /api/users/me/avatar (multipart, champ avatar) envoie ou remplace l'avatar ;
DELETE /api/users/me/avatar revient à l'avatar par défaut.
Validation côté serveur :
2 Mo maximum (413 au-delà) ;
type détecté sur les octets du fichier, PNG, JPEG ou WebP uniquement (400 sinon) ; le nom et le type annoncés par le client sont ignorés ;
nom de fichier aléatoire (UUID), et 10 envois par minute maximum.
Stockage dans uploads/avatars :
l'URL est rangée dans User.avatarUrl, la colonne ajoutée par la https://github.com/rafeger/Transcendance/pull/75, donc pas de nouvelle migration ;
null veut dire « avatar par défaut » ;
l'ancien fichier est supprimé à chaque remplacement.
Fichiers servis sur /api/avatars/* :
cache d'un an pour les envois (l'URL change à chaque envoi) ;
en-têtes nosniff et CSP sandbox ;
avatar par défaut : backend/assets/avatars/default.svg.
GET /api/auth/me renvoie avatarUrl, jamais null.
Infra

Volume avatars dans compose.yml et dev/compose.yml : les avatars survivent aux redémarrages.
Dockerfile de prod : copie de assets/, et dossier uploads/ qui appartient à node.
Nginx : client_max_body_size 3m sur /api/ (1 Mo par défaut).
Front

apiFetch gère les FormData et remonte le message d'erreur de l'API (ApiError).
Nouveau composant AvatarUploader :
vérifie le type (PNG, JPEG, WebP) et la taille avant l'envoi ;
recadre la photo en carré de 256 × 256 et la réencode en WebP dans le navigateur, ce qui supprime les métadonnées EXIF (dont la position GPS) ;
affiche un aperçu avec « Enregistrer » et « Annuler » : rien n'est envoyé avant la confirmation ;
bouton « Retirer » pour revenir à l'avatar par défaut.
Page Profil branchée sur l'AuthContext : ajout de updateUser() dans le contexte, et de avatarUrl dans le type User.
À savoir pour la relecture

@ankim21 : on utilise ta colonne avatarUrl, avec des valeurs /api/avatars/<fichier>, et null pour l'avatar par défaut.
@lzannis : dans AuthContextValue.tsx, checkAuth() n'appelle setUser que si le socket n'est pas encore connecté. Une fois connecté, user n'est donc plus mis à jour, et au login le résultat dépend de qui répond en premier. Je n'y ai pas touché ici, car ce n'est pas le périmètre de cette PR. C'est pour ça que j'ai ajouté updateUser().
Le front accepte une photo de 10 Mo maximum, parce qu'il la recadre et la réduit à 256 × 256 avant l'envoi. Le fichier réellement envoyé fait quelques Ko, et la limite de 2 Mo de l'API s'applique à lui.
La réponse de register ne change pas : elle ne contient pas avatarUrl.