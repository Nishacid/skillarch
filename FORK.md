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
