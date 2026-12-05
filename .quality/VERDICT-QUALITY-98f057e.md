# Verdict Quality — QX-44 README d'organisation GitHub (xsi-hq/.github)

- content_sha: 98f057e2189091ba7073de7182334841a065fea6
- ticket: QX-44 (profile/README.md généré depuis catalog.yaml ; github_url des Actors publics)
- verdict: PASS
- score: 90/90 (performance et coût hors champ)

Revue : Quality, 05/12/2026 vers 09:16 (Europe/Brussels). Preuves brutes : preuves-quality/ (SHA256SUMS). Clone jetable : /tmp/qx44-github-org-2133742. Les checkouts existants n'ont pas été déplacés (`wt-github-org-profile` = `98f057e` sur `dev/org-profile-readme` à mon arrivée, non modifié ; `wt-site-about-marque` = `69f10f5` ; `site-xsi-agent-tools` = `dbec441`). 0 $ Apify. Pas de quality_gate dans ce dépôt : le champ content_sha du verdict est le SHA du commit jugé. Ce PASS n'autorise ni merge ni publication.

## Objet
- Branche `dev/org-profile-readme`, tip `98f057e2189091ba7073de7182334841a065fea6` (ls-remote conforme, 00).
- Parent `c0578367ca007c6dc3f31b195bbf2442125a2bb7` = `origin/main` (inchangé, 00).
- Auteur : `xsi <bilal@xsi-ai.com>` (conforme), 05/12/2026 09:07:37 +0100.
- Diff `c0578367..98f057e` : exactement 1 fichier, `profile/README.md`, +18/−15 (04, 05, 06).

## Contrôles
1. Identité (ls-remote branche et main, parent = origin/main, auteur, un seul fichier) : conforme (00, 04, 05, 18). OK
2. Régénération depuis `catalog.yaml` (`scripts/vitrines/gen_vitrines.py`, fonction `github()`, `XSI_VITRINES_OUT` temporaire) : identique à l'octet au README commité, sha256 `b7bbf9ede2d35a28afdabe29d42aa0a0b256764591e0eaf36598bb761f15003c` (12). OK
3. Titres : les 4 titres du README = `titre` du catalogue = `title` de l'API Store publique `GET https://api.apify.com/v2/store?username=xsi` (35, 03, 20). Les 4 titres sont aussi présents dans le HTML des fiches Store (34). OK
4. Prix : chaque `prix_depart` du catalogue est repris tel quel dans le README. Tarif Free de l'événement primaire Store × 1 000 : $3, $8, $1, $4 — conforme (35, 03). Les descriptions Store (API ou page HTML) portent ces montants Free (variante GATC : « From $1 / 1,000 ads »). OK
5. Liens (7 URL) : tous HTTP 200, 0 redirection (31). Lien Code unique vers `https://github.com/xsi-hq/google-ads-transparency-mcp`, dépôt public réel, `visibility=public` (09, 11). `ad-signals-clay`, `ai-visibility-tracker`, `agent-readiness-audit` : pas de lien Code ; les dépôts `xsi-hq/<nom_technique>` (et `xsi-hq/google-ads-transparency`) répondent 404 (09). Les dépôts publics non-Actor (`.github`, `xsi-agent-tools`) et les dépôts privés ne sont pas cités (10). OK
6. `github_url` du catalogue (box seulement) : sha256 `c6d45f994b1115f71819031f942b9f13409037c0cee1e31cce1454c42d6e7fd4` (conforme, 01). Champ ajouté uniquement sur les 4 Actors publics ; `liens.github` identique (vide / URL GATC) ; marque et autres champs inchangés par rapport à `catalog.avant-github-url-2026-12-05.yaml` (20). OK
7. 0 adresse privée, 0 e-mail perso (seul `contact@xsi-ai.com`), 0 « compte personnel (retiré) », 0 image/logo, 0 token (32). Chiffres du README (tarifs Free, score 0-100) retrouvés sur les fiches Store (34, 03). OK
8. Rendu Markdown GFM (API GitHub) : 1 `h1` « XSI-Ai », 3 `h2`, 2 tables (6 lignes), 8 liens, 0 `img`, 0 `href` vide ; e-mail autolié en `mailto:` (33). OK
9. `XSI_LIVE=1 pytest scripts/tests/test_vitrines.py` : 33 passed en 3,80 s (13). `claim_guard` sur les 3 vitrines générées : 0 violation ; idem sur le README commité (14). OK
10. Preuves d'Opérations `preuves/SHA256SUMS.txt` : sha256 `33ceb7f11b389b84f77c85cfaba0e72f6598b37bb657a761bd31fabd2a6585a9` (conforme). `sha256sum -c` depuis `preuves/` : 24/24 OK (03).

## Limites déjà classées (hors périmètre, non cassées)
- `gitRepoUrl` / `isSourceCodeHidden` des fiches Store (non modifié, non exigé).
- Nom de l'organisation GitHub toujours « XSI » sur la page org (08).
- README du profil Apify (hors revue).
- Merge vers `main` : la page org live sert encore le README parent.

## Observation non bloquante
Le badge prix de la fiche Store affiche le palier volume le plus bas (ex. « from $2.00 / 1,000 domains checked »), alors que `prix_depart` (donc le README) écrit « from $3 per 1,000 domains » pour le tarif Free. Les montants Free et les titres API sont exacts (35).

## Portée du verdict
PASS, 90/90, valable uniquement pour le commit `98f057e2189091ba7073de7182334841a065fea6`. Ce verdict n'autorise ni merge ni publication. Toute modification de `profile/README.md` ou du catalogue invalide ce PASS.


Annotation Quality, 05/12/2026 (Europe/Brussels). Empreinte d'origine du fichier (sha256) : `f215f77d02f5149e65b70b97beed9e382fa51baadb0ca8a066d79c65019fbc6e`. Motif : décision Opérations 05/12, compte personnel retiré. Jugement inchangé.
