# Tratamento de exceções 
# :question: O que é tratamento de exceções ?
O tratamento de exceções em Java refere-se ao processo de lidar com exceções ou erros que podem ocorrer durante a execução de um programa Java. Erros e exceções são situações anormais que podem ocorrer durante a execução de um programa e podem interromper o fluxo normal de execução. O tratamento de exceções permite que o programa lide com essas situações de forma controlada, evitando que o programa pare abruptamente.

Em Java, o tratamento de exceções é geralmente realizado usando as estruturas try, catch e finally. Aqui está uma breve descrição de como essas estruturas funcionam:

- :star: try: O bloco try é usado para envolver o código onde podem ocorrer exceções. O código dentro do bloco try é monitorado quanto a exceções.

- :star: catch: O bloco catch é usado para capturar exceções que são lançadas dentro do bloco try. Você pode ter vários blocos catch para lidar com diferentes tipos de exceções. Quando uma exceção ocorre, o Java procura o bloco catch correspondente ao tipo de exceção lançada e executa o código dentro desse bloco.

- :star: finally: O bloco finally é opcional e é usado para conter código que deve ser executado, independentemente de uma exceção ter ocorrido ou não. Isso é útil para ações de limpeza ou encerramento de recursos, como fechar arquivos ou conexões de banco de dados.

# Tratamento de exceções utilizado no projeto
- OficinaApp:
O programa começa na função main, que é o ponto de entrada do programa Java.

Dentro do bloco try, há um loop que percorre os diferentes estilos de interface do usuário (look and feel) disponíveis no sistema. Este loop procura por um estilo de interface chamado "Windows" e, quando o encontra, configura o estilo de interface do programa para ser igual ao estilo "Windows".

Cada bloco catch lida com exceções que podem ocorrer ao tentar configurar o estilo de interface. Estas exceções são:

- ClassNotFoundException: Lançada se a classe do estilo de interface especificado não for encontrada.
- InstantiationException: Lançada se ocorrer um erro ao criar uma instância do estilo de interface.
- IllegalAccessException: Lançada se ocorrer um erro de acesso ao tentar configurar o estilo de interface.
- UnsupportedLookAndFeelException: Lançada se o estilo de interface especificado não for suportado.

Após configurar o estilo de interface (ou se ocorrer uma exceção, independentemente disso), o código cria uma instância da classe Login e a torna visível. Isso provavelmente está relacionado à interface de login do programa.

Em resumo, o código é responsável por configurar o estilo de interface com base no sistema operacional (no caso, "Windows") e, em seguida, abrir uma janela de login (Login) para o usuário. Ele também lida com possíveis exceções que podem ocorrer durante o processo de configuração da interface.

# Conexao:
- public interface Conexao: Esta linha declara a interface chamada "Conexao." Interfaces em Java são usadas para definir um contrato que as classes devem seguir. As classes que implementam uma interface devem fornecer implementações para todos os métodos declarados na interface.

- public Connection obterConexao() throws SQLException;: Esta linha declara um método na interface chamado "obterConexao." Este método não possui corpo (ou seja, não tem implementação real) porque é uma interface. Ele especifica que qualquer classe que implemente a interface "Conexao" deve fornecer uma implementação para este método.

- public: Este método é público e pode ser acessado de fora da classe que o implementa.
Connection: O tipo de retorno do método é "Connection," que geralmente representa uma conexão com um banco de dados. Isso indica que a implementação do método deve retornar um objeto do tipo "Connection."
- obterConexao(): Este é o nome do método.
- throws SQLException: O método declara que ele pode lançar uma exceção do tipo "SQLException." Isso significa que quem chamar esse método deve lidar com essa exceção ou lançá-la novamente. 

Portanto, essa interface "Conexao" define um contrato que qualquer classe que a implementar deve fornecer uma implementação para o método "obterConexao" que retorna uma conexão com o banco de dados (representada por um objeto "Connection") e pode lançar uma exceção "SQLException" ao fazer isso. Isso é comumente usado em aplicações Java que interagem com bancos de dados para obter conexões com o banco de dados de maneira padronizada.

# ConexaoMysql:

- throws SQLException: A declaração throws SQLException na assinatura do método indica que o método pode lançar uma exceção do tipo SQLException. Isso é uma parte importante da documentação do método, informando aos usuários do método que eles devem estar preparados para lidar com essa exceção ao chamar o método.

O bloco de código dentro do método lida implicitamente com exceções, mas não as trata diretamente. Em vez disso, ele pode gerar uma exceção do tipo SQLException se algo der errado ao tentar obter a conexão com o banco de dados usando a linha:

# LoginController:

- private void sair(): Este é um método de acesso privado chamado sair(). Como ele é privado (private), só pode ser chamado dentro da classe onde foi definido e não pode ser acessado de fora.

- throw new UnsupportedOperationException("Not supported yet.");: Esta linha de código está lançando uma exceção do tipo UnsupportedOperationException. Isso é feito usando a palavra-chave throw. A exceção é criada com uma mensagem de erro associada a ela, que é "Not supported yet." (Não suportado ainda, em tradução livre).

- A classe UnsupportedOperationException é usada em Java para indicar que uma operação não é suportada ou não implementada em uma determinada situação. 

Esse tipo de construção é frequentemente usado como um marcador temporário para indicar que um método precisa ser implementado no futuro. Quando um programa chama esse método, ele gerará essa exceção para alertar que a funcionalidade não está disponível no momento. Os desenvolvedores podem então trabalhar na implementação adequada da função de saída.

# FornecedoresDAO
# ProdutoDAO
# UsuarioDAO

- O try foi utilizado no contexto, de que se algum usuário tentar atualizar uma parte da tebela que esteja em branco, ela exibira um erro já programado e voltara para que o usuário  posssa colocar um item.

