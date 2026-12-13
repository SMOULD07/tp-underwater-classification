# Underwater Image Classification – ResNet18

## Objectif du TP

Étudier l’impact des dégradations sous-marines sur les performances
d’un modèle de classification d’images et améliorer sa robustesse
à l’aide de la Data Augmentation.

## Méthodologie

- Utilisation du dataset Fish4Knowledge : 1 500 images réparties en 5 classes.
- Redimensionnement des images en 224 × 224 pixels.
- Séparation Train/Validation/Test par groupes afin de limiter le Data Leakage.
- Fine-tuning d’un ResNet18 pré-entraîné sur ImageNet.
- Évaluation du modèle sur les images originales.
- Simulation de quatre dégradations à cinq niveaux de sévérité :
  - Color Attenuation : atténuation des couleurs.
  - Haze : voile sous-marin et perte de contraste.
  - Blur : flou gaussien.
  - Noise : bruit gaussien.
- Entraînement d’un second modèle avec Data Augmentation.
- Comparaison des performances et analyse de la robustesse.

## Résultats

| Dégradation | Baseline | Data Augmentation |
|---|---:|---:|
| Color Attenuation | 84,30 % | 96,12 % |
| Haze | 84,22 % | 95,61 % |
| Blur | 94,51 % | 97,47 % |
| Noise | 91,81 % | 95,44 % |
| Moyenne globale | 88,71 % | 96,16 % |

## Conclusion

Le modèle initial atteint une accuracy de 98,31 % sur les images
originales. Le Haze et l’atténuation des couleurs sont les dégradations
les plus pénalisantes dans les conditions testées.

L’utilisation de la Data Augmentation améliore la robustesse du modèle
avec un gain moyen de 7,45 points sur les images dégradées.

## Technologies utilisées

Python, PyTorch, Torchvision, OpenCV, NumPy, Pandas,
Scikit-learn et Matplotlib.

## Auteur

Samir OULD HOCINE  
Master 2 – Vision et Machine Intelligente (VMI)  
Université Paris Cité
