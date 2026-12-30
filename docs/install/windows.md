# Installer Octo sur Windows

Octo est un outil local : un programme en arrière-plan (le « démon ») auquel vos sessions d'agents de code (Claude Code, OpenCode, Vibe, Codex, agy) se branchent. La commande est `octo`. La fenêtre de suivi s'appelle l'Aquarium.

**Aucune commande de cette page n'a été essayée sur Windows : elles sont lues dans le code des installeurs et de `octo`.**

## Prérequis

- Windows **x64**.
- `winget` (fourni avec Windows 10 et 11). L'installation s'en sert pour ajouter les outils qui manquent.
- Au moins une CLI d'agent et son compte, par exemple Claude Code.

## Installation : le plus court

L'installeur contient tout, Node 24 compris. Il ne faut ni compte GitHub ni `git`.

1. Ouvrez la [dernière version publique](https://github.com/ArthurBr02/octo-releases/releases/latest) et téléchargez `octo-client-vX.Y.Z-win-x64-setup.exe`.
2. Lancez-le. L'installeur n'est pas signé : si SmartScreen s'affiche, cliquez « Informations complémentaires », puis « Exécuter quand même ».
3. Suivez les cinq pages : bienvenue, dossier, composants, installation, fin. La page d'installation montre chaque étape en direct. En cas d'échec, « Réessayer » reprend à l'étape en échec. La page de fin dit ce qui est fait et ce qui reste à faire, et propose d'ouvrir l'Aquarium (« Open the Octo Aquarium »).

Ouvrez ensuite une **nouvelle console** et passez à la [vérification](#vérification).

### Les composants

- **Obligatoires** (cochés, grisés) : le démon, la commande `octo` dans votre PATH, Git, psmux, uv, et Node s'il manque. Ce qui est déjà là est gardé. Chaque installation a 5 minutes. Le démon démarre même si un prérequis a échoué : l'installeur le dit, et « Réparer » dans l'Aquarium le refait.
- **Optionnels** (décochés) : Docker Desktop (environ 600 Mo), le modèle de recherche par le sens (environ 635 Mo, avec LM Studio) et le démarrage avec Windows. Rien n'est installé sans case cochée. Vous pouvez les ajouter plus tard, par l'Aquarium ou `octo setup`.
- **Installation silencieuse** (`/S`) : les composants obligatoires seulement, sans question.

### En cas d'erreur

Un échec affiche un code `E_…`. Utilisez « Réparer » dans l'Aquarium, ou lancez avec le chemin complet (avant une nouvelle console, `octo` seul peut ne pas être trouvé) :

```powershell
& "$env:LOCALAPPDATA\Octo\bin\octo.cmd" doctor
```

## Installation : par script

Utile si vous préférez le terminal. Il faut Node 24.

1. Installez Node.

   ```powershell
   winget install -e --id OpenJS.NodeJS.LTS
   ```

2. Ouvrez une nouvelle console et vérifiez. Vous voyez `v24.…`.

   ```powershell
   node --version
   ```

3. Téléchargez le script.

   ```powershell
   Invoke-WebRequest https://github.com/ArthurBr02/octo-releases/releases/latest/download/install.ps1 -OutFile install.ps1
   ```

4. Lancez-le.

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1
   ```

Le script télécharge l'archive et `SHA256SUMS` depuis `ArthurBr02/octo-releases` et vérifie la somme SHA-256 avant d'installer. Vous voyez `Checksum OK`, puis `Active version: …`. Il installe aussi l'Aquarium (en silencieux), puis lance `octo setup`, qui pose quelques questions. À la fin : `Setup complete.`

`-ExecutionPolicy Bypass` ne vaut que pour cette exécution : gardez la commande si le script est bloqué (« n'est pas signé numériquement »).

Options du script : `-Version vX.Y.Z` (une version précise), `-NoClient` (sans l'Aquarium), `-NoSetup` (sans `octo setup`).

Ouvrez une **nouvelle console**.

## Vérification

1. La version. Vous voyez un numéro, par exemple `0.47.0`.

   ```powershell
   octo --version
   ```

2. Le diagnostic. La dernière ligne est `Everything looks fine.`

   ```powershell
   octo doctor
   ```

   Une ligne `warning` ou `optional` ne bloque rien. Une ligne `problem` est reprise sous `Suggested fixes:`, avec la commande qui la corrige.

3. L'état. Vous voyez `Daemon     running`.

   ```powershell
   octo status
   ```

## Premiers pas

Ajoutez votre compte Claude Code. Un terminal s'ouvre : connectez-vous.

```powershell
octo slot add claude-code --name perso
```

La suite est dans `octo help`.

## Options

- **Réparer ou compléter l'installation.** `octo setup` revérifie tout, sans rien casser. L'Aquarium a aussi « Réparer ».
- **Démarrer Octo à l'ouverture de session.** `octo setup --autostart`. Sinon, le démon démarre tout seul quand une commande `octo` en a besoin.
- **Recherche par le sens.** Installez [LM Studio](https://lmstudio.ai), lancez-le une fois, puis `octo setup --with-model`. Sans lui, la recherche reste en texte intégral.
- **Recherche web.** `octo setup --with-docker`, puis `octo search up`.

## Mise à jour

1. Voyez s'il y a une nouvelle version. Vous voyez `… is up to date` ou `… is available`.

   ```powershell
   octo update --check
   ```

2. Installez-la. Vous voyez `Octo X.Y.Z is installed.`

   ```powershell
   octo update
   ```

La commande met à jour le démon et l'Aquarium. Vos données et vos réglages restent. La version précédente est gardée. Si des sessions ouvertes doivent reconnecter Octo, la commande le dit.

- `octo update --no-client` : le démon seulement.
- `octo update --rollback` : revenir à la version précédente. Si la mise à jour avait changé la base de données, la base d'avant est restaurée ; celle d'aujourd'hui est copiée dans `backups`.
- Vous pouvez aussi **relancer un installeur `.exe` plus récent**. Il ne fait qu'une mise à jour : il ne redemande ni le dossier ni les composants, ne réinstalle pas un prérequis présent, garde réglages et données (démarrage automatique compris) et redémarre le démon. Le **même** `.exe` répare. Un `.exe` **plus ancien** est refusé avec un message (avec `/S`, code de sortie 2).

## Désinstallation

Désinstaller **ne supprime pas vos données**.

1. Retirez le démarrage automatique **avant** le reste : le désinstalleur ne le retire pas. La commande pose les questions de `octo setup` : répondez non. Vous voyez `autostart removed` ou `autostart already off`.

   ```powershell
   octo setup --no-autostart
   ```

2. Si vous avez lancé la recherche web, arrêtez-la.

   ```powershell
   octo search down
   ```

3. Fermez vos sessions, une par une (`octo session list` donne les noms).

   ```powershell
   octo session stop <session>
   ```

4. Arrêtez le démon. Vous voyez `Daemon stopped.`

   ```powershell
   octo stop
   ```

5. Quittez l'Aquarium. Puis, dans Paramètres, Applications, désinstallez **Octo Aquarium**. L'entrée `octo` du PATH est retirée. La case de suppression des données de l'application ne concerne que les réglages de la fenêtre, pas les données d'Octo.
6. Supprimez le programme. Ces deux dossiers ne contiennent aucune donnée. Ne supprimez **pas** le dossier `Octo` entier.

   ```powershell
   Remove-Item -Recurse -Force "$env:LOCALAPPDATA\Octo\app", "$env:LOCALAPPDATA\Octo\bin"
   ```

**Ancien client (0.25.x ou avant) encore installé sous le nom « Octo » ?** Ne lancez pas son désinstalleur : il peut proposer de supprimer les données. Lancez d'abord un installeur récent, qui le retire proprement.

### Ce qui reste

| Quoi | Où |
| --- | --- |
| Base, Encres, comptes des CLI, journaux, sauvegardes | `%LOCALAPPDATA%\Octo` |
| Réglages (`config.yaml`) | `%APPDATA%\Octo` |
| Dossier de travail et projets créés par Octo | `%USERPROFILE%\Octo` |
| Secrets (`secret://`) | le Gestionnaire d'identification de Windows |
| Git, psmux, uv, Node, LM Studio, Docker | installés à part, non retirés |

Une réinstallation retrouve tout.

> ⚠️ **Effacer les données est définitif.** Supprimer `%LOCALAPPDATA%\Octo`, `%APPDATA%\Octo` ou `%USERPROFILE%\Octo` détruit vos comptes, vos notes et vos projets. Ne le faites que si vous en êtes sûr, après une sauvegarde (`octo export octo.tar.gz`, avant de désinstaller ; elle ne contient ni secrets ni comptes).
