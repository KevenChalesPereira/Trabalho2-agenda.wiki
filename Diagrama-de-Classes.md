```mermaid
classDiagram
note for Carro "tipo_car, con_eta e con_gas são propriedades do C#"
namespace Trabalho2{
   
    class Program {
        - carro: Carro
        - calculo: Calc
        - home: int
       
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
* editar( string n_nome, string n_telefone) :: void
 Método responsável por editar os dados de um contato, permitindo que o usuário altere suas informações.
* excluir(string: nome, string: telefone, ) :: void
 Método responsável por editar os dados de um contato, permitindo que o usuário altere suas informações.

**Entradas:**

* nome: o nome de um contato.

* telefone: o número de um contato.

**Retorno:**

* O método não possui retorno.

* excluir() :: void
 Método que exclui um contato.

**Entradas:**

* O método não possui entradas.

**Retorno:**

* O método não possui retorno.