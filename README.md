JavaFarm - Simulador de Fazenda
O JavaFarm é um jogo de simulação de fazenda desenvolvido como parte da disciplina de Programação Orientada a Objetos no Senac. O objetivo central do projeto é gerenciar o plantio, crescimento e colheita de produtos agrícolas para preencher a capacidade de um celeiro.

🚀 Funcionalidades
Ciclo de Cultivo: Plantio de batatas, cenouras e morangos em terrenos específicos.
Sistema de Crescimento: Cada produto possui um ciclo de vida e tempo de crescimento, evoluindo por quatro estágios de tamanho.
Gestão de Estoque: Um celeiro com capacidade limitada que armazena os produtos colhidos e fornece sementes para novos plantios.

Regras de Negócio:
A colheita só é permitida quando o produto atinge o tamanho máximo (4).
Cada colheita bem-sucedida adiciona 2 unidades ao celeiro.
O plantio consome 1 unidade do estoque do celeiro.

🛠️ Arquitetura e Conceitos de POO
O projeto foi estruturado seguindo rigorosamente os princípios da POO, conforme o diagrama de classes fornecido:

1. Classes de Entidade (Produtos)
As classes Batata, Cenoura e Morango representam os itens cultiváveis.
Atributos: tamanho, tempoDeVida e tempoDeCrescimento.
Encapsulamento: Uso de métodos como crescer() e podeColher() para controlar o estado interno do objeto.

2. Gestão de Terreno e Fazenda
Terreno: Representa uma unidade do mapa que pode estar ocupada ou livre.
Fazenda: Atua como o orquestrador principal, gerenciando uma lista de terrenos (grade de 13x13) e o celeiro.

4. Tratamento de Exceções
O sistema prevê o lançamento de exceções em situações críticas:
Celeiro Cheio: Ao tentar armazenar produtos além da capacidade máxima.
Estoque Insuficiente: Ao tentar consumir/plantar um item que não está disponível no celeiro.

💻 Tecnologias Utilizadas
Linguagem: Java
Paradigma: Orientação a Objetos

Como Executar (Exemplo)
Clone o repositório: git clone https://github.com/seu-usuario/javafarm.git
Importe o projeto na sua IDE favorita (IntelliJ, Eclipse ou VS Code).
Execute a classe principal para iniciar a interface da fazenda.
