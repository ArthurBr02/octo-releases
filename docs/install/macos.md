# Installer Octo sur macOS

Octo est un outil local : un programme en arrière-plan (le « démon ») auquel vos sessions d'agents de code (Claude Code, OpenCode, Vibe, Codex, agy) se branchent. La commande est `octo`. La fenêtre de suivi s'appelle l'Aquarium.

Chaque étape dit si elle a été essayée sur un Mac : **[essayé]** ou **[non essayé]**. Seules les commandes qui lisent ont été essayées (2026-12-28, Octo 0.47.0).

## Prérequis

- Un Mac **Apple Silicon** (M1 ou plus récent).
- [Homebrew](https://brew.sh). L'installation s'en sert pour ajouter `tmux` et `uv` s'ils manquent.
- Au moins une CLI d'agent et son compte, par exemple Claude Code.

## Installation : le plus court

L'installeur contient tout, Node 24 compris. Il ne faut ni compte GitHub ni `git`.

1. Ouvrez la [dernière version publique](https://github.com/ArthurBr02/octo-releases/releases/latest) et téléchargez `octo-client-vX.Y.Z-macos-arm64.dmg`. **[non essayé]**
2. Ouvrez le `.dmg` et copiez **Octo** dans Applications. **[non essayé]**
3. La première fois, faites un clic droit sur Octo, puis **Ouvrir** : l'application n'est pas signée. Si macOS refuse encore, allez dans Réglages Système, Confidentialité et sécurité, **Ouvrir quand même**. **[non essayé]**

Vous voyez l'Aquarium. Au premier démarrage, il installe le démon et la commande `octo`. La section « Diagnostic » dit où il en est.

Ouvrez ensuite un **nouveau terminal** et passez à la [vérification](#vérification).

## Installation : par script

Utile si vous préférez le terminal. Il faut Node 24.

1. Installez Node. **[non essayé]**

   ```bash
   brew install node@24
   ```

2. Vérifiez qu'il répond. Vous voyez `v24.…`. Sinon, suivez les lignes « Caveats » que Homebrew vient d'afficher. **[essayé]**

   ```bash
   node --version
   ```

3. Téléchargez le script. **[non essayé]**

   ```bash
   curl -fsSLO https://github.com/ArthurBr02/octo-releases/releases/latest/download/install.sh
   ```

4. Lancez-le. **[non essayé]**

   ```bash
   sh install.sh
   ```

Le script télécharge l'archive et `SHA256SUMS` depuis `ArthurBr02/octo-releases` et vérifie la somme SHA-256 avant d'installer. Vous voyez `Checksum OK`, puis `Active version: …`. Il installe aussi l'Aquarium, puis lance `octo setup`, qui pose quelques questions. À la fin : `Setup complete.`

Options du script : `--version vX.Y.Z` (une version précise), `--no-client` (sans l'Aquarium), `--no-setup` (sans `octo setup`).

Ouvrez un **nouveau terminal**.

## Vérification

1. La version. Vous voyez un numéro, par exemple `0.47.0`. **[essayé]**

   ```bash
   octo --version
   ```

2. Le diagnostic. La dernière ligne est `Everything looks fine.` **[essayé]**

   ```bash
   octo doctor
   ```

   Une ligne `warning` ou `optional` ne bloque rien. Une ligne `problem` est reprise sous `Suggested fixes:`, avec la commande qui la corrige.

3. L'état. Vous voyez `Daemon     running`. **[essayé]**

   ```bash
   octo status
   ```

## Premiers pas

Ajoutez votre compte Claude Code. Un terminal s'ouvre : connectez-vous. **[non essayé]**

```bash
octo slot add claude-code --name perso
```

La suite est dans `octo help`.

## Options

- **Réparer ou compléter l'installation.** `octo setup` revérifie tout, sans rien casser. **[non essayé]**
- **Démarrer Octo à l'ouverture de session.** `octo setup --autostart`. Sinon, le démon démarre tout seul quand une commande `octo` en a besoin. **[non essayé]**
- **Recherche par le sens.** Installez [LM Studio](https://lmstudio.ai), lancez-le une fois, puis `octo setup --with-model` (environ 635 Mo). Sans lui, la recherche reste en texte intégral. **[non essayé]**
- **Recherche web.** Installez Docker, puis `octo search up`. **[non essayé]**

## Mise à jour

1. Voyez s'il y a une nouvelle version. Vous voyez `… is up to date` ou `… is available`. **[essayé]**

   ```bash
   octo update --check
   ```

2. Installez-la. Vous voyez `Octo X.Y.Z is installed.` **[non essayé]**

   ```bash
   octo update
   ```

La commande met à jour le démon et l'Aquarium. Vos données et vos réglages restent. La version précédente est gardée. Si des sessions ouvertes doivent reconnecter Octo, la commande le dit.

- `octo update --no-client` : le démon seulement. **[non essayé]**
- `octo update --rollback` : revenir à la version précédente. Si la mise à jour avait changé la base de données, la base d'avant est restaurée ; celle d'aujourd'hui est copiée dans `backups`. **[non essayé]**
- Avec le `.dmg`, vous pouvez aussi copier la nouvelle version dans Applications et l'ouvrir. **[non essayé]**

## Désinstallation

Désinstaller **ne supprime pas vos données**.

1. Retirez le démarrage automatique. La commande pose les questions de `octo setup` : répondez non. Vous voyez `autostart removed` ou `autostart already off`. **[non essayé]**

   ```bash
   octo setup --no-autostart
   ```

2. Si vous avez lancé la recherche web, arrêtez-la. **[non essayé]**

   ```bash
   octo search down
   ```

3. Fermez vos sessions, une par une (`octo session list` donne les noms). **[non essayé]**

   ```bash
   octo session stop <session>
   ```

4. Arrêtez le démon. Vous voyez `Daemon stopped.` **[non essayé]**

   ```bash
   octo stop
   ```

5. Quittez l'Aquarium, puis mettez **Octo** (dans Applications) à la corbeille. **[non essayé]**
6. Supprimez le programme. Ces deux dossiers ne contiennent aucune donnée. Ne supprimez **pas** le dossier `Octo` entier. **[non essayé]**

   ```bash
   rm -r "$HOME/Library/Application Support/Octo/app" "$HOME/Library/Application Support/Octo/bin"
   ```

   Après l'installeur ou le script, les deux dossiers existent. S'il en manque un, `rm` le dit : ce n'est pas grave.

7. Ouvrez `~/.zshrc` (ou `~/.bash_profile` avec bash) et effacez les lignes de `# >>> octo >>>` à `# <<< octo <<<`. **[non essayé]**

### Ce qui reste

| Quoi | Où |
| --- | --- |
| Base, Encres, comptes des CLI, réglages, journaux, sauvegardes | `~/Library/Application Support/Octo` |
| Dossier de travail et projets créés par Octo | `~/Octo` |
| Journal du démarrage automatique | `~/Library/Logs/octo-daemon.log` |
| Secrets (`secret://`) | le Trousseau de macOS |
| `tmux`, `uv`, Node, LM Studio, Docker | installés à part, non retirés |

Une réinstallation retrouve tout.

> ⚠️ **Effacer les données est définitif.** Supprimer `~/Library/Application Support/Octo` ou `~/Octo` détruit vos comptes, vos notes et vos projets. Ne le faites que si vous en êtes sûr, après une sauvegarde (`octo export octo.tar.gz`, avant de désinstaller ; elle ne contient ni secrets ni comptes).
