User -> Main : Inicia o programa
User -> Main : Seleciona "Adicionar novo número (1)"
Main -> contato_existe : Verifica se o contato já existe
contato_existe --> Main : Resultado da verificação
Main -> escrever_arquivo : Escreve o contato no arquivo
escrever_arquivo --> Main : Confirmação da escrita