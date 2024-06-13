```mermaid
classDiagram
namespace Trabalho2{
   
    class Program {
        - separador: char
        - lista_contatos: List<Contatos>
        - lista_temp1: List<string>
        - lista_temp2: List<string>
        - lista_numeros: List<string>
        - escolha_menu: int
        - menu_dig: string
        - Contato: c
        - nome: string
        - em: string
        - num: string
        - add_nv: string
        - editar_c: contato
        - contato_ed: string
        - posicao: int
        - tem:int
        - indice: int
        - tel_indice: string
        - tel_ed: string
        - contato_ex1: string
        - excluiu: contato
        

        + Main(args: string[]): void
    }
    
    class Contato {
        - nome: string 
        - email: string
        - telefone: List<string>

        - excluir(nome: string, email: string, telefone: List<string>)::void
    }
 }
```

# Pacotes
## Trabalho2
Agrupa todas as classes do projeto.
# Classes
## Program
Classe Padrão dos sistemas, responsável pela inicialização do sistema.

### Métodos:
* Main(args: string[]) :: void
Método que inicia o sistema, precede todos outros métodos.

## Contatos
Classe que armazena os dados de cada contato.

### Métodos:
* excluir() :: void
 Método que exclui um contato.

**Entradas:**

* O método não possui entradas.

**Retorno:**

* O método não possui retorno.