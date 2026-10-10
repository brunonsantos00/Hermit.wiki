# Usando no Windows

## O painel

Abra o **`BackupMigracao.exe`**. O painel mostra:

- **Fazer backup** e **Restaurar backup**: os dois botões principais.
- **Dispositivos de armazenamento**: todos os discos conectados, com o tipo (USB, interno, sistema), o **sistema operacional instalado**, o espaço livre e quantos backups cada um tem. Ele atualiza sozinho quando você conecta ou tira um HD.
- **Último backup**: onde está, a data e o tamanho.
- **Botão PT | EN**, no canto superior: troca o idioma (veja [[Idioma]]).

Discos sem sistema operacional aparecem com o aviso de que servem só para guardar backups. Partições de Linux aparecem também, mas o Windows não consegue ler o conteúdo delas.

## Fazer o backup (computador antigo)

1. **Feche os programas:** navegador, Outlook, WhatsApp, jogos. Arquivos abertos podem não ser copiados.
2. **Se for notebook, deixe na tomada.** O Hermit impede o computador de dormir durante a cópia.
3. Clique em **Fazer backup** e aceite a permissão de administrador.
4. **Escolha o disco** de destino. A lista mostra o espaço livre e o sistema de cada disco.
5. **Responda as perguntas**: pastas extras na raiz do `C:` e outros discos que você quer incluir.
6. O Hermit **mede o tamanho** de tudo. Se **não couber**, você pode:
   - escolher outro disco;
   - tirar itens do backup;
   - continuar mesmo assim;
   - cancelar.
7. Confirme. A partir daqui ele roda sozinho.

No final aparece o resumo, e a pasta do backup abre no Explorer:

```
D:\BACKUP_PC\NOME-DO-PC_2026-10-10_15-30\
```

## Restaurar (computador novo)

1. Conecte o HD com o backup e ligue o computador na internet.
2. Clique em **Restaurar backup**. Ele procura o backup em todos os discos e confere se cabe.
3. Escolha **[1] TUDO**. A ordem é:
   1. redes Wi-Fi;
   2. programas (pelo `winget`);
   3. arquivos;
   4. outras pastas;
   5. configurações.
4. Abra o **PROGRAMAS QUE FALTAM INSTALAR.txt** na Área de Trabalho e instale o que faltou.
5. **Reinicie** o computador.

Também dá pra restaurar só uma parte pelo menu, por exemplo só os arquivos.

## Sem o painel

Na pasta `windows/` do projeto:

| Arquivo | O que faz |
|---|---|
| `0-ABRIR-PAINEL.bat` | Abre o painel |
| `1-FAZER-BACKUP.bat` | Vai direto para o backup |
| `2-RESTAURAR-BACKUP.bat` | Vai direto para a restauração |

## Onde ficam as coisas no computador novo

| Do backup | Vai para |
|---|---|
| Área de Trabalho, Documentos, Downloads, Imagens, Músicas, Vídeos, Favoritos | As pastas certas do usuário, inclusive se elas estiverem dentro do OneDrive |
| Pastas do OneDrive antigo | `C:\Users\<você>\OneDrive do computador antigo\`, para não misturar com o OneDrive novo |
| Resto da pasta do usuário | `C:\Users\<você>\` |
| Pastas extras do `C:` | O mesmo lugar (`C:\Projetos` → `C:\Projetos`) |
| Outros discos | O mesmo disco, se existir. Senão, `C:\Restaurado_disco_<letra>` |

Arquivos que já existem e são **mais novos** no computador novo **não são substituídos**.
