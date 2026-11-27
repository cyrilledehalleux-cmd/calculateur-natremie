# Calculateur de natrémie après ingestion de sodium

Prototype, **non validé** : ne pas l'utiliser seul pour une décision clinique.

La page estime la natrémie maximale attendue après l'ingestion de sel ou d'autres sels de sodium : sel de table, gros sel, sel de rue, bicarbonate, sauces soya, eau de mer, eau de Javel, produits étiquetés et ingestions multiples.

Formule : natrémie max = (Na de départ × ECT + charge sodée en mmol) ÷ (ECT + eau de dilution en L), avec ECT = poids × fraction d'eau corporelle (Adrogué et Madias, NEJM 2000).

- Une seule page (`index.html`). Le calcul se fait dans le navigateur ; aucune donnée n'est envoyée.
- La page est générée à partir du classeur Excel du projet, qui n'est pas publié ici.
- Les liens de l'onglet « Substances et sources » mènent aux pages publiques des sources. Les articles en PDF ne sont pas publiés.
