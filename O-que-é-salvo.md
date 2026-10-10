# O que é salvo

## Windows

| Item | Detalhes |
|---|---|
| **Pasta de cada usuário** | Tudo dentro de `C:\Users\<usuário>`, menos `AppData` |
| **Configurações dos programas** | `AppData\Roaming` inteiro, sem os caches |
| **Navegadores** | Chrome, Edge, Brave, Vivaldi e Firefox: favoritos, extensões e histórico |
| **Outros** | Fontes instaladas pelo usuário, Notas Autoadesivas, Outlook (`.pst`) e Windows Terminal |
| **Programas** | Lista do `winget`, para reinstalação automática, e a lista completa do Painel de Controle |
| **Wi-Fi** | Todas as redes salvas, com senha |
| **Extras (você escolhe)** | Pastas na raiz do `C:` (ex: `C:\Projetos`) e discos inteiros |
| **Informações** | Modelo, número de série, versão do Windows, chave do Windows (se estiver na BIOS), impressoras e variáveis de ambiente |

## Linux

| Item | Detalhes |
|---|---|
| **Pasta pessoal de cada usuário** | Tudo em `/home/<usuário>` |
| **Configurações** | Arquivos ocultos: `~/.config`, `~/.mozilla`, `~/.ssh`, `~/.local`… |
| **Programas** | Pacotes que você instalou (apt/dnf), Flatpak e Snap |
| **Wi-Fi** | Conexões do NetworkManager, com senha |
| **Extras (você escolhe)** | `/opt`, `/srv`, `/var/www`, `/usr/local` e discos inteiros |
| **Informações** | Modelo, processador, memória, discos, cópia do `/etc` e `crontab` |

## O que fica de fora

- **Caches** (`Cache`, `GPUCache`, `~/.cache`…) e **lixeira**: são recriados sozinhos.
- **Arquivos do OneDrive que estão só na nuvem**: eles voltam quando você entra no OneDrive.
- **Jogos da Steam**: reinstale pela Steam. As configurações e os saves são copiados.
- **Programas em si** (`C:\Program Files`, `/usr`): eles são **reinstalados**, não copiados.

## Limitações importantes

- **Senhas salvas no navegador (Windows):** o Windows criptografa por computador, então elas não funcionam em outro PC. Ative a sincronização da conta Google, Microsoft ou Firefox antes.
- **Licenças** de programas pagos (Office, Adobe, jogos): você precisa entrar na conta de novo.

## Estrutura do backup

O formato é o mesmo no Windows e no Linux, e os nomes das pastas não mudam com o idioma:

```
BACKUP_PC/
└── <NOME-DO-PC>_<data>/
    ├── 00_Info/          sistema.txt, origem.txt, log-copia.txt
    ├── 01_Programas/     listas para reinstalar (winget, apt/dnf, flatpak, snap)
    ├── 02_Usuarios/
    │   └── <usuário>/    Perfil + AppData (Windows) ou Home (Linux)
    ├── 03_WiFi/          redes Wi-Fi
    ├── 04_OutrasPastas/  pastas extras e outros discos
    └── RESUMO.txt        o que foi copiado, tempo e tamanho
```

O `00_Info/origem.txt` guarda se o backup foi feito no Windows ou no Linux. É ele que o restaurar lê para saber o que fazer.
