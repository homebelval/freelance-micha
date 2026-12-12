# Journal des travaux

Trace des modifications faites sur le site et sur l'outil de prospection.

> Ce dossier commence par `_` : GitHub Pages (Jekyll) ne le publie pas sur conseil.huxa.io.
> Le dépôt reste **public sur GitHub**. Ce journal ne contient donc ni donnée personnelle de prospect, ni clé, ni élément confidentiel.
> Le détail sensible (contexte, adresses e-mail, sauvegardes) reste dans le journal privé `Sellbird-HUXA-installation.md`, sur le Mac.

---

## 2026-12-04 · Site : expertise « Accompagnement au changement »

PR : https://github.com/homebelval/freelance-micha/pull/10 (fusionnée le 04/12/2026)

**Objectif :** mettre en avant une expertise complémentaire en accompagnement au changement (Microsoft 365, Copilot, IA générative), sans modifier les expériences passées.

**Règles appliquées au nouveau contenu :**
- aucun nom de client, d'employeur, de société de conseil ou de projet identifiant ;
- les actions à venir ne sont pas présentées comme réalisées ;
- le travail collectif n'est pas attribué à titre individuel ;
- aucun chiffre ou résultat inventé ;
- le parcours et les réalisations existants restent inchangés.

**Modifications :**

| Fichier | Changement |
|---|---|
| `index.html` | Menu « Changement » ; section `#changement` (démarche en 7 étapes, 4 missions, scénarios par population, livrables) ; offre 05 « Accompagnement au changement » ; filtre et 3 cartes de réalisations « Adoption Microsoft 365 & IA » ; sujet `m365` ; question FAQ (HTML + JSON-LD) ; réponse de l'assistant ; stack, bandeau, méta-description, titre du contact |
| `notes/formation-microsoft-365-copilot.html` | Nouvelle étude de cas anonymisée |
| `styles.css` | Styles `.offer.wide`, `.adopt-steps`, `.missions`, `.scen`, `.deliv` ; media queries en fin de fichier |
| `en/index.html` | Regénérée avec `python3 tools/i18n/build_en.py` |
| `tools/i18n/tr.py`, `site_en.js`, `build_en.py` | Traductions anglaises et sujet du mail de contact |
| `sitemap.xml`, `README.md` | Ajout de l'étude de cas |

**Vérifications :**
- pages FR, EN et mobile sans erreur JavaScript (Playwright) ;
- le filtre m365 affiche bien les 4 cartes ;
- en ligne après fusion : section `#changement` présente en FR et en EN, et étude de cas en HTTP 200.

---

## 2026-12-12 · Sellbird : outil de prospection (local, sur le Mac)

Sellbird est un outil local (`~/Developpement/sellbird`) qui n'est pas versionné dans ce dépôt. Les modifications ci-dessous ont été faites à la main, via des scripts lancés dans le Terminal.

### Remise en route
- Activation de l'environnement : `source .venv/bin/activate` (sinon : `sellbird: command not found`).
- Le jeton Microsoft 365 avait expiré (MFA). Il a été renouvelé avec `sellbird microsoft auth`.
- Tableau de bord : `sellbird dashboard`, puis ouverture de l'URL `http://127.0.0.1:5555/#token=…` qu'il affiche.
- La validation manuelle reste active : `require_approval: true`. Aucun e-mail ne part sans validation dans l'onglet Outbox.

### Prospection en français uniquement
- Recherche Serper en France et en français : `SERPER_GL=fr` et `SERPER_HL=fr` dans `.env`, plus un correctif local `_serper_locale`.
- Configuration (`sellbird.local.yaml`) entièrement en français : ton, description de l'offre, formats et tarifs, bénéfices, réponses aux objections, offre principale et idées d'entrée. Seul « sans engagement » est resté tel quel.

### Ciblage aligné sur conseil.huxa.io
- `icp.industries` : 14 secteurs français (cabinets d'expertise comptable et d'avocats, assurance et mutuelles, ETI et PME industrielles, social et médico-social, formation, fédérations, logistique, associations, ESN et cabinets de transformation).
- `icp.titles` : 37 fonctions de décideurs, en français.
- Offre principale réécrite autour de l'accompagnement au changement (Microsoft 365, Copilot, IA générative).
- Un secteur a été retiré du ciblage et reste bloqué dans `do_not_contact`. La raison est notée dans le journal privé.

### Nettoyage
- 14 domaines hors cible ajoutés à `do_not_contact` : annuaires, éditeurs, sites anglophones, bases de données B2B.
- Base `data/sellbird.db` : suppression de 14 entreprises hors cible, des 5 contacts associés et de 3 brouillons non envoyés. Aucun e-mail déjà envoyé n'a été touché.
- Le seul e-mail parti ce jour-là avait été validé manuellement.
- Leçon : arrêter Sellbird avant de modifier la base (sinon elle est verrouillée et la modification échoue sans message).

### Sauvegardes créées (sur le Mac)
- 4 copies de `sellbird.local.yaml` (`.bak-…`), une avant chaque étape : ciblage, blocage, passage en français…
- 2 copies de `data/sellbird.db` (`.bak-avant-nettoyage`, `.bak-avant-nettoyage-2`)
- Pour revenir en arrière : arrêter Sellbird, puis recopier le `.bak` voulu à la place du fichier.

### Lancement en un clic
`~/Desktop/Sellbird.command` :
1. démarre le tableau de bord en arrière-plan (journal dans `data/dashboard.log`) ;
2. ouvre l'URL `127.0.0.1` dans le navigateur ;
3. lance `sellbird run` ;
4. arrête le tableau de bord à la fermeture de la fenêtre.

---

## Modèle pour les prochaines entrées

```
## AAAA-MM-JJ · Sujet

**Objectif :** …
**Modifications :** …
**Vérifications :** …
**Sauvegardes / retour arrière :** …
```
