# Download e Instalação

Os arquivos ficam na página de [Releases](https://github.com/brunonsantos00/Hermit/releases/latest).

| Arquivo | Para quem | Como usar |
|---|---|---|
| **`Hermit-v2.1.zip`** | Windows e Linux. **Recomendado** para levar no HD externo | Extraia no HD externo e use a mesma pasta nos dois computadores |
| **`Hermit-v2.1.exe`** | Só Windows, quando você quer um arquivo único | Dois cliques. Ele abre o painel direto |
| `SHA256SUMS.txt` | Quem quer conferir se o download não foi corrompido | Veja abaixo |

## Opção 1: `.zip` no HD externo (recomendado)

1. Baixe o `Hermit-v2.1.zip`.
2. Extraia no **HD externo**. Vai aparecer a pasta `Hermit-v2.1`.
3. No Windows, abra `BackupMigracao.exe`. No Linux, rode `bash BackupMigracao.sh`.

Por que no HD: assim os scripts já ficam junto do backup. No computador novo é só conectar o HD e abrir a mesma pasta.

## Opção 2: `.exe` portátil (só Windows)

1. Baixe o `Hermit-v2.1.exe` e dê dois cliques.
2. Na primeira vez ele extrai os arquivos para `%LOCALAPPDATA%\Hermit\2.1` e abre o painel. Das outras vezes, abre direto.

O `.exe` portátil funciona sozinho, de qualquer pasta.

## Aviso do Windows SmartScreen

Os executáveis não são assinados digitalmente. Na primeira vez o Windows pode mostrar **"O Windows protegeu o computador"**:

1. Clique em **Mais informações**.
2. Clique em **Executar assim mesmo**.

O código-fonte do `.exe` está em [`launcher/BackupMigracao.cs`](https://github.com/brunonsantos00/Hermit/blob/main/launcher/BackupMigracao.cs). Você pode ler e compilar ele você mesmo (veja [[Para Desenvolvedores]]).

## Conferir o download (opcional)

No PowerShell, na pasta do download:

```powershell
Get-FileHash .\Hermit-v2.1.exe -Algorithm SHA256
```

No Linux:

```bash
sha256sum -c SHA256SUMS.txt
```

O resultado tem que ser igual ao que está no `SHA256SUMS.txt`.

## Requisitos

- **Windows 10 ou 11**, com permissão de administrador.
- **Ubuntu, Debian ou Fedora**, com `sudo`.
- **Internet no computador novo**, para reinstalar os programas.
- **HD externo** com espaço livre. O Hermit calcula o tamanho antes de começar.
