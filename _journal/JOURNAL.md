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

## 2026-12-13 · Sellbird : la recherche d'entreprises passe par Serper

**Constat :** 7 lancements avaient produit 10 entreprises et 4 contacts, dont plusieurs parasites (wordpress.org, solocal.com, liens publicitaires DuckDuckGo).

**Causes trouvées :**
- `sellbird discover` utilise OpenStreetMap par défaut. Ce moteur ne connaît que les commerces avec vitrine : 0 résultat.
- `sellbird run` construit ses recherches en anglais, avec des guillemets (`"secteur" "région" "50-1000 employees" company`). Serper ne renvoie alors rien, et Sellbird se rabat sur DuckDuckGo. Il n'interroge que 2 secteurs et 1 zone, et lit des annuaires anglophones (g2, clutch).
- Le réglage France / français (`SERPER_GL`, `SERPER_HL`) n'était pas réellement lu : Sellbird ne place pas le contenu de `.env` dans l'environnement.

**Corrections (code local, avec sauvegardes `.bak-…`) :**
- `sellbird/collectors/discover.py` : `_serper_locale` lit aussi le fichier `.env` (correctif v2).
- `sellbird/agents/scout.py` :
  - la recherche Serper passe par le réglage France / français ;
  - les requêtes deviennent « secteur + ville » en français, tirées au hasard, 6 par passage ;
  - les annuaires anglophones sont désactivés.
- `sellbird.local.yaml` :
  - Toulon et Nice ajoutées à la zone ;
  - « ESN » renommé « entreprise de services du numérique (ESN) », car le sigle seul ramenait l'association étudiante Erasmus ;
  - « ETI » retiré des secteurs, car le sigle seul ramenait surtout des parasites.

**Recherches lancées :**
- `sellbird discover --provider serper`, sur Marseille, Aix-en-Provence, Avignon, Toulon et Nice : 354 entreprises.
- La même recherche sur 17 autres villes de PACA : 747 entreprises.
- Coût : environ 0,35 $, pris sur les crédits gratuits Serper.
- Analyse des sites avec `sellbird profile`, qui lit 200 sites au maximum par lancement.

**Nettoyage :**
- En trois passes, 491 domaines parasites ont été ajoutés à `do_not_contact` et retirés de la base : annuaires, sites d'emploi, organismes publics, communes, hôpitaux publics, barreaux, syndicats, médias, très grands groupes.
- Aucun e-mail envoyé n'a été touché.

**Résultat :** 617 entreprises ciblées en PACA, avec 122 cabinets d'avocats, 110 d'expertise comptable, 72 organismes de formation, 67 courtiers, 53 cabinets de conseil, 45 transporteurs, etc.

**Recherche de contacts et rédaction (soir du 13/12) :**
- `sellbird/integrations/email_finder.py` : les accents sont translittérés dans les adresses devinées (Geneviève donne genevieve, et non genevive). Sauvegarde `.bak-avant-accents`.
- `sellbird/agents/scout.py` : 30 entreprises traitées par passage au lieu de 10. Sauvegarde `.bak-avant-rythme`.
- Vérification des adresses : ZeroBounce (89 crédits restants) ne sert que pour les messageries Google et Microsoft. Les autres sont vérifiées gratuitement par SMTP.
- Règles de rédaction propres (`skills/email_rules.md`, activées par `writer.email_rules`) :
  - e-mails en français de 100 à 150 mots (relance : 60 à 90, dernier e-mail : 30 à 50) ;
  - accroche métier, présentation, idée d'entrée, preuve réelle uniquement ;
  - renvoi vers conseil.huxa.io et signature complète.
  Elles remplacent la consigne d'origine, en anglais et limitée à 30 à 50 mots.
- Les 25 brouillons courts ont été supprimés avant validation, et les 9 contacts concernés remis à rédiger. Sauvegardes `.bak-avant-regles`.

**À retenir :**
- Arrêter Sellbird avant de modifier la base. Les scripts de nettoyage le vérifient d'eux-mêmes.
- Relancer une même recherche Serper ramène les mêmes résultats : il faut changer de villes ou de secteurs.
- La nuit (heures de repos), `sellbird run` ne fait rien, jusque vers 7 h. C'est normal.
- Sellbird écarte de lui-même les contacts dont l'adresse est invalide ou douteuse (`held back … unverified`).
- Pour la sécurité des envois, une seule personne par entreprise, et tout relire avant de valider dans l'Outbox.

**Lanceur recréé (`~/Desktop/Sellbird.command`) :**
- Il avait disparu du bureau et a été recréé.
- Il démarre le tableau de bord, ouvre son adresse dans le navigateur, puis lance `sellbird run`. Fermer la fenêtre arrête les deux.
- Correctif : `PYTHONUNBUFFERED=1`. Sans lui, l'adresse du tableau de bord n'était pas écrite tout de suite dans `data/dashboard.log`, et le navigateur ne s'ouvrait pas.
- Secours : l'adresse est reconstruite à partir de `data/dashboard-token`.

**Reste à faire :**
- Relire le premier lot d'e-mails rédigés avec les nouvelles règles (au premier passage du 14/12 au matin), ajuster le ton si besoin, puis valider.
- Surveiller les crédits ZeroBounce, et choisir à l'épuisement entre en racheter et ajouter une clé Reoon.
- Analyser les sites restants si de nouvelles recherches sont lancées : `sellbird profile` lit 200 sites au maximum par lancement.

---

## Modèle pour les prochaines entrées

```
## AAAA-MM-JJ · Sujet

**Objectif :** …
**Modifications :** …
**Vérifications :** …
**Sauvegardes / retour arrière :** …
```
