# 🧩 PowerShell ToDo & Tagging Setup

Configuration et exemples pour utiliser Visual Studio Code avec les extensions **Todo Tree** et **PowerShell**, permettant de gérer facilement les tags de commentaires (TODO, FIXME, NOTE, etc.) avec des couleurs personnalisées.

## 📚 Table des matières
- [Installation](#installation)
- [Configuration](#configuration)
- [Utilisation](#utilisation)
- [Exemples](#exemples)
- [Tags disponibles](#tags-disponibles)
- [Dépannage](#dépannage)

## ⚙️ Installation

1. Installer [Visual Studio Code](https://code.visualstudio.com/).
2. Installer les extensions suivantes :
   - 🧩 **Todo Tree** (`Gruntfuggly.todo-tree`)
   - 🧩 **PowerShell** (`ms-vscode.PowerShell`)
3. Ouvrir ton fichier de configuration utilisateur :
   - `Ctrl + Shift + P` → *Preferences: Open Settings (JSON)*.
4. Ajouter les paramètres suivants :

```json
"todo-tree.highlights.defaultHighlight": {
  "type": "text",
  "background": "#2B2B2B",
  "foreground": "#FFFFFF",
  "icon": "check"
},
"todo-tree.highlights.customHighlight": {
  "TODO": { "background": "#FFBF00", "icon": "alert" },
  "FIXME": { "background": "#FF4C4C", "icon": "bug" },
  "NOTE": { "background": "#0096FF", "icon": "note" },
  "IMPORTANT": { "background": "#FF00FF", "icon": "flame" },
  "GUIDE": { "background": "#00B894", "icon": "book" },
  "ASTUCE": { "background": "#A3CB38", "icon": "lightbulb" }
},
"todo-tree.general.tags": [
  "TODO", "FIXME", "NOTE", "IMPORTANT", "GUIDE", "ASTUCE"
]
```

## 🚀 Utilisation

1. Crée un fichier PowerShell (`testtodo.ps1`) et ajoute :
   ```powershell
   # TODO: Ajouter une nouvelle fonction pour le traitement
   # FIXME: Corriger le bug sur la ligne 42
   # NOTE: Ce script sert d’exemple
   # IMPORTANT: Ne pas exécuter sur le serveur de production
   # ASTUCE: Utiliser la variable $env:USERNAME
   # GUIDE: Voir la documentation PowerShell officielle
   ```

2. Ouvre le panneau **Todo Tree** :
   - `Ctrl + Shift + P` → `Todo Tree: Show View`
   - Ou via le panneau latéral gauche.

3. Tes tags apparaîtront colorés dans le code et listés dans le panneau.

## 🏷️ Tags disponibles

| Tag         | Signification                  | Couleur         |
|-------------|------------------------------- |---------------- |
| TODO        | Tâches à faire                 | 🟡 Jaune       |
| FIXME       | Erreurs ou corrections         | 🔴 Rouge       |
| NOTE        | Notes ou remarques             | 🔵 Bleu        |
| IMPORTANT   | Points critiques               | 🟣 Magenta     |
| ASTUCE      | Conseils utiles                | 🟢 Vert clair  |
| GUIDE       | Références / documentation     | 🟢 Vert foncé  |

## 🧩 Dépannage

- Si les couleurs ne s’affichent pas :
  - Vérifie que **Todo Tree** est bien activée.
  - Vérifie ton fichier `settings.json` (aucune erreur de syntaxe JSON).
  - Relance VS Code (`Ctrl + Shift + P` → `Developer: Reload Window`).
  - Vérifie que le langage du fichier est bien reconnu (ex. `PowerShell`).

- Si les tags ne sont pas détectés :
  - Vérifie la casse (`TODO` ≠ `todo` si non configuré).
  - Ajoute le tag dans `"todo-tree.general.tags"`.

## 👤 Auteur
**Hatem Zaabi – 2025**  
💻 Configuration VS Code + PowerShell + Todo Tree