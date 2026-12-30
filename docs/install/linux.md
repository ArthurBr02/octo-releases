# Installer Octo sur Linux

Linux est pris en charge pour **le démon et la CLI seulement**, en x64 et arm64, avec glibc (Ubuntu, Debian, Fedora…). Il n'y a pas d'Aquarium (la fenêtre de suivi), et les systèmes musl (Alpine) ne sont pas pris en charge. Les archives Linux existent à partir de la version 0.50.0. Aucun compte GitHub n'est nécessaire.

Octo est un outil local : un programme en arrière-plan (le « démon ») auquel vos sessions d'agents de code (Claude Code, OpenCode, Vibe, Codex, agy) se branchent. La commande est `octo`.

Chaque étape dit si elle a été essayée sous Linux : **[essayé]** ou **[non essayé]**. Les essais ont eu lieu les 2026-12-28 et 2026-12-29 dans une machine virtuelle OrbStack Ubuntu 26.04 (arm64), sans compte de CLI. Rien n'a été essayé en amd64, dans un conteneur LXC, ni avec le serveur SSH d'une vraie machine.

## Serveur : une seule commande

Pour faire de cette machine un **serveur Octo** auquel relier un autre poste. La commande ci-dessous fonctionne à partir de la version 0.50.0. Connectez-vous avec un utilisateur normal (pas `root`), par `ssh`, avec `curl`, `tar`, `git` et `tmux` installés.

```bash
curl -fsSLO https://github.com/ArthurBr02/octo-releases/releases/latest/download/install.sh && sh install.sh --server
```

Le script vérifie d'abord la machine et dit d'un coup ce qui manque, avec la commande à lancer (il ne lance **jamais** `sudo`). Puis il dit ce qu'il va faire et demande une fois. Il installe au besoin Node 24 dans `~/.local/node`, Octo, le service systemd (avec le droit d'écrire `~/.ssh`), active le « linger » s'il le peut, lance `octo link serve` et donne les deux commandes suivantes : `octo link code` sur le serveur, `octo link join vous@serveur --name mac` sur le poste.

- Options : `--name NOM` (nom du serveur ; par défaut le nom court de la machine), `--yes` (ne demande rien ; obligatoire sans terminal), `--version vX.Y.Z`.
- Relançable : ce qui est fait est sauté, y compris après une interruption. Un lanceur, une unité ou un complément que vous avez modifié n'est jamais écrasé, la différence est montrée. Si le script écrit un de ces fichiers alors que le service tourne, il le redémarre ; les fenêtres des sessions restent ouvertes.
- Relancé quand une nouvelle version existe, il l'installe, redémarre le service au besoin et vérifie que le service répond avec cette version. Si Node vient d'un gestionnaire de versions (nvm, fnm…), il le signale.

**Essayé** le 2026-12-29 dans une machine OrbStack Ubuntu 26.04 (arm64) neuve, avec une archive construite en local (`--archive` et `--sums`) et le vrai Node de nodejs.org : outils manquants, refus sans terminal et réponse « n », installation complète, seconde exécution, unité modifiée, redémarrage avec une fenêtre tmux ouverte par le service, script tronqué, interruption puis reprise. **Non essayé** : la seconde exécution avec une version plus récente (testée avec des outils factices), le téléchargement d'Octo depuis une release publiée, amd64, un refus réel du « linger » (OrbStack l'avait déjà), dnf, pacman, zypper, et la liaison depuis un poste après ce script.

## Annexe : installation à la main

Les sections suivantes font la même chose étape par étape (ou installent Octo sans en faire un serveur).

## Prérequis

- **Node 24.** Le paquet `nodejs` d'Ubuntu 26.04 est en version 22 : prenez l'archive officielle (ci-dessous).
- **git** et **tmux**.
- Au moins une CLI d'agent et son compte, par exemple Claude Code.

1. Installez git et tmux. **[non essayé]**

   ```bash
   sudo apt install git tmux
   ```

2. Choisissez la version de Node 24 sur <https://nodejs.org>, et votre architecture (`x64` ou `arm64`). **[essayé]**

   ```bash
   V=v24.23.0; A=$(uname -m | sed 's/x86_64/x64/;s/aarch64/arm64/')
   ```

3. Téléchargez Node. **[essayé]**

   ```bash
   curl -fsSLO https://nodejs.org/dist/$V/node-$V-linux-$A.tar.xz
   ```

4. Téléchargez les sommes de contrôle. **[essayé]**

   ```bash
   curl -fsSLO https://nodejs.org/dist/$V/SHASUMS256.txt
   ```

