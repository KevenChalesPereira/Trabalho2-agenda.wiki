| RF06                                               |         Menu Principal                                                |
|----------------------------------------------------|------------------------------------------------------------|
| **Descrição**                                      | Exibir o menu principal com todas as opções disponíveis.                     |
| **Entradas**                                       | Nenhuma. |
| **Origem**                                         | Este requisito é executado sempre que o programa é iniciado ou o usuário retorna ao menu principal. |
| **Saída**                                          | Exibe o menu principal com as opções disponíveis para o usuário. |
| **Destino**                                        | Dependendo da escolha do usuário, redireciona para a funcionalidade selecionada ou permanece no menu principal. |
| **Ação**                                           | Ao iniciar o programa ou após a execução de uma funcionalidade, deve exibir o menu principal com as opções de "Criar Contato", "Editar Contato", "Buscar Contato", "Excluir Contato" e "Sair". O usuário pode selecionar qualquer uma das opções para continuar. |
| **Pré-condição**                                   | O programa deve estar iniciado. |
| **Pós-condição**                                   | O menu principal deve ser exibido após cada operação ou ao iniciar o programa. |
| **Efeitos colaterais**                             | Nenhum. |

**Diagrama de Sequência - Menu Principal**

```mermaid
sequenceDiagram
    participant User
    participant Program
    Program->>User: exibirMenuPrincipal()
    User->>Program: selecionarOpcao(opcao)
    alt opcaoCriarContato()
        Program->>Program: redirecionarParaCriarContato()
    else opcaoEditarContato()
        Program->>Program: redirecionarParaEditarContato()
    else opcaoBuscarContato()
        Program->>Program: redirecionarParaBuscarContato()
    else opcaoExcluirContato()
        Program->>Program: redirecionarParaExcluirContato()
    else opcaoSair()
        Program->>Program: redirecionarParaSair()
    end
```

O diagrama de sequência para a funcionalidade "Menu Principal" ilustra o processo em que o programa exibe o menu principal para o usuário através da função exibirMenuPrincipal(). O usuário então seleciona uma opção com selecionarOpcao(opcao). Dependendo da escolha do usuário, o programa redireciona para a funcionalidade correspondente: redirecionarParaCriarContato() para criar contato, redirecionarParaEditarContato() para editar contato, redirecionarParaBuscarContato() para buscar contato, redirecionarParaExcluirContato() para excluir contato, ou redirecionarParaSair() para sair do programa. Este fluxo permite ao usuário navegar facilmente entre as diferentes funcionalidades da agenda.
