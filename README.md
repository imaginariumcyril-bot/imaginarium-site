# L'imaginarium du Docteur Noirpeste

Site de la salle de jeux de rôle : planning, scénarios, comptes joueurs, réservations et espace MJ.

- Page unique `index.html` (HTML, CSS et JavaScript), servie telle quelle par Vercel.
- Données et comptes : Supabase (projet `imaginarium-noirpeste`).
- Chaque envoi sur la branche `main` met le site à jour automatiquement.

## Ligue Magic (MTG)

- Page `mtg.html` (bouton « MTG » en bas de la page principale), mêmes comptes que le site.
- Tables Supabase `mtg_*` (migration `mtg_league`) : les MJ administrent la ligue et nomment les arbitres ; un joueur ne modifie que son propre deck, dans la limite de la date limite et des changements accordés (contrôlé par la base).
- `mtg/cards.json` (légalités, identité couleur, Game Changers, noms FR) et `mtg/details.json` (coût, type, textes EN/FR, identifiants d'images Scryfall) sont générés depuis l'export Scryfall « All Cards ». À régénérer après chaque annonce de bans, rotation ou nouvelle extension.
