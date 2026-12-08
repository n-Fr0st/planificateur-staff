# Planificateur de staff événementiel

Projet Rust destiné aux responsables d’événements de BDE et d’associations.
L’objectif est de préparer des plannings à partir d’équipes enregistrées et
de modèles de postes réutilisables, en tenant compte des exclusions de postes
et des règles de pause.

## Développement

Installer [Rust stable avec Rustup](https://rust-lang.org/install), puis exécuter
les commandes suivantes à la racine du projet.

```powershell
cargo run
cargo test
cargo fmt --check
cargo clippy --all-targets -- -D warnings
```

Le programme actuel sert de point d’entrée pour vérifier l’installation.
La règle de pause globale reste à préciser dans le cahier des charges.
