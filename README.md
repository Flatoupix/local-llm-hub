# Local Model Hub

Télécharge, lance et branche tes modèles locaux en une commande.

Local Model Hub est un petit repo pour:

- installer `llama.cpp` si besoin
- enregistrer des raccourcis de lancement local
- servir plusieurs modèles sur des ports distincts
- générer une config OpenCode exploitable tout de suite

## Ce que ce repo fait

- expose un manifeste central des modèles dans [`models.json`](./models.json)
- installe des commandes dans `~/.local/bin`
- démarre un modèle local avec `llama-server`
- exporte les modèles vers `~/.config/opencode/opencode.json` ou `opencode.jsonc`
- permet de lancer des profils complets avec `modelhub up`

## Installation

### macOS / Linux

```bash
cd path/to/local-model-hub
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

Synchroniser la config OpenCode:

```bash
modelhub opencode sync
```

Démarrer tous les modèles du profil par defaut:

```bash
modelhub up
```

Démarrer un profil plus leger:

```bash
modelhub up daily
```

Démarrer un modele precis:

```bash
gemma4 serve
qwen3 serve
qwen3-coder serve
```

## Modeles inclus

Les modeles configures dans ce repo sont:

- `gemma4` -> `ggml-org/gemma-4-E4B-it-GGUF`
- `gemma4-26b` -> `ggml-org/gemma-4-26B-A4B-it-GGUF`
- `qwen3` -> `ggml-org/Qwen3-4B-Instruct-2507-Q8_0-GGUF`
- `qwen3-14b` -> `ggml-org/Qwen3-14B-GGUF`
- `qwen3.8-27b` -> `unsloth/Qwen3.8-27B-GGUF`
- `ministral3-8b` -> `ggml-org/Ministral-3-8B-Instruct-2512-GGUF`
- `ministral3-14b` -> `ggml-org/Ministral-3-14B-Instruct-2512-GGUF`
- `qwen3-coder` -> `ggml-org/Qwen3-Coder-30B-A3B-Instruct-Q8_0-GGUF`

Chaque entree a son propre port local pour qu'OpenCode puisse les distinguer.

## Profils

Les profils permettent de lancer un groupe de modeles sans memoriser les IDs:

- `all` -> tous les modeles
- `daily` -> `gemma4`, `qwen3`, `ministral3-8b`
- `heavy` -> `gemma4-26b`, `qwen3-14b`, `qwen3.8-27b`, `ministral3-14b`, `qwen3-coder`
- `code` -> `qwen3`, `qwen3-14b`, `qwen3.8-27b`, `ministral3-8b`, `ministral3-14b`, `qwen3-coder`

## OpenCode

Une fois `modelhub opencode sync` execute, OpenCode lit:

```bash
~/.config/opencode/opencode.json(c)
```

Le hub ajoute un fournisseur OpenAI-compatible par modèle, avec son propre port
`llama-server`. Les autres réglages OpenCode, notamment les serveurs MCP, sont
préservés pendant la synchronisation.

Si tu modifies `models.json`, relance:

```bash
modelhub opencode sync
```

## Ajouter un nouveau modele

Ajoute une entree dans [`models.json`](./models.json) avec:

- `id`
- `label`
- `hf_repo`
- `port`

Ensuite relance:

```bash
./install.sh
modelhub opencode sync
```

## Utilisation recommandee

Pour un usage quotidien:

```bash
modelhub up daily
```

Puis lance OpenCode dans ton éditeur et choisis:

- `Gemma 4 Local`
- `Qwen 3 Local`
- `Ministral 3 8B Local` pour un modèle quotidien léger
- `Qwen 3.8 27B Local` pour les tâches lourdes de code

Pour du code plus lourd:

```bash
modelhub up code
```

## Depannage

Si `llama-server` n'est pas trouve:

```bash
./setup.sh
```

Si les commandes ne sont pas dans ton shell:

```bash
rehash
```

Sous Windows, rouvre simplement le terminal après avoir ajouté `~/.local/bin` au `PATH`.

Si OpenCode ne voit pas les modèles:

```bash
modelhub opencode sync
```

Le modèle `qwen3.8-27b` est téléchargé automatiquement par `llama-server` lors
de son premier lancement:

```bash
qwen3.8-27b serve
```

La quantification `Q4_K_M` de Qwen3.8 représente environ 17 Go de téléchargement.

Pour Ministral 3:

```bash
ministral3-8b serve
ministral3-14b serve
```

Si un port est deja pris, change le `port` de l'entree concernee dans `models.json`.
