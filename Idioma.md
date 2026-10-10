# Idioma

O Hermit funciona em **português** e **inglês**: no painel, nos scripts, nos menus e nas mensagens.

## Como trocar

| Onde | Como |
|---|---|
| **Painel do Windows** | Botão **PT \| EN** no canto superior. A troca é na hora |
| **Menu do Linux** | Opção **[5]** do `BackupMigracao.sh` |
| **Scripts do Windows** | `backup.ps1 -Idioma en` / `restaurar.ps1 -Idioma pt` |
| **Scripts do Linux** | `bash backup.sh --idioma en` / `bash restaurar.sh --idioma pt` |

## Qual idioma é usado

O Hermit procura nesta ordem:

1. o idioma pedido na linha de comando (`-Idioma` / `--idioma`);
2. a variável de ambiente `BM_IDIOMA`;
3. a **última escolha salva**:
   - Windows: `%LOCALAPPDATA%\BackupMigracao\idioma.txt`;
   - Linux: `~/.config/backup-migracao/idioma`;
4. o **idioma do sistema**: português se o sistema estiver em português, inglês nos outros casos.

A escolha feita no painel vale também para os scripts de backup e restauração que ele abre.

## Backups entre idiomas

As pastas dentro do backup (`00_Info`, `02_Usuarios`…) têm o **mesmo nome nos dois idiomas**. Então um backup feito em inglês restaura normalmente em português, e vice-versa.

O que muda com o idioma são só os arquivos criados para você ler:

| Português | Inglês |
|---|---|
| `PROGRAMAS QUE FALTAM INSTALAR.txt` | `PROGRAMS TO INSTALL MANUALLY.txt` |
| `Arquivos do Windows/` | `Windows files/` |
| `RESUMO.txt` com o texto em português | `RESUMO.txt` com o texto em inglês |
