# Perguntas Frequentes

### A janela abre e fecha na hora (Windows)
Normalmente foi a **permissão de administrador** que foi recusada, ou que ficou escondida atrás de outra janela. Abra de novo e clique em **Sim**. Se der erro, a janela mostra a mensagem e espera você apertar ENTER. Tudo fica gravado em `windows\ultima-execucao-backup.txt`. No painel, use o botão **Ver registro**.

### "O Windows protegeu o computador"
O `.exe` não é assinado digitalmente. Clique em **Mais informações → Executar assim mesmo**. Veja [[Download e Instalação]].

### O backup diz que não cabe
O Hermit soma 5% + 1 GB de margem de segurança. Quando não cabe, você pode:
- **[1]** escolher outro disco;
- **[2]** tirar itens. Os discos inteiros e as pastas extras costumam ser os maiores;
- **[3]** continuar mesmo assim.

### O HD não aparece na lista (Linux)
Abra o HD no gerenciador de arquivos para ele ser **montado** e rode de novo. O Hermit só enxerga discos montados.

### Alguns arquivos não foram copiados
Quase sempre são arquivos **abertos** por algum programa. Feche tudo e rode o backup de novo: só o que mudou é copiado. A lista completa fica em `00_Info\log-copia.txt`, dentro do backup.

### Arquivos maiores que 4 GB falharam
O HD está em **FAT32**. Formate em **exFAT** (funciona no Windows e no Linux) ou **NTFS**, e faça o backup de novo. **Atenção:** formatar apaga tudo o que está no HD.

### As senhas do navegador não vieram (Windows)
O Windows criptografa essas senhas por computador, então não dá pra levar. Entre na sua conta **Google**, **Microsoft** ou **Firefox** no navegador novo, e as senhas sincronizam.

### Um programa não foi reinstalado
Ele não está no `winget` (Windows) ou nos repositórios da sua distribuição (Linux). Está listado no **PROGRAMAS QUE FALTAM INSTALAR.txt** da Área de Trabalho. Baixe pelo site do programa.

### Posso restaurar só uma parte?
Pode. No menu da restauração, escolha só **arquivos**, só **Wi-Fi**, só **programas** etc.

### Posso usar o computador durante o backup?
Pode, mas é melhor não abrir programas, porque arquivos abertos podem não ser copiados. O Hermit impede o computador de dormir até terminar.

### Rodei o backup duas vezes. E agora?
Cada backup fica numa pasta própria, com data e hora. A restauração deixa você escolher qual usar. Os antigos podem ser apagados pelo Explorer ou pelo gerenciador de arquivos.

### Onde o `.exe` portátil guarda os arquivos?
Em `%LOCALAPPDATA%\Hermit\<versão>`. Pode apagar essa pasta quando quiser: ela é recriada na próxima vez que o `.exe` for aberto.
