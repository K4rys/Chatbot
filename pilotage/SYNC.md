# Mise à jour quotidienne depuis le Drive (MS PROJETS et projets en association)

Procédure suivie chaque matin par la tâche planifiée. Elle met à jour l'application publiée
(https://claude.ai/artifact/69EmpwzayNY4brvvTvY8h6) à partir du Drive, sans rien écrire dans le Drive
ni dans ce dépôt. **Les données des opérations ne sont jamais commitées.**

## Sources
- Drive partagé **MS PROJETS** (`0ALbD98QhthRIUk9PVA`), dossier **02 - Projets MdB** (`1u56SgHPNJDvcbgt7yXCUy1UtuCllk-2i`).
- Étapes (un dossier par étape, un sous-dossier par opération) :

| Étape | ID dossier |
|---|---|
| 02 - OFFRE ENVOYEE | `1_C3X4ymrqfOdBChAuMiO-dKSoQqnMpN5` |
| 02B - OFFRE ACCEPTEE | `1GbjvdkFFEkDe-cfr_R5rchETtT3HrnF2` |
| 03 - PV SIGNEE | `1ILzsuekNkWcwF2b2aOmb9sgE6p8X0zzY` |
| 04 - AAE SIGNEE | `1BiwN9bhKvbas04CIt1iyJ2fv4SKu5ndW` |
| 05 - ACHEVES | `1Z5oAZVo1-MJimJSnzirzHty3CC-wPb1l` |
| 06 - OUT | `1cYFvtLPdw63LETeOd0Fk9nSipBQ-gPtc` |

- Journal d'opération : fichier `_HISTORIQUE_*.xlsx` dans le sous-dossier « Y - Correspondance & Historique »
  de chaque opération (mis à jour chaque nuit vers 5 h, heure de Paris).

## Projets en association (depuis le 24/12/2026)
Les opérations et activités en association portent un champ `groupe` (absent = MS PROJETS), qui alimente
le filtre « Périmètre » de l'application. Ne jamais retirer ni modifier ce champ.

Le `groupe` porte le nom du Drive (« Collab ECO », « Collab ADI », « Collab JBA », « Collab WIIM », « FMDB ») ; c'est
l'en-tête affiché dans l'application.

**Collab ECO** — Drive « Collab ECO - SGO » (`0ADMAwPUXG0yiUk9PVA`), `groupe` = `Collab ECO`,
`drive` = `Collab ECO - SGO`. Mêmes règles que MS PROJETS (création à partir de 02) :

| Étape | ID dossier |
|---|---|
| 02 - OFFRE ENVOYEE | `13jmZhNyfX93X2Y5UQVSXV0Ry2TVOtkdX` |
| 02B - OFFRE ACCEPTEE | `1bNxMaCZWRpXCRQEBVoI6Hbnx8b4OYVVk` |
| 03 - PV SIGNEE | `1clGYbGrF9iajRZmUHCLypLiVo_dz-6Tx` |
| 04 - AAE SIGNEE | `1RsQzjn5_nLV2Uw9LtRMuc_nv_1a19nCC` |
| 05 - ACHEVES | `1zSs1tgPbr_eETw-jmIacFfRccxKlimXv` |
| 06 - OUT | `1HX2n86zS8lbnmnK14qK62NgHZPsMopC2` |

**Sous-dossiers par année** (règle valable pour tous les Drives) : quand un dossier d'étape, surtout 05 ou 06, contient
des sous-dossiers nommés par une année (« 2025 », « 2026 »…), lister aussi leur contenu : les opérations sont dedans,
pas au premier niveau. Collab ECO / 06 - OUT est rangé ainsi (2025 : `1UJBIgnrPrZgUPkKkidxsB6zhPKndSru9`,
2026 : `1TfmIWK3UsIXFTuYLAU-th2qb0zPybn_z`). Mettre dans `pipeline.json` l'étape du dossier parent (06 - OUT).

**Collab JBA**, **Collab Cyril**, **Collab FTR** — même organisation et mêmes règles que Collab ECO
(`groupe` = `Collab JBA` / `Collab Cyril` / `Collab FTR`, `drive` = nom du Drive). Au 24/12/2026, Cyril et FTR n'ont
aucune opération ; dès qu'un dossier apparaît en 02 à 04, l'opération est créée.

| Étape | Collab JBA SGO (`0APgBREtWBKivUk9PVA`) | Collab Cyril - SGO (`0AFDvXQr1VjTGUk9PVA`) | Collab FTR - SGO (`0ALbTGJ3zqoWxUk9PVA`) |
|---|---|---|---|
| 02 | `1Nlc0L8gxoTaReGSfjlN2AVNcXt2rAq2U` | `1jzL3eQhMr6JKYiq5sGeqfU3qCeVU7cJS` | `1maITcErFUwK5EdPYBPsoG62briktWzLT` |
| 02B | `1zo0SdMghC3gUBKqIyaBswX9zJbA8qpQ8` | `15dy77hpxh4mjdDblPN25SdcOQVcBxzcU` | `1bPVGyKoKzZY-qaVoU8vZDztMFa1VBkGn` |
| 03 | `1DEISe0GOwkINtCGJJd34RrNpXCQz4-6J` | `1fYdjhxUlY3Obgizkp7zRQHvhC5FmxBfX` | `15PZSXepMNIkIRpEq6I4_a07G9Z7B8dCq` |
| 04 | `1GQ_-D8vB_Wt75CfqcKX9kXpVv-xSfvxI` | `1SjIX-b0q43sHGnOL5zpV2Wk9MlV561HV` | `1VY-DdjA5GRYztV3alKRsEeCRxSUE5S9L` |
| 05 | `18pJjMIViw0SwSm15YYh0LCIguSDTmGRm` | `12Rw9OxxCxGpOO588oDKgxwUqUvPwf6Ar` | `1a-fG37F9K_ybqdiPPKNr1MkNIiC4z7Y2` |
| 06 | `1rH6VWHD3p891sL3E4fGuH0MEMFF9oFkl` | `1FrypqT3MAur7gVutireS-ZrdwcksU-Y6` | `1wwipUes2OrMiv3sy5nPn2IJ45sARA5if` |

**Collab WIIM** — Drive « Collab WIIM » (`0ADkXNhyldsHpUk9PVA`), `groupe` = `Collab WIIM`, `drive` = `Collab WIIM`.
Suivre **uniquement** le dossier « DOSSIERS » (`1XOP0jxYMDgSZelrRDMVbbqFhwSkOXDXP`) ; ignorer les autres dossiers
(00 - ASSOCIES WIIM CLUB, ADMINISTRATIF WIIM, PROPECTS WIIM). Étapes numérotées autrement, converties par `sync.py`
(« 2 - OFFRE EN COURS » → 02, « 3 - PV SIGNEE » → 03, « 4 - AAE SIGNE » → 04, « 5- ACHEVES » → 05, « 6 - OUT » → 06 ;
l'étape est reconnue d'abord par son libellé, OUT ou ACHEVES, puis par son numéro) : mettre dans
`pipeline.json` le nom d'étape tel qu'il est dans le Drive.

| Étape WIIM | ID dossier |
|---|---|
| 2 - OFFRE EN COURS | `11LLS5oFz1bwACFaRlZUMHzPVKkRc1Rst` |
| 3 - PV SIGNEE | `1hi-P7vm61zmtdZlusA7mWfNRiIAyox8z` |
| 4 - AAE SIGNE | `10Qx2hMVwPgBeM9tU61X-FSFYShtOVcwL` |
| 5- ACHEVES | `1ksxo2pt0hydfPueyjzxNGMIdJcW-qLUL` |
| 6 - OUT | `10YgRr6iXEMXfzDIz_OFohRSCJLaBEihO` |

(« 0 - Annonces » et « 1 - A L'ETUDE » : pas d'opération, comme 01 chez MS PROJETS.)

**Collab ADI** — dossier partagé « MARNE ET OCEAN » (`1bUjOwnlt_4ADCHKvvEvKh55uHCOgMgJS`, propriété d'A. Dias)
et Drive « Collab ADI - SGO » (`0ACktlsz_k1RRUk9PVA`), `groupe` = `Collab ADI`. Pas de dossiers d'étape :
pas d'entrée dans `pipeline.json`. Opérations suivies par leur journal et leurs pièces :
- Opération `drv-1pYSIDhjZWCDC-lPzmAx0ZHhzyct9G2pT` : journal `1thJNzPrcZIRcHVO_o9iyWpEWSuXPZmIN` ;
  pièces nouvelles dans le dossier `1pYSIDhjZWCDC-lPzmAx0ZHhzyct9G2pT`.
- Opération `drv-1r4e6L7pl6JhS6ztBP82YRbdLuuhBCXQu` : pas de journal ; pièces nouvelles dans le
  dossier `1r4e6L7pl6JhS6ztBP82YRbdLuuhBCXQu`.
- Un nouveau sous-dossier dans MARNE ET OCEAN : ne pas créer d'opération, le signaler dans le compte rendu.
- Changement d'étape : seulement si une pièce l'établit (promesse signée → 03, acte → 04), en le disant dans le commentaire.

**FMDB** — Drive « FMDB » (`0APN8rT2b9qXCUk9PVA`), `groupe` = `FMDB`. **Uniquement le dossier RPZ** ; ignorer
Associés, Events, Podcasts et le reste du Drive (fiches Associés et Événements supprimées le 24/12/2026 : ne pas les recréer).
- Opération `drv-1kdf2JaG4j4q8ja9IQQTUXM7JlS-7WS-a` (acquisition en commun avec un accompagné) : suivre son étape dans les dossiers
  d'étape du dossier d'accompagnement « ELITE 03 » (`12DZl3gfujZlu8W49CMYRD5jBvWB28A27`, dans RPZ), avec `"creer": false` (les autres dossiers sont ceux de l'accompagné, pas les tiens) :
  02 `1or-mL6-6l4nv3FWSodKsjLGHwg0_ZRFp`, 02B `1-ON-in2bVeeEn8GizOlTrYOjc60l9fNv`, 03 `1CAgSTFz--uff2UpCQh9JCKbKTZLbMOlS`,
  04 `1ehiPJOXw5kMxw6vMhpQ39y2HT6C-vk98`, 05 `1xYUnRWcpf8D1BK51jKYxWLOzvwXwfguD`, 06 `107wgX4TH4XOFaGqqH98EJBcmVUoX4BtC`.
  Ses faits datés viennent du journal RPZ ci-dessous.
- Activité RPZ (`"activite": true` : uniquement des tâches spécifiques, pas de checklist standard) :
  opération `drv-1dDrNXtZRbjyX0S2kjEpKiNZ0PUN2sDnf`, journal `1ZDPR6EBZBdsW_AKRWRotKahwhbEM8pmU`.
  Chaque point d'attention du journal devient ou met à jour une tâche spécifique (préfixe R, numéro suivant le plus
  grand existant), avec date cible et date de rappel quand le journal donne une date. Point réglé d'après le journal :
  statut « Terminé » avec la date réelle.
- Les dossiers des accompagnés (Elite, etc.) ne deviennent pas des opérations : leurs échéances restent des tâches de
  l'activité RPZ.

Règles communes : une date tirée d'un document non signé, de notes Gemini ou calculée le dit dans le commentaire ;
date de rappel 1 à 4 semaines avant l'échéance selon son poids ; mettre `"maj"` à la date du jour.

## Étapes
1. `Artifact` action `read` sur l'URL ci-dessus ; enregistrer la page, puis
   `python pilotage/sync.py extraire <page> ops.json` (état de la veille).
2. Lister les sous-dossiers de chaque étape (Drive `search_files`, `parentId = '<id étape>'`,
   `mimeType = 'application/vnd.google-apps.folder'`) et écrire `pipeline.json` :
   `[{"dossier": "<id>", "nom": "<titre du dossier>", "etape": "<étape>"}]` (étapes 02 à 06),
   pour MS PROJETS, Collab ECO, JBA, Cyril, FTR et WIIM / DOSSIERS (avec `groupe` et `drive`) et les étapes ELITE 03 (avec `groupe` et `"creer": false`).
3. `python pilotage/sync.py appliquer ops.json pipeline.json ops_maj.json` : crée les nouvelles opérations
   (à partir de 02 - OFFRE ENVOYEE) avec les statuts que leur étape implique, met à jour les étapes,
   marque abandonnées celles passées en 06 - OUT.
4. Pour chaque opération des étapes 02 à 04, et pour les opérations Collab ADI et l'activité RPZ, dont le journal `_HISTORIQUE`
   (ou, sans journal, le dossier de pièces) a été modifié depuis la dernière mise à jour (champ `maj` de l'opération) : lire le journal (`read_file_content`) et mettre à jour dans
   `ops_maj.json` les statuts, dates réelles, dates cibles et commentaires des tâches concernées.
   - Statut seulement s'il est établi par le journal ; sinon commentaire « à vérifier ».
   - Citer la source dans le commentaire (« journal »), dates au format JJ/MM/AAAA.
   - Personnes privées (acquéreurs, vendeurs, locataires) en initiales ; professionnels par leur structure.
   - « Validation finale » seulement si la pièce elle-même est dans le Drive.
   - Points d'attention « Haute » du journal : tâche spécifique (`custom`, `"drive": true`) avec date cible.
   - Mettre `"maj"` à la date du jour pour chaque opération modifiée (sinon le navigateur ignore la mise à jour).
   - Une nouvelle opération sans journal garde la tâche X90 « Compléter la fiche de l'opération ».
4 bis. **Informations ajoutées par Sébastien dans l'application** (depuis le 25/12/2026). Lire les données en ligne
   (`db_list` collection `ops` du slug ci-dessus, champ `json` de chaque document ; suivre `nextCursor`). Pour chaque
   tâche qui a des `notes` (`[{d, ts, txt, traite?}]`) dont le `ts` est supérieur à son `parNote` (absent = 0) et sans `traite` :
   - interpréter ces notes comme une source (même règle que le journal : statut changé seulement si la note l'établit,
     sinon « à vérifier ») ; en déduire `statut`, `reelle`, `cible`, `rappel` ;
   - écrire dans `ops_maj.json`, pour cette tâche de l'opération : les champs déduits, `comm` = commentaire en ligne
     actuel complété par « D'après ta note du JJ/MM : … », et `parNote` = le plus grand `ts` des notes lues ;
   - mettre `"maj"` de l'opération à la date du jour (sinon le navigateur ignore la mise à jour).
   Le navigateur applique ces champs même à une tâche modifiée à la main, sauf si elle a encore été modifiée après la
   dernière note lue ; dans tous les cas il marque les notes « prises en compte ». Ne jamais écrire dans la base en ligne.
   Citer dans le compte rendu les tâches mises à jour d'après une note.
   Statut « Non applicable » (depuis le 27/12/2026) : posé par Sébastien, ou déduit d'une note qui dit « non applicable »,
   « sans objet » ou « pas concerné ». Ne jamais le remplacer d'après le Drive ; ne pas créer d'alerte sur ces tâches.
5. `python pilotage/build.py --operation ops_maj.json --sortie <page>` puis `Artifact` publish de ce fichier
   avec `url` = l'URL ci-dessus.
   Si l'accès en ligne est déployé (variables `PILOTAGE_URL` et `PILOTAGE_SYNC_TOKEN` disponibles), envoyer aussi
   `ops_maj.json` : `POST $PILOTAGE_URL/api/pilotage/sync` avec `Authorization: Bearer $PILOTAGE_SYNC_TOKEN` et le corps
   `{"login": "<compte MS PROJETS>", "operations": <contenu de ops_maj.json>}`.
6. Compte rendu final (3 à 8 lignes), par périmètre : opérations créées, changements d'étape, nouvelles alertes critiques,
   échéances des 7 prochains jours.

## Ce que fait le navigateur
- Opération nouvelle : ajoutée.
- Opération connue avec `maj` plus récent : étape, typologies et tâches mises à jour, **sauf** les tâches
  modifiées à la main (marquées `manuel`) et les typologies retouchées à la main. Exception : une tâche portant
  `parNote` (mise à jour tirée des notes, étape 4 bis) met à jour la tâche manuelle si elle n'a pas changé depuis.
- Rien n'est supprimé par la synchro ; une opération passée en 06 - OUT apparaît comme abandonnée. Pour retirer une
  fiche, l'ajouter à `supprimes` de `meta/etat` (horodatage en ms postérieur à son `modif`) et supprimer `ops/<id>`.
- Une fiche supprimée puis restaurée (encore présente dans l'application) reçoit de nouveau les mises à jour du Drive
  depuis le 27/12/2026 : ne plus signaler La Mare ni Vitry – Julian Grimau comme anomalie.
- Changement de `groupe` dans `pipeline.json` : `sync.py` le reporte (renommage d'en-tête).
