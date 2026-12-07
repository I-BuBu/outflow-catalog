# Tâche automatique hebdomadaire : catalogue Outflow

Ce texte est la consigne donnée à l'agent Claude planifié (chaque lundi matin).
Le dépôt GitHub contient `catalog.json` ; l'app le lit via
`https://raw.githubusercontent.com/I-BuBu/outflow-catalog/main/catalog.json`.

## Consigne

Tu mets à jour `catalog.json` à la racine de ce dépôt. C'est le catalogue de
l'app Outflow (France) : prix des abonnements courants, hausses de prix
annoncées et corrections des guides de résiliation.

1. Lis `catalog.json`.
2. Pour chaque service de `groups[].services[]`, vérifie le prix mensuel actuel
   en France sur le site officiel (offre la plus courante, celle déjà notée).
   - Change `price` seulement si une source officielle ou un grand média le
     confirme. En cas de doute, ne change rien.
3. Cherche les hausses de prix annoncées en France pour ces services (actualités
   des 30 derniers jours). Pour chacune, ajoute dans `priceChanges` :
   `{"name", "aliases": [], "from", "to", "date": "AAAA-MM-JJ" (date d'entrée en
   vigueur), "note": "source courte"}`. Ne crée pas de doublon.
   Retire les entrées dont la date est passée depuis plus de 90 jours.
4. Si la façon de résilier un service a changé (page, étapes, adresse postale),
   ajoute ou corrige l'entrée dans `guides` (clé = `key` du service).
5. Mets `updated` à la date du jour. Garde un JSON valide, même structure,
   indentation de 2 espaces.
6. S'il y a eu au moins un changement, fais un commit sur `main` :
   « Catalogue : mise à jour du AAAA-MM-JJ » avec la liste des changements dans
   le message. Sinon, ne fais rien.

Ne jamais inventer un prix. Aucune donnée personnelle dans ce dépôt.
