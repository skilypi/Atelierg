# Atelier Grav’style 3D – installation Cloudflare

Cette version autonome conserve le catalogue, les exemples illustratifs, le formulaire de devis, le panier et l’espace administrateur de l’atelier. Elle utilise une base D1, y compris pour les fichiers joints, sans abonnement R2. Elle ne contient pas de mot de passe, ni de données clients de l'ancien site.

## Installer depuis un iPhone

1. Télécharger l'archive dans Fichiers et toucher le .zip pour le décompresser.
2. Sur github.com/new, créer un dépôt privé nommé `atelier-gravstyle-3d`. Ajouter un README si nécessaire pour initialiser le dépôt.
3. Dans le dépôt : Add file > Upload files. Sélectionner **les fichiers extraits** worker.js, wrangler.json, package.json et README.md (pas le ZIP), puis Commit changes.
4. Retourner à Cloudflare > Workers & Pages > Create application > Connect GitHub. Autoriser Cloudflare à accéder uniquement à ce nouveau dépôt. Sélectionner le dépôt.
5. Conserver le nom du Worker `atelier-gravstyle-3d`, la commande Deploy `npx wrangler deploy`, et laisser Build command vide. Cloudflare/Wrangler peut créer la base D1 à la publication. Si la création automatique est refusée, ajouter une base D1 nommée `atelier-gravstyle-3d` et la liaison `DB`, ou indiquer son database_id dans wrangler.json.
6. Sélectionner l'offre gratuite, puis Deploy. L'adresse *.workers.dev sera indiquée par Cloudflare.
7. Dans le Worker > Settings > Variables and Secrets > Add, ajouter un secret **ADMIN_PASSWORD**. Choisir un mot de passe unique et robuste, au minimum 12 caractères (de préférence 20 ou plus), sans espaces au début ou à la fin. Ne jamais le mettre dans GitHub, le code, ou le partager dans une conversation. Re-déployer si l'interface le demande.
8. Ouvrir l'adresse fournie par Cloudflare. Pour gérer la boutique, ajouter /admin à l'adresse et se connecter avec le mot de passe.

## À vérifier avant ouverture commerciale

- Envoyer un devis d’essai, le retrouver dans /admin, puis le supprimer.
- Remplacer les exemples et illustrations synthétiques par les vraies créations.
- Renseigner tarifs, identité commerciale et mentions légales nécessaires. La commande reste une demande de devis, sans paiement en ligne.
- La base D1 est initialisée à la première utilisation. La version impose un plafond de 300 Mio pour les pièces jointes et photos ; Cloudflare impose également ses propres quotas gratuits. Les fichiers sont limités à 10 Mo chacun. Sur Workers Free, les limites CPU peuvent affecter les fichiers volumineux.
- Le fichier worker.js est un export autonome intégrant le front-end et les illustrations, conçu pour faciliter le transfert. Le projet de développement original reste distinct.

## Déploiement sur ordinateur (alternative)

Avec Node.js et npm installés : `npm install`, `npx wrangler login`, puis `npm run deploy`. Ajouter le secret depuis Cloudflare comme indiqué ci-dessus.
