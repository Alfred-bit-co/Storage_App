# Gestion de stock — petites boutiques et PME

Projet GES1541 (UCAO-UUT). Équipe : Alfred AYITOU & Fred. Pile : Python / Flask, SQLAlchemy, Flask-Migrate (Alembic), Flask-Login, Flask-WTF, bcrypt, pytest. Base : PostgreSQL (SQLite par défaut en local).

## Sprint 1 — socle
US01 se connecter (4 rôles, mots de passe hachés BCrypt) ; US02 créer un produit (si la marge le permet).
Reportés : US03 entrée de stock, sorties et alertes (sprint 2), recherche par nom, inventaire, tableau de bord, export Excel.

## Installation
```bash
python -m venv .venv && source .venv/bin/activate      # Windows : .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env     # puis renseigner SECRET_KEY, DATABASE_URL, DEMO_PASSWORD
export $(grep -v '^#' .env | xargs)                    # ou définir les variables à la main
export FLASK_APP=app:create_app
flask db upgrade         # applique les migrations 0001 à 0003
flask seed-demo          # 4 comptes de démonstration (mot de passe = DEMO_PASSWORD)
flask run
```
Comptes : `responsable@`, `gestionnaire@`, `caissier@`, `admin@demo.local`. Seuls gestionnaire et responsable créent des produits et enregistrent des entrées.

## Tests
```bash
pytest
```
Tests unitaires des règles de gestion (dépôt simulé, sans base) + tests de connexion, droits, CSRF et scénario complet (SQLite en mémoire).

## Règles de gestion (sprint 1)
RG01 nom et référence obligatoires · RG02 référence unique · RG03 seuil ≥ 0 · RG04 création de produit réservée gestionnaire/responsable · RG05 quantité entière > 0 · RG06 prix d'achat ≥ 0 · RG07 produit existant dans la boutique de l'utilisateur · RG08 entrée réservée gestionnaire/responsable · RG09 mouvement tracé et stock mis à jour dans une seule transaction.

## Conventions
Une branche par récit (`feature/US03-entree-stock`), commits `feat|fix|test|docs|refactor: …`, demande de fusion relue par l'autre membre. Voir `DEFINITION_OF_DONE.md`.

## Limites connues
Pas de date d'expiration ni de lot (sprint 2) ; un seul stock affiché par boutique de l'utilisateur ; pas de limitation des tentatives de connexion.

## Usage de l'IA (déclaration)
Un assistant d'IA (Claude) a aidé à générer le squelette du code, les migrations et les tests. Tout ce qui est retenu doit être relu, testé et compris par l'équipe avant la défense individuelle.
