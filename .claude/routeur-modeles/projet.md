# Profil projet — Mes comptes (appli)

Appli web installable sur iPhone de suivi des comptes bancaires perso et pro (CLC DIAG) : soldes, dépenses, abonnements, conseils d'économies. Données dans vault.json chiffré (AES-256-GCM, clé dérivée du code d'accès), fabriqué par le dépôt privé mes-comptes-sync.

## Stack
- HTML/CSS/JavaScript sans framework (index.html monofichier)
- PWA (manifest)
- GitHub Pages (dépôt public)
- chiffrement côté navigateur WebCrypto AES-256-GCM

## Contraintes
- Dépôt public : jamais de donnée bancaire, IBAN, numéro de compte, code ou clé en clair
- Le format de vault.json est produit par build_vault.py dans mes-comptes-sync : tout changement de format se fait des deux côtés
- Doit fonctionner dans Safari iOS en mode application
- Livrer vite, sans vérifications superflues

## Criticité : elevee

## Zones sensibles (routeur : au moins Opus 5.5 · high)
`vault.json`, `meta.json` ; mots-clés : chiffrement, dechiffr, vault, code d'acces, aes, pbkdf2, iban, numero de compte, donnees bancaires