5. Vérifiez. Vous voyez `: OK`. Sinon, arrêtez-vous. **[essayé]**

   ```bash
   grep " node-$V-linux-$A.tar.xz$" SHASUMS256.txt | sha256sum -c -
   ```

6. Créez le dossier de Node. **[essayé]**

   ```bash
   mkdir -p ~/.local/node
   ```

7. Décompressez. **[essayé]**

   ```bash
   tar -xJf node-$V-linux-$A.tar.xz -C ~/.local/node --strip-components=1
   ```

8. Ajoutez Node au PATH, puis ouvrez un nouveau terminal. `node --version` affiche `v24.…`. **[essayé]**

   ```bash
   echo 'export PATH="$HOME/.local/node/bin:$PATH"' >> ~/.bashrc
   ```

## Installation

1. Téléchargez le script. **[non essayé]**

   ```bash
   curl -fsSLO https://github.com/ArthurBr02/octo-releases/releases/latest/download/install.sh
   ```

2. Lancez-le. Il télécharge l'archive de votre architecture et `SHA256SUMS`, vérifie la somme SHA-256, installe dans `~/.local/share/octo/app`, puis lance `octo setup`. Vous voyez `Checksum OK`, `Active version: …` puis `Setup complete.` **[essayé avec une archive locale (`--archive` et `--sums`), pas avec le téléchargement]**

   ```bash
   sh install.sh
   ```

Options du script : `--version vX.Y.Z` (une version précise), `--data-dir DOSSIER`, `--no-setup` (sans `octo setup`).

Ouvrez un **nouveau terminal**. `octo` est prêt.

## Démarrage automatique (service systemd)

`octo setup` n'installe pas de démarrage automatique sous Linux : c'est le rôle d'un service. L'archive contient les unités (`~/.local/share/octo/app/current/deploy/systemd/`) : aucun accès au dépôt n'est nécessaire.

1. Arrêtez le démon lancé à la main (`octo setup` en a démarré un). Vous voyez `Daemon stopped.` Sans cela, le service ne peut pas démarrer. **[essayé]**

   ```bash
   octo stop
   ```

2. Créez le dossier du lanceur. **[essayé]**

   ```bash
   mkdir -p ~/.local/bin
   ```

3. Écrivez le lanceur. Il note le chemin de Node, car le `PATH` d'un service ne le connaît pas. Avec l'archive (il suit les mises à jour) : **[essayé]**

   ```bash
   printf '#!/bin/sh\nexec "%s" "%s" "$@"\n' "$(command -v node)" "$HOME/.local/share/octo/app/current/node_modules/@octo/daemon/dist/bin.js" > ~/.local/bin/octo-daemon
   ```

4. Rendez-le exécutable. **[essayé]**

   ```bash
   chmod 755 ~/.local/bin/octo-daemon
   ```

5. Copiez l'unité. Avec l'archive : **[essayé]**

   ```bash
   install -D -m 0644 ~/.local/share/octo/app/current/deploy/systemd/octo-daemon.service ~/.config/systemd/user/octo-daemon.service
   ```

6. Rechargez systemd. **[essayé]**

   ```bash
   systemctl --user daemon-reload
   ```

7. Démarrez le service. **[essayé]**

   ```bash
   systemctl --user enable --now octo-daemon
   ```

8. Facultatif : gardez le démon quand vous n'êtes pas connecté. **[essayé]**

   ```bash
   loginctl enable-linger "$USER"
   ```

Avec le service, démarrez et redémarrez le démon par `systemctl --user start` ou `restart octo-daemon`, pas par `octo start` ou `octo restart`. **Quand le service est arrêté, toute commande `octo` qui a besoin du démon en démarre un hors du service** : faites alors `octo stop`, puis `systemctl --user start octo-daemon`. **[essayé]**

Une session ouverte par le service n'écrit que dans les dossiers d'Octo, `~/Octo` et `/tmp` : rangez vos projets dans `~/Octo`.

## Vérification

1. La version. **[essayé]**

   ```bash
   octo --version
   ```

2. L'état. Vous voyez `Daemon     running`. **[essayé]**

   ```bash
   octo status
   ```

3. Le diagnostic. Une ligne `warning` ou `optional` ne bloque rien. Une ligne `problem` est reprise sous `Suggested fixes:`. **[essayé]**

   ```bash
   octo doctor
   ```

4. Le service. Vous voyez `active (running)`. **[essayé]**

   ```bash
   systemctl --user status octo-daemon
   ```

