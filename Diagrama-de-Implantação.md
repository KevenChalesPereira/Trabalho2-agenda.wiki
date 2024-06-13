![Diagrama de Implantação](https://github.com/KevenChalesPereira/Trabalho2-agenda/assets/132583068/7d796ec2-9a6f-4464-9fac-221c33e1a465)

graph TD;
    PC[Computador Pessoal] --> |Executa| App[Aplicação de Agenda de Contatos]
    App --> |Lê/Escreve| File[contacts.txt (Arquivo de Texto)]

    subgraph Descrição
        PC[Computador Pessoal] --> |Executa| App[Aplicação de Agenda de Contatos]
        App --> |Lê/Escreve| File[contacts.txt (Arquivo de Texto)]
    end

O diagrama de implantação descreve a configuração física dos componentes de software e hardware do sistema. Ele mostra como os diferentes elementos do sistema estão distribuídos e interconectados em um ambiente físico. Para o sistema de agenda de contatos que você está desenvolvendo, o diagrama de implantação será relativamente simples, pois envolve um único software executado em um computador pessoal e um arquivo de texto usado para armazenar os contatos.

