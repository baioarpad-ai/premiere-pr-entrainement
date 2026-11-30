---
name: cr-brief-lundi-kse
description: 'Produit le compte rendu PDF (2 pages, 3 si nécessaire, charte Kiloutou, police Inter) du "Brief du lundi" de Kiloutou Sport & Event (KSE) à partir des notes Gemini reçues par mail et des KPI du fichier SoR (onglet KPI''s TEAM). À utiliser dès que l''utilisateur demande un CR, un compte rendu, une synthèse ou un récap du Brief du lundi, mentionne "Notes : Brief du lundi", le brief KSE de la semaine, ou veut transformer les notes Gemini d''un brief hebdomadaire en document propre, même s''il ne dit pas "PDF" ni "skill".'
compatibility: Connecteurs Gmail, Google Drive et Google Sheets ; Python avec reportlab et matplotlib ; outil present_files pour livrer le PDF.
---

# CR du Brief du lundi (KSE)

Ce skill transforme les notes automatiques du brief hebdomadaire en un CR de 2 pages (3 si le contenu l'exige), sobre et lisible : débrief, dossiers, plan d'action, KPI. La mise en page est entièrement gérée par `scripts/build_cr.py` ; ton travail est de réunir des données fiables, de les structurer en JSON, puis de contrôler le rendu.

## Déroulé

1. **Récupérer les notes du brief**
   - Gmail : chercher `from:gemini-notes@google.com "Brief du lundi"` et prendre le mail de la date demandée (par défaut, le plus récent). L'objet est de la forme `Notes : "Brief du lundi" 12 oct. 2026`.
   - Le mail ne contient qu'un résumé court. Ouvrir aussi le Doc Drive associé, titré `Brief du lundi - AAAA/MM/JJ hh:mm CEST - Notes par Gemini` (recherche Drive sur `title contains 'Brief du lundi'` et la date). Il contient les décisions, les étapes suivantes et le détail par sujet : c'est la vraie matière du CR.
   - La liste des invités est dans le Doc ; un nom barré = absent.

2. **Lire les KPI dans le SoR**
   - Fichier Drive `SoR` (feuille Google), onglet `KPI's TEAM`.
   - `A33:F45` : ligne 33 = en-têtes (nouveaux clients, nouveaux events, objectif CA devis, réalisation CA devis, primes), lignes 34 à 45 = janvier à décembre. Prendre la ligne du **mois en cours** uniquement.
   - `H34:J45` : bloc devis et départs. Les lignes bougent d'une semaine à l'autre : repérer les en-têtes (« Nb devis envoyés », « dont en retard de relance », « Départs - 3 jrs ») et prendre la première ligne de valeurs sous chacun. Au 30/11/2026 : en-têtes en 34, 38, 41 ; valeurs en 36, 39, 43. Faire cette mise à jour soi-même, sans la signaler comme point à vérifier.
   - Utiliser `get_values` avec l'onglet entre apostrophes : `'KPI''s TEAM'!A33:F45`.

3. **Rédiger le JSON** selon `references/schema-donnees.md` (exemple complet : `assets/exemple_2026-10-12.json`). Respecter `references/regles-et-glossaire.md` : fidélité aux notes, orthographe des noms propres, règles du plan d'action.

4. **Générer le PDF**
   ```bash
   python scripts/build_cr.py --data donnees.json --out /mnt/user-data/outputs/CR_Brief_du_lundi_AAAA-MM-JJ.pdf
   ```
   Viser 2 pages. Si le contenu l'exige, 3 pages sont acceptées (validé par Arpad) : ne pas retirer ni fusionner des points importants de la réunion pour tenir en 2 pages. Le script échoue (code 2) au-delà de 3 pages.

5. **Contrôler** : rendre les pages en image (`pdftoppm -r 75 -png`) et les regarder (texte coupé, carte tronquée, chapitre à cheval sur deux pages, noms propres). Puis livrer avec `present_files`.

6. **Conclure par les points à vérifier** : ce qui vient d'une interprétation (rattachement des « dont en retard », échéances absentes, noms douteux dans la transcription), en quelques lignes, sans compliments.

7. **Proposer l'envoi du mail** : dès que l'utilisateur a validé le CR (corrections faites), lui proposer d'envoyer le mail ci-dessous. Ne pas l'envoyer sans son accord ; s'il accepte, créer le brouillon Gmail (ou l'envoyer s'il le demande), PDF joint, signature Gmail incluse.
   - À : Jessy Coudert (jcoudert@kiloutou.fr), Enzo Berrafato (eberrafato@kiloutou.fr), Olivier Boivin (oboivin@kiloutou.fr), Alexandre Metayer (ametayer@kiloutou.fr)
   - Objet : `CR Brief du Lundi JJ/MM`
   - Corps :
     ```
     Bonjour à tous,

     Vous trouverez ci-joint le compte-rendu de notre brief du lundi JJ/MM.

     Je reste à votre disposition pour tout complément d'information.

     Bonne journée et bonne semaine,
     ```

## Structure du CR (ne pas modifier sans demande)

Titre : « Compte rendu » (Inter Light 20, noir) / « Brief du lundi » (Inter Black 60, noir) / date au format `12 octobre 2026` (Inter Light 14, noir). Puis entité, participants, absent.

1. **Débrief de la semaine** : 4 à 5 puces factuelles.
2. **Dossiers en cours** : tableau Dossier / Situation.
3. **Plan d'action** : colonnes par échéance (Ce matin, Cet après-midi, Cette semaine, À planifier), une carte par action, initiales des responsables.
4. **Synthèse KPI's** : 4 jauges (3 objectifs du mois + primes) puis le bloc devis et départs.

Il n'y a **pas** de chapitre « Priorités » : tout ce qui est prioritaire va dans le plan d'action, dans la colonne de l'échéance annoncée.

Charte : police Inter partout (fichiers embarqués dans `assets/fonts`) ; couleurs Kiloutou `#FFC800` (jaune) et `#E5ECFA` (bleu clair) sur fond blanc ; titres de chapitre en noir soulignés d'un trait jaune ; un chapitre ne se coupe jamais entre deux pages ; 2 pages visées, 3 maximum si nécessaire.

## Principes de rédaction

- Rester objectif : reprendre ce qui a été dit, pas ce qui serait souhaitable. Ne pas inventer d'échéance ni de responsable ; une action sans échéance annoncée va dans « À planifier ».
- Les « étapes suivantes » de Gemini peuvent attribuer une action à la mauvaise personne : si l'utilisateur corrige un responsable ou une échéance, appliquer sa correction telle quelle et la garder pour les CR suivants du même dossier.
- Une action déjà faite (rendez-vous déjà organisé, par exemple) ne figure pas dans le plan d'action ; l'information reste dans « Dossiers en cours ».
- Phrases courtes, pas de jargon ajouté, pas de tournure promotionnelle.
- Tutoyer l'utilisateur dans les réponses en conversation.
