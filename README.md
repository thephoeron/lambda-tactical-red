# lambda-tactical-red

A tactical red [Oh My Posh][omp] theme with a λ prompt, for late-night Lisp Hacking
sessions.

![Two prompts in shades of red: after a successful command, and after a failed one, which ends in a solid bright-red ERROR block](preview.png)

- Two lines, joined at the left, with a plain λ for the lambda calculus and Lisp
- Shades of red only
- A solid bright-red block when the last command failed
- Every colour in one `palette` block

## Requirements

- [Oh My Posh][omp-install]. The theme was rendered with version 33.4.4.
- A [Nerd Font][nerd-fonts], selected in your terminal's settings. The preview
  uses MesloLGM Nerd Font, which `oh-my-posh font install meslo` installs.

## Try it

Nothing is saved: a new tab brings back your usual prompt.

PowerShell:

```powershell
oh-my-posh init pwsh --config "https://raw.githubusercontent.com/thephoeron/lambda-tactical-red/main/lambda-tactical-red.omp.json" | Invoke-Expression
```

Zsh:

```zsh
eval "$(oh-my-posh init zsh --config https://raw.githubusercontent.com/thephoeron/lambda-tactical-red/main/lambda-tactical-red.omp.json)"
```

## Install

Save [`lambda-tactical-red.omp.json`](lambda-tactical-red.omp.json) to
`~/.config/oh-my-posh/`, then load it from your shell's profile.

PowerShell, in `$PROFILE` (for Windows PowerShell 5.1, write `powershell` in
place of `pwsh`):

```powershell
oh-my-posh init pwsh --config "$HOME\.config\oh-my-posh\lambda-tactical-red.omp.json" | Invoke-Expression
```

Zsh, in `~/.zshrc`:

```zsh
eval "$(oh-my-posh init zsh --config ~/.config/oh-my-posh/lambda-tactical-red.omp.json)"
```

With Oh My Zsh, also set `ZSH_THEME=""`, so that the two prompts don't clash.

## Colours

To change a colour, edit the `palette` block at the end of the theme file.

| Name         | Colour    | Used for                                 |
| ------------ | --------- | ---------------------------------------- |
| `background` | `#3D0C0C` | Segment backgrounds                      |
| `primary`    | `#E53935` | Most text, the connectors, the λ badge   |
| `git`        | `#FF6B5E` | Git status                               |
| `accent`     | `#FF3B30` | Elevated-session bolt, charging battery  |
| `alert`      | `#FF3B30` | The block shown after a failed command   |

The background was chosen on a near-black terminal. If the segments blend into
yours, lighten `background` first.

## About this theme

Derived from [lambdageneration][lambdageneration], one of the themes that ship
with Oh My Posh by Jan De Dobbeleer and its contributors. The layout is theirs.

### Authors

- Claude (Anthropic): the palette, the failure block, the red connector, the λ
  badge and this documentation

### Maintainer

- ["the Phoeron" Colin J.E. Lupton](https://github.com/thephoeron): the concept
  and direction

## License

Released under the MIT License. See [LICENSE](LICENSE), which also carries the
notice of the original theme.

[omp]: https://ohmyposh.dev/
[omp-install]: https://ohmyposh.dev/docs/installation/windows
[nerd-fonts]: https://www.nerdfonts.com/
[lambdageneration]: https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/lambdageneration.omp.json
