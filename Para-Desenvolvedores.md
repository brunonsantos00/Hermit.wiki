# Para Desenvolvedores

## Estrutura

```
BackupMigracao.exe          iniciador do Windows (abre o painel)
BackupMigracao.sh           iniciador do Linux (menu)
assets/                     ícone (.ico, .png) e o script que desenha ele
launcher/                   código-fonte do .exe e scripts de compilação
windows/                    painel (WPF) e scripts PowerShell
linux/                      scripts bash
```

| Arquivo | Linguagem | Função |
|---|---|---|
| `windows/painel.ps1` | PowerShell + WPF | Janela gráfica |
| `windows/backup.ps1` | PowerShell | Backup: `robocopy`, `winget export`, `netsh` |
| `windows/restaurar.ps1` | PowerShell | Restauração: `robocopy`, `winget import`, `netsh` |
| `windows/idioma.ps1` | PowerShell | Função `L 'português' 'english'` e a escolha do idioma |
| `linux/backup.sh` | Bash | Backup: `rsync`, `apt-mark`/`dnf`, `flatpak`, `snap` |
| `linux/restaurar.sh` | Bash | Restauração |
| `linux/idioma.sh` | Bash | Função `L` e a escolha do idioma |
| `launcher/BackupMigracao.cs` | C# (.NET Framework 4) | Iniciador `.exe`, normal e portátil |

## Branches

| Branch | Conteúdo |
|---|---|
| `main` | Versão estável. Só recebe merges das branches de feature |
| `feature/windows` | Scripts e painel do Windows |
| `feature/linux` | Scripts do Linux |
| `feature/launcher` | Ícone e iniciadores |

Fluxo de trabalho:

```bash
git checkout feature/windows
git merge main             # traz o que entrou na main
# ... commits ...
git checkout main
git merge --no-ff feature/windows
```

## Textos em dois idiomas

Cada mensagem é escrita nos dois idiomas, no próprio lugar onde é usada:

```powershell
Msg (L 'Copiando arquivos...' 'Copying files...')
```

```bash
msg "$(L 'Copiando arquivos...' 'Copying files...')"
```

## Compilar o `.exe`

Usa o compilador C# que já vem no Windows. Não precisa de Visual Studio.

```powershell
.\launcher\compilar.ps1          # BackupMigracao.exe na raiz
```

## Gerar uma Release

Faça o commit antes, porque o script empacota o último commit (`HEAD`):

```powershell
.\launcher\gerar-release.ps1 -Versao 2.1
```

Ele cria em `dist/`:

| Arquivo | Conteúdo |
|---|---|
| `Hermit-v2.1.zip` | Projeto completo (`git archive`) |
| `Hermit-v2.1.exe` | `.exe` portátil com o `.zip` embutido como recurso |
| `SHA256SUMS.txt` | Somas de verificação |

Depois, publique os arquivos:

```bash
gh release create v2.1 dist/* --title "Hermit v2.1" --notes-file notas.md
```

## Mudar o ícone

Edite o desenho em `assets/gerar-icone.ps1`, rode o script e compile o `.exe` de novo.

## Arquivos de texto

| Tipo | Codificação | Fim de linha |
|---|---|---|
| `.ps1` | UTF-8 **com** BOM (sem BOM, o PowerShell 5.1 quebra os acentos) | CRLF |
| `.sh` | UTF-8 sem BOM | LF |
| `.bat`, `.txt` | UTF-8 | CRLF |

O `.gitattributes` cuida dos fins de linha.
