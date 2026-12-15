# Chapitre 5 – Validation statique

Précision de la localisation des dix repères et des angles HT, ST et SH en posture statique, par rapport à la palpation. Comparaison de DeepLabCut (ResNet-50) et de ViTPose après fine-tuning.

Organisation prévue (scripts originaux à intégrer) :
- configs/ : configurations d'entraînement des deux réseaux
- train.py, evaluate.py : entraînement et évaluation (découpage entraînement/test par sujet)
- results/ : erreurs agrégées par repère et par angle, après vérification

Données attendues : voir ../commun/STRUCTURE_DONNEES.md.
