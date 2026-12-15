# Estimation monocaméra de la cinématique de l'épaule par apprentissage profond

Code et matériel complémentaire de la thèse de doctorat de **Maxime Perek** (LIBM, UR 7424, Université Claude Bernard Lyon 1).

Dépôt en préparation. DOI Zenodo à attribuer lors de la publication.

## Organisation

| Chapitre | Dossier |
|---|---|
| 5 – Validation statique | [ch05_validation_statique](ch05_validation_statique) |
| 6 – Marqueurs et inpainting | [ch06_inpainting](ch06_inpainting) |
| 7 – Position de la caméra | [ch07_position_camera](ch07_position_camera) |
| 8 – Nouveaux environnements | [ch08_environnements](ch08_environnements) |
| 9 – Validation dynamique | [ch09_fluoroscopie](ch09_fluoroscopie) |
| 10 – Patients | [ch10_patients](ch10_patients) |
| Fonctions communes | [commun](commun) |

## Données et modèles

Aucune image, vidéo, donnée individuelle de participant ou poids de modèle ne doit être ajouté à GitHub. Les modèles pourront être déposés séparément sur Zenodo après validation éthique.

## Installation

```bash
git clone https://github.com/LightMoije/-these-perek-epaule-monocamera.git
cd -- -these-perek-epaule-monocamera
pip install -r requirements.txt
```

Les versions exactes des dépendances restent à renseigner depuis les environnements originaux. Les scripts scientifiques restent à intégrer.

## Citation et licences

Voir [CITATION.cff](CITATION.cff) et [LICENSE](LICENSE). Code : MIT. Documentation : CC BY 4.0, sous réserve de validation des droits.
