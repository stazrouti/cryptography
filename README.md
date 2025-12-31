# Signature Électronique avec Flask

## Description
Application web Flask pour signer et vérifier des signatures électroniques de documents.

## Installation

1. Installer les dépendances :
```bash
pip install -r requirements.txt
```

2. Générer les clés RSA :
```bash
python generate_keys.py
```

3. Lancer l'application :
```bash
python app.py
```

4. Accéder à l'application : http://127.0.0.1:5000

## Utilisation

### Signer un document
1. Aller sur la page d'accueil
2. Sélectionner un fichier
3. Cliquer sur "Signer"
4. Télécharger le fichier signature.bin

### Vérifier une signature
1. Cliquer sur "Vérifier une signature"
2. Sélectionner le fichier original
3. Sélectionner le fichier signature.bin
4. Cliquer sur "Vérifier"

## Tests à réaliser
1. Signer un fichier PDF ou TXT
2. Vérifier la signature avec le fichier original → Signature VALIDE
3. Modifier le fichier et relancer la vérification → Signature NON valide
