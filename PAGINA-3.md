# :mag: Funcionalidades
Vamos explorar as funcionalidades presentes no projeto

# :point_right: Cadastro de Produtos:
 A classe Produto possui atributos para armazenar informações sobre produtos, como nome, preço e quantidade em estoque. Além disso, são fornecidos getters e setters para acessar e modificar esses atributos, o que permite cadastrar e atualizar produtos.

# :point_right: Cadastro de Fornecedores:
 A classe Fornecedor também possui atributos para armazenar informações sobre fornecedores, como nome e contato, e métodos getters e setters para acessar e modificar esses atributos, o que permite cadastrar e atualizar fornecedores.

# :point_right: Registro de Pedidos:
 A classe Pedido é responsável por representar pedidos e possui uma lista de itens de pedido (classe ItemPedido) que podem ser adicionados usando o método adicionarItem(ItemPedido item). Isso permite registrar pedidos associando produtos a serem adquiridos e suas quantidades.

# :point_right: Cálculo do Total do Pedido:
 A classe Pedido possui o método calcularTotal(), que calcula o valor total de um pedido somando os preços dos produtos incluídos no pedido. Isso permite calcular o custo total de um pedido.

# :point_right: Gestão de Estoque:
 A classe Estoque é responsável por gerenciar o estoque de produtos. Ela possui métodos como adicionarProduto(Produto produto), removerProduto(Produto produto), buscarProduto(int id) e atualizarQuantidade(int id, int quantidade) que permitem adicionar produtos ao estoque, remover produtos, buscar produtos com base em seu ID e atualizar a quantidade disponível no estoque.

# :point_right: Interação com o Usuário:
 O método estático main da classe MercadoApp serve como ponto de entrada do programa e permite a interação com o usuário, ele pode ser usado para criar instâncias das classes, interagir com o usuário para adicionar produtos ao estoque, criar pedidos, realizar cálculos, manipular o estoque e exibir informações ao usuário.
Além disto o nosso projeto conta com uma interface gráfica que facilita o uso por parte do usuário.
