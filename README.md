# Local Model Hub

Une CLI Python pour choisir les modèles servis par `llama.cpp`, leur attribuer des ports distincts et préparer la configuration de Continue.

## Explorer sans installer de modèle

Depuis la racine du dépôt, avec Python 3 récent, inspectez le manifeste avant de lancer un serveur.

```sh
python3 modelhub list
python3 modelhub profiles
```

Le profil `daily` regroupe deux modèles. Pour ne lancer qu’un modèle, choisissez son identifiant dans la liste et utilisez `modelhub up qwen3` après installation. Le premier lancement peut télécharger des fichiers volumineux.

**Configuration.** `modelhub continue sync` remplace le fichier cible. Conservez une copie de votre configuration existante ou choisissez un chemin libre avec `modelhub continue sync ./continue-preview.yaml` avant d’intégrer les entrées souhaitées.

Le projet fournit des scripts Unix et Windows. La répartition des contributions humaines et de l’IA reste à préciser.

## Ce que ce repo fait

- expose un manifeste central des modèles dans [`models.json`](./models.json)
- installe des commandes dans `~/.local/bin`
- démarre un modèle local avec `llama-server`
- exporte les modèles vers `~/.continue/config.yaml`
- permet de lancer des profils complets avec `modelhub up`

## Installation

### macOS / Linux

```bash
cd local-llm-hub
./setup.sh
./install.sh
```

### Windows

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\setup.ps1
.\install.ps1
```

`modelhub setup` installe `llama.cpp` avec Homebrew, Nix ou Winget selon l'OS disponible.  
`modelhub install` crée les raccourcis depuis le manifeste vers `~/.local/bin` sur Unix ou des wrappers `.cmd` sur Windows.

Tu as aussi besoin de Python 3 sur Windows pour lancer `modelhub`.

## Commandes

Afficher les modèles disponibles:

```bash
modelhub list
```

Afficher les profils:

```bash
modelhub profiles
```

Synchroniser la config Continue:

```bash
modelhub continue sync
```

Démarrer tous les modèles du profil par défaut:

```bash
modelhub up
```

Démarrer un profil plus léger:

```bash
modelhub up daily
```

Démarrer un modèle précis:

```bash
gemma4 serve
qwen3 serve
qwen3-coder serve
```

## Modèles inclus

Les modèles configurés dans ce repo sont:

- `gemma4` -> `ggml-org/gemma-4-E4B-it-GGUF`
- `gemma4-26b` -> `ggml-org/gemma-4-26B-A4B-it-GGUF`
- `qwen3` -> `ggml-org/Qwen3-4B-Instruct-2507-Q8_0-GGUF`
- `qwen3-14b` -> `ggml-org/Qwen3-14B-GGUF`
- `qwen3-coder` -> `ggml-org/Qwen3-Coder-30B-A3B-Instruct-Q8_0-GGUF`

Chaque entrée a son propre port local pour que Continue puisse les distinguer.

## Profils

Les profils permettent de lancer un groupe de modèles sans mémoriser les IDs:

- `all` -> tous les modèles
- `daily` -> `gemma4`, `qwen3`
- `heavy` -> `gemma4-26b`, `qwen3-14b`, `qwen3-coder`
- `code` -> `qwen3`, `qwen3-14b`, `qwen3-coder`

## Continue

Une fois `modelhub continue sync` exécuté, Continue lit:

```bash
~/.continue/config.yaml
```

Tu peux ensuite ouvrir Continue dans VS Code et choisir un modèle local dans la liste.

Si tu modifies `models.json`, relance:

```bash
modelhub continue sync
```

## Ajouter un nouveau modèle

Ajoute une entrée dans [`models.json`](./models.json) avec:

- `id`
- `label`
- `hf_repo`
- `port`
- `roles`
- `capabilities`
- `system_message` optionnel

Ensuite relance:

```bash
./install.sh
modelhub continue sync
```

## Utilisation recommandée

Pour un usage quotidien:

```bash
modelhub up daily
```

Puis lance Continue dans ton éditeur et choisis:

- `Gemma 4 Local`
- `Qwen 3 Local`

Pour du code plus lourd:

```bash
modelhub up code
```

## Dépannage

Si `llama-server` n'est pas trouvé :

```bash
./setup.sh
```

Si les commandes ne sont pas dans ton shell:

```bash
rehash
```

Sous Windows, rouvre simplement le terminal après avoir ajouté `~/.local/bin` au `PATH`.

Si Continue ne voit pas les modèles:

```bash
modelhub continue sync
```

Si un port est déjà pris, change le `port` de l'entrée concernée dans `models.json`.
