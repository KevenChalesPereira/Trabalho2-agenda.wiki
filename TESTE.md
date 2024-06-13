```mermaid
sequenceDiagram
    participant User
    participant Program
User -> Main : Inicia o programa
User -> Main : Seleciona "Editar número (2)"
Main -> contato_existe : Verifica se o contato existe
contato_existe --> Main : Resultado da verificação
Main -> escrever_arquivo : Escreve o contato atualizado no arquivo
escrever_arquivo --> Main : Confirmação da escrita

```