5. Le journal, en cas de problème. **[essayé]**

   ```bash
   journalctl --user -u octo-daemon
   ```

## Serveur sans écran (par ssh)

Ouvrez une session, puis tapez les commandes : `ssh vous@serveur`. **[essayé, avec le serveur SSH d'OrbStack]**

Une commande en une ligne (`ssh vous@serveur 'octo status'`) ne trouve ni `octo` ni Node, car ce shell-là ne lit pas la fin de `~/.bashrc`. Écrivez : **[essayé]**

```bash
ssh -t vous@serveur 'bash -ic "octo status"'
```

Ce qui marche sans écran :

- `octo status`, `octo doctor`, `octo events` ; **[essayé]**
- `octo inbox` : tout ce qui vous attend ; `octo act <id> <action>` pour répondre à une ligne ; **[essayé]**
- `octo answer <id> question=valeur` pour répondre à un questionnaire ; **[essayé]**
- `octo answer <id> --page` affiche une adresse sur `127.0.0.1` du serveur ; il faut un tunnel (`ssh -L`) pour l'ouvrir sur votre poste ; **[affichage essayé, tunnel non essayé]**
- `tmux attach-session -t <nom>` pour rejoindre la fenêtre d'une session. **[essayé]**

Ce qui ne marche pas :

- aucune notification de bureau ni Aquarium : regardez `octo inbox`, ou réglez une alerte par Discord ou courriel (`octo alerts`, non essayée ; elle demande un secret, voir ci-dessous) ;
- `octo attach` n'ouvre pas de fenêtre de terminal ;
- ajouter un compte demande d'ouvrir une adresse dans un navigateur sur un autre poste, selon la CLI ; **[non essayé]**
- **les secrets** : sans trousseau de bureau, Octo refuse de les enregistrer (voir ci-dessous).

## Relier un autre Octo à ce serveur

Un poste (macOS, Windows, Linux) se relie au serveur par un tunnel SSH qu'Octo ouvre lui-même. Octo ne désactive jamais la vérification de la clé d'hôte.

Les deux parties sont celles de la vue « Machines » de l'interface Pro, avec les mêmes commandes. Les commandes `octo link` se tapent dans **votre** terminal : une session d'Octo se les voit refuser. Les deux machines doivent avoir la même version d'Octo (`octo --version`).

### Préparer le serveur

Une seule fois par serveur. Il faut Linux, un utilisateur normal et `curl`.

1. **Installer et régler Octo** (sur le serveur). La commande installe ou met à jour Octo, lance son service et fait de la machine un serveur. Elle dit ce qu'elle va faire et demande une fois.

   ```bash
   curl -fsSLO https://github.com/ArthurBr02/octo-releases/releases/latest/download/install.sh && sh install.sh --server --name serveur
   ```

   S'il manque quelque chose, le script le dit avant de rien changer : corrigez, puis relancez la même commande. Interrompue, elle reprend : ce qui est fait est sauté.

2. **Vérifier** (sur le serveur) :

   ```bash
   octo link status
   ```

   Vous devez voir `No machine is linked: octo link code`. « command not found » : ouvrez un nouveau terminal. `This Octo is not linked.` : relancez la commande de l'étape 1. Un serveur qui a déjà des machines les liste à la place.

### Relier un poste

Sur chaque poste à relier.

1. **Adresse du serveur** (`vous@serveur`) et nom du poste (`mac` dans les exemples).

2. **Accès SSH** (sur le poste). Essayez la connexion, et répondez « yes » si la clé d'hôte est demandée :

   ```bash
   ssh vous@serveur hostname
   ```

   Le nom du serveur doit s'afficher sans qu'un mot de passe soit demandé : passez à l'étape 3.

   **Seulement si un mot de passe est demandé, ou « Permission denied »**, ajoutez votre clé. Créez-en une si vous n'en avez pas ; une clé existante n'est jamais écrasée :

   ```bash
   [ -e ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
   ```

   - **Vous avez un mot de passe** :

     ```bash
     ssh-copy-id vous@serveur
     ```

   - **Pas de mot de passe** (machine chez un hébergeur, OrbStack). Cette commande, sur le poste, **affiche** une ligne toute prête ; collez-la dans la console du serveur, avec l'utilisateur de l'adresse. Le commentaire de la clé n'est pas repris.

     ```bash
     k=$(cut -d' ' -f1,2 ~/.ssh/id_ed25519.pub) && echo "mkdir -p -m 700 ~/.ssh && chmod 700 ~/.ssh && { echo; echo '$k'; } >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
     ```

   - **Depuis Windows** (PowerShell) : il n'y a pas `ssh-copy-id`. Créez la clé, puis affichez la même ligne et collez-la dans la console du serveur.

     ```powershell
     if (!(Test-Path $env:USERPROFILE\.ssh\id_ed25519)) { ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519 }
     ```

     ```powershell
     $f = "$env:USERPROFILE\.ssh\id_ed25519.pub"; if (Test-Path $f) { $k = -split (Get-Content $f); "mkdir -p -m 700 ~/.ssh && chmod 700 ~/.ssh && { echo; echo '$($k[0]) $($k[1])'; } >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys" }
     ```

   Puis vérifiez que rien n'est plus demandé :

   ```bash
   ssh -o BatchMode=yes vous@serveur hostname
   ```

   Une clé avec phrase de passe doit être chargée dans ssh-agent (`ssh-add`) : Octo ne peut pas la saisir. Sous Windows, démarrez d'abord le service « OpenSSH Authentication Agent ».

3. **Relier avec un code.** Sur le serveur, demandez un code (une seule utilisation, 10 minutes) :

   ```bash
   octo link code
   ```

   Puis sur le poste. Le code est demandé à l'écran, sans être affiché ; le démon du poste redémarre, les fenêtres des agents restent ouvertes.

   ```bash
   octo link join vous@serveur --name mac
   ```

   Vous devez voir `Linked to vous@serveur`. Code faux ou expiré : prenez-en un nouveau. « already linked as … » : `octo link revoke` sur ce nom, côté serveur. « the daemon did not restart » : relancez la même commande, sans nouveau code.

4. **Comptes partagés** (voir plus bas), ou dans Pro : Settings > Accounts.

### Serveur installé à la main

`install.sh --server` fait déjà ceci. Sans lui, avec le service (`systemctl --user is-active octo-daemon` répond `active`) : l'unité systemd garde `~/.ssh` en lecture seule, et un serveur doit y écrire. Ajoutez, **sur un serveur seulement**, ce complément dans `~/.config/systemd/user/octo-daemon.service.d/link.conf` :

```ini
[Service]
ExecStartPre=+/bin/mkdir -p -m 0700 %h/.ssh
ReadWritePaths=%h/.ssh
```

Puis rechargez systemd et réglez le serveur :

```bash
systemctl --user daemon-reload
octo link serve --name serveur
```

Les sessions de ce serveur héritent de ce droit : elles peuvent alors écrire `~/.ssh`. Sans le complément, `octo link serve` refuse et ne change rien.

### Au quotidien

- **Voir les machines** : `octo link status`, sur le serveur comme sur un poste, donne pour chaque machine son état (`reachable`, `stopped` après un arrêt propre, `unreachable` après 30 s de silence ; sur un poste, dès que ssh refuse le tunnel, ou 5 s après sa chute), son âge, sa version et sa charge. « unreachable, heard again » : la machine est de nouveau entendue, l'affichage suit dans les 30 s. Un état ancien est marqué « last known » et oublié après 7 jours ; après un redémarrage du serveur, il ne reste que le nom et la dernière fois vue. Une machine restée en version précédente d'Octo est signalée et n'a pas d'état en direct.
- **Ce qui est écrit sur le serveur** : une ligne par machine dans `~/.ssh/authorized_keys`, sans shell, avec le seul port de liaison (47800 par défaut, `--port`) ; dans la base, l'empreinte du jeton.
- **Ce qui est écrit sur le poste** : dans `<configuration d'Octo>/link/`, la clé de la liaison, le jeton et l'adresse résolue, lisibles par vous seul (droits 0600, comme le jeton local : un serveur Linux n'a pas de trousseau). Ils ne partent pas dans `octo export`.
- **Couper une machine** : `octo link revoke <nom>` sur le serveur (`octo link leave` sur le poste oublie seulement le serveur). Une connexion SSH encore ouverte n'est pas fermée : elle n'atteint plus que le port de liaison, qui la refuse. Votre clé SSH personnelle, si la machine perdue la détient, se retire à la main.
- **IPv4 ou IPv6** : un réglage `AddressFamily inet` (ou `inet6`) de votre configuration `ssh` est repris par le tunnel permanent. Il est lu à la liaison : sur un poste déjà relié, faites `octo link leave`, `octo link revoke <nom>` sur le serveur, puis reliez à nouveau.
- **Limites de cette version** : pas de `ProxyJump` ni de `ProxyCommand` ; si vous changez le port de liaison, reliez les machines à nouveau ; le droit `read` montre les machines ; les sessions et le Rivage ne sont pas encore publiés (seul le nombre de sessions par compte partagé l'est), et `message` n'envoie encore rien.

### Comptes partagés

Le même abonnement peut servir sur plusieurs machines. Octo ne lit aucun identifiant : c'est vous qui dites quels slots n'en font qu'un. Il propose les slots de même CLI et de même nom, au Rivage et dans la liste, sans rien associer seul.

```bash
octo link account                 # les slots de chaque machine : associés, proposés ou non
octo link account mac:claude-code/perso serveur:claude-code/perso perso
octo link account claude-code/travail --none     # ce slot n'est pas partagé
```

La première déclaration tient ; `--replace` la change, `--remove` l'efface. Le serveur garde la table : serveur injoignable, rien ne peut être déclaré. Une machine aux droits `read` ne déclare rien.

## Secrets

Sous Linux, `octo secret set` demande un trousseau de bureau (Secret Service : GNOME Keyring, KWallet, KeePassXC), démarré et déverrouillé. Sans lui (serveur, conteneur), l'enregistrement est **refusé** (`E_SECRET_NO_KEYCHAIN`) : rien n'est écrit. Un coffre chiffré pour les serveurs reste à faire. **[essayé : le refus ; pas un trousseau de bureau]**

## Premiers pas et options

- Ajoutez un compte : `octo slot add claude-code --name perso`. **[non essayé]**
- Rejoindre la fenêtre d'une session : `tmux ls`, puis `tmux attach-session -t <nom>`. **[essayé]**
- Recherche web : Docker (`sudo apt install docker.io`), puis `octo search up`. **[non essayé]**

## Mise à jour

Avec l'archive :

1. Regardez s'il existe une nouvelle version. **[essayé avec un dossier local de versions]**

   ```bash
   octo update --check
   ```

2. Mettez à jour. La base est sauvegardée et la version précédente gardée. Avec ou sans le service : si le démon tourne dans le service, `octo update` l'arrête et le relance par lui. **[essayé avec un dossier local de versions]**

   ```bash
   octo update
   ```

Pour revenir à la version précédente : `octo update --rollback`, de la même façon. **[essayé avec le service]**

`octo update` ne recopie pas l'unité : si elle a changé dans la nouvelle version, refaites les étapes 5 et 6 du service, puis `systemctl --user restart octo-daemon`.

## Désinstallation

Désinstaller **ne supprime pas vos données**.

1. Fermez le service **et les fenêtres des sessions**. Si le démon a lancé le serveur tmux, vos propres fenêtres tmux ouvertes dans ce serveur se ferment aussi. **[essayé]**

   ```bash
   systemctl --user stop octo-daemon && systemctl --user kill --kill-whom=all octo-daemon
   ```

   Sans le service : `octo stop` (les fenêtres restent ouvertes).

2. Désactivez le service. **[non essayé]**

   ```bash
   systemctl --user disable octo-daemon
   ```

3. Supprimez l'unité. **[non essayé]**

   ```bash
   rm ~/.config/systemd/user/octo-daemon.service
   ```

4. Rechargez systemd. **[non essayé]**

   ```bash
   systemctl --user daemon-reload
   ```

5. Si vous avez activé le « linger » seulement pour Octo, retirez-le. **[non essayé]**

   ```bash
   loginctl disable-linger "$USER"
   ```

6. Supprimez le lanceur. **[essayé]**

   ```bash
   rm ~/.local/bin/octo-daemon
   ```

7. Supprimez les raccourcis `octo` (pas vos données). **[essayé]**

   ```bash
   rm -r ~/.local/share/octo/bin
   ```

8. Retirez `octo` du PATH. **[essayé]**

   ```bash
   sed -i '/^# >>> octo >>>$/,/^# <<< octo <<<$/d' ~/.bashrc
   ```

9. Supprimez le programme : `rm -r ~/.local/share/octo/app` (installation par archive). Ne les confondez pas avec `~/Octo`, votre dossier de travail. **[non essayé]**

### Ce qui reste

| Quoi | Où |
| --- | --- |
| Base, Encres, comptes des CLI, journaux, sauvegardes | `~/.local/share/octo` |
| Réglages | `~/.config/octo` |
| Dossier de travail et projets créés par Octo | `~/Octo` |
| git, tmux, Node, Docker | installés à part, non retirés |

> ⚠️ **Effacer les données est définitif.** Supprimer `~/.local/share/octo`, `~/.config/octo` ou `~/Octo` détruit vos comptes, vos notes et vos projets. Ne le faites que si vous en êtes sûr, après une sauvegarde.
