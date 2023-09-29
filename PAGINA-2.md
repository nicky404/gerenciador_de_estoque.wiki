# :mag: Estrutura do Projeto
Vamos explorar a estrutura do projeto que demonstra como essa solução é implementada:

# :point_right: Classe Produto:
 - Atributos:
 - id: Um número inteiro que serve como identificação única para cada
produto no sistema.
 - nome: Uma sequência de caracteres que armazena o nome do produto.
 - preço: Um número decimal que indica o preço do produto.
 - quantidadeEmEstoque: Um número inteiro que mostra a quantidade
disponível desse produto em estoque.

 - Métodos:
 - Getters e setters para cada atributo:
 - getId(): int: Retorna o ID do produto.
 - setId(int id): Define o ID do produto.
 - getNome(): String: Retorna o nome do produto.
 - setNome(String nome): Define o nome do produto.
 - getPreco(): double: Retorna o preço do produto.
 - setPreco(double preco): Define o preço do produto.
 - getQuantidadeEmEstoque(): int: Retorna a quantidade em estoque do
produto.
 - setQuantidadeEmEstoque(int quantidade): Define a quantidade em
estoque do produto.
 # :point_right: Classe Fornecedor:
 - Atributos:
 - id: Um número inteiro que serve como identificação única para cada
fornecedor.
 - nome: Uma sequência de caracteres que armazena o nome do
fornecedor.
 - contato: Uma sequência de caracteres que armazena informações de
contato para o fornecedor, como um número de telefone ou endereço de e- mail.
- Métodos:
 - Getters e setters para cada atributo
: - getId(): int: Retorna o ID do fornecedor.
 - setId(int id): Define o ID do fornecedor.
 - getNome(): String: Retorna o nome do fornecedor.
 - setNome(String nome): Define o nome do fornecedor.
 - getContato(): String: Retorna as informações de contato do fornecedor.
 - setContato(String contato): Define as informações de contato do
fornecedor. 
# :point_right: Classe ItemPedido:
 - Atributos:
 - produto: Uma instância da classe Produto, representando o produto
associado a este item do pedido.
 - quantidade: Um número inteiro que indica a quantidade desse produto
incluída no pedido.
 - Métodos:
 - Getters e setters para cada atributo:
 - getProduto(): Produto: Retorna o produto associado a este item do
pedido (uma instância da classe Produto).
 - setProduto(Produto produto): Define o produto associado a este item do
pedido.
 - getQuantidade(): int: Retorna a quantidade do produto incluída no pedido.
 - setQuantidade(int quantidade): Define a quantidade do produto incluída
no pedido. 
 # :point_right: Classe Pedido:
 - Atributos:
 - id: Um número inteiro que identifica de forma única cada pedido.
 - data: Uma data que registra quando o pedido foi feito.
 - itens: Uma lista de instâncias da classe ItemPedido, que representa os
produtos incluídos neste pedido.
- Métodos:
 - adicionarItem(ItemPedido item): Este método permite adicionar um item
ao pedido, especificando um objeto ItemPedido para adicionar à lista de itens
do pedido.
 - calcularTotal(): double: Este método calcula o valor total do pedido
somando os preços de todos os itens no pedido e retorna esse valor como
um número decimal.
 # :point_right: Classe Estoque:
 - Atributos:
 - produtos: Uma lista que armazena instâncias da classe Produto, representando os produtos disponíveis no estoque.
 - Métodos: - adicionarProduto(Produto produto): Este método permite adicionar um
produto à lista de produtos em estoque.
 - removerProduto(Produto produto): Este método permite remover um
produto da lista de produtos em estoque.
 - buscarProduto(int id): Produto: Este método recebe um ID de produto
como entrada e retorna a instância correspondente da classe Produto.
 - atualizarQuantidade(int id, int quantidade): Este método permite atualizar
a quantidade disponível de um produto no estoque com base no ID do
produto.
 Esses getters e setters permitem acessar e modificar os atributos das
classes, tornando o sistema de controle de estoque flexível e capaz de
gerenciar informações sobre produtos, fornecedores, pedidos e estoque de
maneira eficaz. Eles são essenciais para a interação e manipulação de dados
no sistema. 
# :point_right: Classe MercadoApp:
 - Métodos estáticos:
 - main(String[] args): void: Este é um método estático especial que serve
como o ponto de entrada do programa. Quando o programa é iniciado, o
sistema primeiro executa o método main. Ele recebe um parâmetro args, que
é um array de strings que pode ser usado para passar informações ao
programa a partir da linha de comando. O método main é responsável por orquestrar a execução do programa,
incluindo a criação de objetos das outras classes, a interação com o usuário
e a execução das funcionalidades do sistema. Aqui estão algumas das ações
que podem ser realizadas no método main:
 - Criar instâncias das classes Produto, Fornecedor, ItemPedido, Pedido e
Estoque para representar os elementos do sistema. - Interagir com o usuário para adicionar produtos ao estoque, criar pedidos, associar produtos a fornecedores, etc.
 - Realizar cálculos, como calcular o total de um pedido.
 - Manipular o estoque, como adicionar ou remover produtos.
 - Exibir informações ao usuário, como listar produtos em estoque ou
mostrar detalhes de um pedido. Basicamente, o método main é o cérebro do programa e coordena todas
as operações que o sistema pode realizar. Ele permite que o usuário interaja
com o sistema e realize tarefas relacionadas ao controle de estoque de peças
em uma oficina fictícia.
