# Migrar do Windows para o Linux

Dá pra fazer o backup num computador com **Windows** e restaurar num computador com **Linux**.

## Passo a passo

1. **No Windows:** faça o backup normalmente pelo painel (veja [[Usando no Windows]]). De preferência, use um HD em **exFAT** ou **NTFS**, que os dois sistemas leem.
2. **No Linux:** conecte o HD, abra ele no gerenciador de arquivos e rode:
   ```bash
   bash BackupMigracao.sh
   ```
   Escolha **[2] Restaurar** e depois **[1] TUDO**.

O Hermit percebe sozinho que o backup veio do Windows e avisa.

## O que vem e o que não vem

| Item | Resultado |
|---|---|
| Área de Trabalho, Documentos, Downloads, Imagens, Músicas, Vídeos | **Vem**, cada um para a pasta equivalente do Linux |
| Outras pastas do usuário (ex: `Saved Games`, projetos) | **Vem**, para `~/Arquivos do Windows/` |
| Outros discos do backup | **Vem**, para `~/Arquivos do Windows/Disco <letra>/` |
| Redes Wi-Fi com senha (WPA2, WPA3, abertas) | **Vem**, importadas no NetworkManager |
| Redes Wi-Fi corporativas (login e senha) | Não vem. Configure manualmente |
| Lista de programas do Windows | Vai para a Área de Trabalho, para você procurar as versões de Linux |
| Programas e configurações do Windows (`AppData`) | Não vem. Eles não funcionam no Linux |
| Arquivos inúteis (`desktop.ini`, `Thumbs.db`, atalhos `.lnk`) | São ignorados |

## E do Linux para o Windows?

Não é suportado. O restaurar do Windows recusa backups feitos no Linux, porque programas e configurações não servem lá. Os seus arquivos continuam acessíveis no HD, em:

```
BACKUP_PC\<PC>_<data>\02_Usuarios\<usuário>\Home\
```

É só copiar pelo Explorer. Mas o HD precisa estar em exFAT ou NTFS, porque o Windows não lê ext4.
