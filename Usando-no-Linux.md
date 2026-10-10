# Usando no Linux

Funciona no **Ubuntu**, **Debian** e **Fedora**. Distribuições parecidas, como Linux Mint e Pop!_OS, costumam funcionar também; o Hermit avisa que não foram testadas.

## O menu

Na pasta do projeto no HD:

```bash
bash BackupMigracao.sh
```

Se você abrir o arquivo com clique duplo, ele abre um terminal sozinho. O menu tem:

| Opção | O que faz |
|---|---|
| [1] | Fazer backup deste computador |
| [2] | Restaurar um backup |
| [3] | Criar atalho com ícone no menu de aplicativos e na Área de Trabalho |
| [4] | Ler o guia rápido |
| [5] | Trocar o idioma (Português / English) |

> **Abra o HD no gerenciador de arquivos antes.** Assim ele é montado, por exemplo em `/media/<você>/MeuHD`, e aparece na lista de discos.

## Fazer o backup

```bash
bash linux/backup.sh
```

1. Digite a sua senha. O script precisa de `sudo` para ler as pastas de todos os usuários e as senhas do Wi-Fi.
2. **Escolha o disco.** A lista mostra o espaço livre, o tipo (USB ou interno) e o **sistema operacional instalado** em cada um.
3. **Responda as perguntas:** se quer incluir `/opt`, `/srv`, `/var/www`, `/usr/local` e outros discos.
4. O script **mede o tamanho** de tudo e avisa se não couber.
5. Confirme. Ele impede o computador de suspender até terminar.

## Restaurar

```bash
bash linux/restaurar.sh
```

1. Ele acha o backup sozinho e confere o espaço em `/home`.
2. Escolha **[1] TUDO**. A ordem é:
   1. Wi-Fi;
   2. programas;
   3. arquivos;
   4. outras pastas;
   5. configurações.
3. Saia da sessão e entre de novo, ou reinicie.

## Como os programas são reinstalados

| Tipo | Como funciona |
|---|---|
| **apt** (Ubuntu/Debian) | Instala os pacotes que **você** instalou (`apt-mark showmanual`) e pula os que já estão instalados |
| **dnf** (Fedora) | Instala os pacotes que você instalou (`dnf repoquery --userinstalled`) |
| **Flatpak** | Instala os mesmos apps, pelo Flathub se o repositório original não existir |
| **Snap** | Instala os mesmos snaps, respeitando o modo `--classic`. Se o Snap não estiver instalado, ele pergunta |

De **Ubuntu/Debian para Fedora** (ou o contrário), os nomes dos pacotes são diferentes. Por isso eles vão para o **PROGRAMAS QUE FALTAM INSTALAR.txt**. Flatpak e Snap funcionam normalmente.

## Pastas em outro idioma

Se o computador antigo estava em inglês (`~/Desktop`) e o novo está em português (`~/Área de Trabalho`), o Hermit põe cada pasta no lugar certo. Ele lê o `user-dirs.dirs` dos dois lados.

## Formato do HD

| Formato | Funciona? | Observação |
|---|---|---|
| ext4, xfs, btrfs | Sim | Guarda permissões e donos dos arquivos |
| NTFS, exFAT | Sim | Não guarda permissões, mas o restaurar ajusta o dono sozinho |
| FAT32 | Sim, com limite | Arquivos maiores que 4 GB não cabem |

## Opções

```bash
bash linux/backup.sh --idioma en       # em inglês
bash linux/restaurar.sh --idioma pt    # em português
```
