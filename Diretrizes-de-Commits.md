## Objetivo
Esse documento tem como objetivo criar uma padronização no envio de commits para o repositório.

## Diretrizes
### Gerais
1. Antes de realizar qualquer alteração no repositório local, obter as atualizações do repositório distribuído.  
Comando no bash: `git pull origin <nome da branch>`
2. Não colocar acentuação nas mensagens de commit. 
3. É opcional inserir uma descrição para um commit, além da sua mensagem.  
Comando no bash: `git commit -m <Mensagem do Commit> -m <Descrição OPCIONAL do Commit>`
4. Ao atualizar um artefato de documentação (documento de visão, regras de negócio, etc) padronizar o commit da seguinte forma: `Versão <número da versão> <Nome do Documento>`  
Exemplo: `Versao 0.005 Documento de Visao`

### Target Process
1. Para vincular os commits a algum item no Target Process, a mensagem do commit deve ter a seguinte configuração:  
`#<ID do item> comment: Mensagem`  
Exemplo: `git commit -m "#207 comment: Configuracao DAO" `
