# Fork Nishacid/skillarch

Fork personnel de [laluka/skillarch](https://github.com/laluka/skillarch). Les commits propres au fork sont préfixés `fork:`.

## Différences avec l'upstream

| Sujet | Upstream | Ce fork |
|---|---|---|
| Navigateur par défaut | Google Chrome | Firefox (fourni par CachyOS, non installé par le Makefile). Chrome reste installé (`gog`). |
| Éditeur | `visual-studio-code-bin` (`code`) | `vscodium` (`codium`) ; alias `c` / `C` et binding i3 `$mod+c` adaptés |
| Extensions éditeur | Marketplace Microsoft | Open VSX uniquement (voir ci-dessous) |
| Bureautique | LibreOffice | LibreOffice + OnlyOffice (`onlyoffice-bin`) |
| Télémétrie Go | par défaut | `go telemetry off` |

### Navigateur

La variable `SKA_BROWSER` du Makefile (défaut : `firefox`) pilote `~/.config/mimeapps.list` et le launcher Plasma. `BROWSER` dans `config/zshrc` et le binding i3 `$mod+Shift+Return` pointent vers `/usr/bin/firefox`.

Retrouver le comportement upstream pour les associations MIME :

```bash
make install-gui SKA_BROWSER=google-chrome
```

L'image Docker `full` n'installe pas Firefox : ses associations MIME y pointent vers un `.desktop` absent.

### Extensions VSCodium

| Extension upstream | Dans ce fork |
|---|---|
| `ms-vscode-remote.remote-ssh`, `remote-ssh-edit`, `ms-vscode.remote-explorer` | `jeanp413.open-remote-ssh` |
| `ms-python.vscode-pylance` | `detachhead.basedpyright` |
| `bibhasdn.unique-lines` | retirée, absente d'Open VSX |
| `eriklynd.json-tools` | retirée, absente d'Open VSX |
| `ms-vscode-remote.remote-containers` | retirée, absente d'Open VSX |
| `ms-vsliveshare.vsliveshare` | retirée, absente d'Open VSX |

Les autres extensions de `config/extensions.txt` sont inchangées.

### Laissé comme l'upstream

- opensnitch : installé, activation opt-in (à revoir après l'installation complète).
- NetworkManager : aucune configuration (pas de MAC aléatoire).

## Suivre l'upstream

Méthode recommandée par SkillArch pour un fork (readme, « ADVANCED ») : un remote `upstream` et un **merge** de `upstream/main` dans `main`. Pas de rebase, donc pas de force-push.

Une seule fois par clone :

```bash
git remote add upstream https://github.com/laluka/skillarch.git
```

À chaque mise à jour, depuis un shell zsh SkillArch :

```bash
ska-update-advanced
```

La fonction (définie dans `config/aliases`) demande une confirmation Y/n à chaque étape : commit des changements locaux, `git fetch upstream`, affichage du patch entrant, `git merge upstream/main`, push vers `origin/main`, puis `ska-update-simple` (`make update && make install`). Elle termine par le diff du fork par rapport à l'upstream.

Équivalent manuel :

```bash
cd /opt/skillarch
git fetch upstream
git log --oneline HEAD..upstream/main   # commits entrants
git merge upstream/main
git push origin main
make install
```

### Conflits attendus

| Fichier | Cause | Résolution |
|---|---|---|
| `Makefile`, ligne `$(PACMAN_INSTALL) vlc ...` de `install-gui-tools` | upstream ajoute ou retire un paquet GUI | prendre la ligne upstream, puis remettre `vscodium` à la place de `visual-studio-code-bin` et ajouter `onlyoffice-bin` |
| `Makefile`, ligne `printf ... mimeapps.list` | upstream change une association MIME | prendre la ligne upstream, puis remplacer `google-chrome.desktop` par `$(SKA_BROWSER).desktop` |
| `readme.md`, liste « Pacman Packages » | même cause que la ligne des paquets GUI | même résolution |
| `config/extensions.txt` | upstream ajoute une extension | vérifier qu'elle existe sur <https://open-vsx.org> avant de la garder |

Voir ce que le fork change par rapport à l'upstream :

```bash
git log --oneline upstream/main..HEAD
git diff upstream/main..HEAD
```
