# Schéma du fichier de données (JSON)

Modèle complet et valide : `assets/exemple_2026-10-12.json`. Les champs de texte acceptent le balisage ReportLab : `<b>gras</b>`, `<span backColor="#FFC800">mise en évidence jaune</span>`. Échapper `&` en `&amp;`.

| Champ | Type | Contenu |
|---|---|---|
| `date_longue` | texte | Date du brief, `12 octobre 2026` (sous le titre) |
| `date_courte` | texte | `12/10/2026` (pied de page, métadonnées) |
| `participants` | texte | Noms séparés par des virgules |
| `absents` | texte | Noms des absents (barrés dans le Doc Gemini) ; vide ou absent du JSON si personne |
| `debrief` | liste de textes | 4 à 5 puces ; commencer par un libellé en `<b>` |
| `dossiers` | liste de `[nom, situation]` | Une ligne du tableau « Dossiers en cours » |
| `personnes` | objet | Initiales -> nom complet (ex. `"EB": "Enzo Berrafato"`) ; sert à la légende du plan d'action |
| `plan.colonnes` | liste | `{ "name", "highlight", "cards": [ {"text", "owners": ["AB","JC"]} ] }` ; `highlight: true` = en-tête jaune (échéance du jour) |
| `plan.largeurs` | liste de fractions | Facultatif ; somme = 1 ; élargir la colonne la plus chargée (« À planifier ») |
| `kpi.mois` / `kpi.mois_court` | textes | `octobre 2026` / `octobre` |
| `kpi.date_lecture` | texte | Date de lecture du SoR |
| `kpi.objectifs` | liste | `{ "label", "value", "target", "unit" }` ; `unit` = `K€` pour le CA, vide sinon |
| `kpi.primes` | texte | Valeur de la colonne primes du mois, ex. `0 %`, `85 %` |
| `kpi.devis` | objet | `envoyes`, `relances`, `arrets_loc`, `retard_relance`, `retard_validation`, `departs_moins_3j`, `departs_3_14j`, `departs_14j_plus` |

Le propriétaire `"Équipe"` affiche une pastille « Équipe » au lieu d'initiales (à éviter si les noms sont connus).
Si une valeur de `kpi.objectifs.target` est lue comme `164 K€` dans le SoR, saisir `164` et mettre `K€` dans `unit`.
Une carte de plan d'action tient en 2 à 4 lignes : viser moins de 90 caractères.
