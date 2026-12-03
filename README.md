# ISC-1_DiD_ConnectFour

## Organisation du projet

Afin de permettre le développement collaboratif et de limiter les conflits Git, le projet utilise une architecture modulaire. Chaque module est développé dans un fichier Logisim Evolution (`.circ`) indépendant.

### Structure du projet

```text
.
├── master.circ
├── modules/
│   ├── alu.circ
│   ├── control.circ
│   └── display.circ
├── tests/
├── .gitignore
└── README.md
```

- `master.circ` : circuit principal regroupant les différents modules du projet.
- `modules/` : fichiers contenant les circuits développés indépendamment.
- `tests/` : vecteurs de test permettant de vérifier le fonctionnement des circuits.

### Importation des modules

Les modules sont importés dans `master.circ` en tant que bibliothèques Logisim.

Pour importer un module :

1. Ouvrir `master.circ` dans Logisim Evolution.
2. Sélectionner `Project → Load Library → Logisim Library`.
3. Sélectionner le fichier `.circ` du module.
4. Utiliser les circuits importés comme des composants.

Les chemins relatifs doivent être privilégiés afin de garantir la portabilité du projet entre les différents ordinateurs.

### Développement collaboratif

Le versionnement du projet est assuré par Git. Chaque membre peut travailler simultanément sur un module indépendant.

Afin de limiter les conflits, les règles suivantes doivent être respectées :

- Travailler sur une branche Git dédiée.
- Récupérer les dernières modifications avant de commencer.
- Éviter de modifier simultanément un même fichier `.circ`.
- Définir collectivement les interfaces des modules (entrées, sorties et largeur des bus).
- Communiquer toute modification des interfaces.
- Tester chaque module avant son intégration.
- Coordonner les modifications apportées à `master.circ`.
- Utiliser la même version de Logisim Evolution.

### Gestion des conflits

Les fichiers `.circ` utilisent le format XML. Bien que Git puisse les versionner, la fusion automatique de deux modifications ne garantit pas la cohérence du circuit obtenu.

Il est donc préférable d'éviter les modifications concurrentes d'un même fichier et de vérifier systématiquement le fonctionnement des circuits après chaque fusion.

### Tests et validation

Chaque module doit pouvoir être testé indépendamment du circuit principal. Les vecteurs de test sont stockés dans le dossier `tests/` et sont également versionnés.

Après chaque intégration, le bon fonctionnement de l'ensemble du système doit être vérifié dans `master.circ`.