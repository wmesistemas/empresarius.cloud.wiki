O QUE É O WOOCOMMERCE?
Woocommerce <woocommerce.com> é uma extensão da plataforma de sites chamada Wordpress <wordpress.org>. Muitas agências de marketing optam por trabalhar com a plataforma Wordpress por ela ser gratuita e possuir layouts de sites prontos, além de centenas de extensões que permitem adicionar recursos ao site. O Woocommerce é uma extensão que transforma o site em um e-commerce de vendas.
Sendo assim, quando um usuário solicitar integração com o Woocommerce significa que ele possui um site que foi desenvolvido na plataforma Wordpress e, neste sentido, para realizarmos a configuração da integração serão necessários o endereço do site, um usuário e a senha de acesso ao painel de administração.
 
Essa é uma imagem do Painel de Controle do Wordpress. Em geral o endereço para acessá-lo é www.enderecodosite/wp-admin. Todo o processo de integração entre Cloud e Woocommerce se resume ao menu WooCommerce.
O QUE O USUÁRIO DEVE ESPERAR DA INTEGRAÇÃO 
O objetivo exclusivo da integração é evitar que o usuário tenha que redigitar no Empresarius Cloud uma venda realizada em sua loja virtual. Quando uma venda é realizada na loja virtual, é recebida no Cloud como um Pedido de Venda. Além disso, o cadastro do Cliente deste pedido também é importado.
INFORMAÇÕES IMPORTANTES
•	A integração NÃO enviará o cadastro dos Produtos para a loja Virtual;
•	Os Produtos deverão ser cadastrados diretamente no painel de administração da loja virtual;
•	O preço de venda dos itens será informado no cadastro do produto no painel de administração da loja virtual;
•	As condições de pagamento também devem ser cadastradas no painel de administração do site;
•	Os Clientes NÃO são enviados para a loja virtual e deverão ser cadastrados: a) no momento da compra ou, b) pelo Painel de Administração da loja virtual.

RESUMO DO PROCESSO DE CONFIGURAÇÃO DA INTEGRAÇÃO:
 
CONFIGURANDO A INTEGRAÇÃO:
NO PAINEL DE ADMINISTRAÇÃO DA LOJA VIRTUAL:
- Acesse o menu WooCommerce \ Configurações;
- Clique na guia Avançado \ API REST;
- Clique na opção Adicionar Chave;
- Em Descrição informe Empresarius Cloud e em Permissões Ler/Escrever;
- Clique em Gerar uma chave de API.
 
Atenção: serão geradas as chaves Costumer Key e Consumer Secret. Copie ambas e salve em um arquivo txt na pasta do cliente pois não será possível visualizá-las novamente.
 
NO EMPRESARIUS CLOUD:
- Acesse o menu Lojas Virtuais \ Configurações;
- Clique na guia WOOCOMMERCE;
- Informe a Consumer Key e a Consumer Secret que você gerou no painel de administração da loja virtual;
- Informe a URL (endereço) do site e o Código da Loja (apenas se o site for um portal com várias empresas);
- Selecione os Usuários Cloud que deverão receber notificação de novos pedidos.
 
Em Padrões devem ser informados a Natureza de Operação, Centro de Custo e Vendedor aos quais serão vinculados os Pedidos de Venda recebidos no sistema. Planeje junto com o usuário qual será sua dinâmica de trabalho. Ao término clique em Salvar.
 
CONFIGURANDO STATUS, CONDIÇÕES DE PAGAMENTO E PRODUTOS:
A integração WooCoomerce – Empresarius Cloud trabalha com a lógica de relacionamento entre os itens da loja virtual e os do sistema. Neste sentido o usuário deverá indicar quais são os itens equivalentes a loja virtual no sistema. Então, por exemplo, se na Loja Virtual há um produto chamado VAGEM HOLANDESA KG, será necessário indicar qual é o produto equivalente a esse no Empresarius Cloud. Sendo assim note que não é necessário que um Produto, um Status de Pedido ou uma Condição de Pagamento tenham exatamente a mesma descrição tanto na loja quanto no sistema. No exemplo citado acima (VAGEM HOLANDESA KG) a descrição do produto no sistema pode ser apenas VAGEM e, assim, quando um pedido for importado o sistema saberá de qual item se trata. Em resumo: a integração usa uma lógica “DE-PARA” na qual DE é a origem (loja Virtual) e PARA o destino (Cloud), relacionando Produtos, Condições de Pagamento e Status.
PARAMETRIZANDO OS STATUS DOS PEDIDOS:
- No Empresarius Cloud acesse o menu Integrações \ WooCommerce \ Status;
- A esquerda será apresentada uma lista de Status que estão cadastrados no Painel de Administração da Loja Virtual. Para cada Status deve ser indicado o status equivalente no Empresarius Cloud. Desta forma, quando um Pedido tiver seu status alterado, tanto o sistema quanto a loja virtual compartilharão essa informação. Ao mudar o status de um pedido no sistema, ele será mudado também na loja virtual; e ao mudar o status na loja virtual ele também será alterado no sistema.
POSSÍVEIS DÚVIDAS SOBRE O STATUS:
Se o usuário quiser alterar ou criar um novo Status no site, ele deve criar esse status pelo Cloud?
Não. O Status deve ser cadastrado primeiramente no Painel de Administração da Loja Virtual e, posteriormente, ser cadastrado ou ter seu status equivalente indicado nessa janela de Status WooCommerce. O cadastro de status no Painel de Administração do Site é de responsabilidade do administrador da loja e nosso papel é apenas demonstrar como cadastrar/apontar o status equivalente no Cloud.
PARAMETRIZANDO AS CONDIÇÕES DE PAGAMENTO
- No Empresarius Cloud acesse o menu Integrações \ WooCommerce \ Condições de Pagamento;
- Assim como no caso dos status, à esquerda será apresentada uma lista de Condições de Pagamento que estão cadastrados no Painel de Administração do Site. Para cada Condição de Pagamento deve ser indicada uma condição equivalente no Cloud. 
 
POSSÍVEIS DÚVIDAS SOBRE AS CONDIÇÕES DE PAGAMENTO:
Se o usuário quiser alterar ou criar uma nova Condição de Pagamento no site, ele deve criar essa condição pelo Cloud?
Não. Assim como no caso do Status, a Condição deve ser cadastrada primeiramente no Painel de Administração da Loja Virtual e, posteriormente, ser cadastrada ou ter sua condição equivalente indicada nessa janela de Condições de Pagamento WooCommerce. O cadastro de Condições no Painel de Administração do Site é de responsabilidade do administrador da loja e nosso papel é apenas demonstrar como cadastrar/apontar a condição equivalente no Cloud.
Se o usuário alterar a Condição de Pagamento de um Pedido diretamente no Cloud, essa mudança ocorrerá no pedido da Loja Virtual?
Não. O sistema segue a lógica de que o pagamento já foi realizado e por isso não irá alterar a Condição de Pagamento na Loja Virtual.
PARAMETRIZANDO OS PRODUTOS:
- No Empresarius Cloud acesse o menu Integrações \ WooCommerce \ Produtos;
- A esquerda será apresentada a lista de Produtos e seus Preços cadastrados no Painel de Administração do Site. Para cada Produto deve ser indicado o produto equivalente no Empresarius Cloud.
 
POSSÍVEIS DÚVIDAS SOBRE O CADASTRO DE PRODUTOS:
O usuário pode cadastrar Produtos pelo Cloud?
Não. Os Produtos devem ser cadastrados um a um diretamente pelo Painel de Administração da Loja Virtual.
Se o usuário quiser alterar o Preço de Venda de um Produto ele deve alterar pelo Cloud?
Não. O Preço de Venda apresentado aos compradores será o informado no Cadastro do Produto no Painel de Administração da Loja Virtual. Todas as informações referentes ao site devem ser alteradas no Painel de Administração da Loja Virtual.
Qual será a Descrição do Produto impressa na Nota Fiscal gerada pelo sistema? 
Será a Descrição do Produto informada no cadastro do produto no Empresarius Cloud. Sendo assim, caso o usuário queira que a Nota Fiscal saia com as descrições dos produtos exatamente iguais a Loja Virtual, terá que ajustar as descrições no Cadastros de Produtos do Cloud.
O que acontecerá se for vendido na Loja Virtual um Produto não cadastrado no Empresarius Cloud?
O download do pedido será rejeitado e o usuário precisará: 1) cadastrar o produto no sistema; 2) relacionar o produto do sistema com o da Loja Virtual (tela Produtos WooCommerce) e, 3) importar o pedido novamente na tela de Pedidos WooCommerce.
O saldo em estoque do sistema é enviado para a Loja virtual?
Não.
RECEBENDO AS VENDAS DA LOJA VIRTUAL NO EMPRESARIUS CLOUD
As vendas realizadas a partir da Loja Virtual serão recepcionadas como Pedidos no Empresarius Cloud. 
•	Caso não haja nenhuma rejeição elas serão apresentadas diretamente na Listagem dos Pedidos (menu Vendas \ Pedidos);
•	Caso haja alguma rejeição (por falta de relacionamento de um Produto ou Condição de Pagamento, por exemplo) ela será recepcionada no menu Lojas Virtuais \ WooCommerce \ Pedidos . 

 
Note que na imagem acima o Pedido 5899 foi rejeitado porque o Produto VAGEM HOLANDESA KG não foi localizado no Empresarius Cloud. Neste caso o usuário deverá realizar o relacionamento deste produto no menu Integrações \ WooCommerce \ Produtos. Após realizar o relacionamento será necessário retornar a janela de pedidos WooCommerce e no menu ao lado do pedido rejeitado clicar em Importar.

 
Logo após o ajuste e a importação o pedido constará na Listagem dos Pedidos.
 

Outro tipo de rejeição que pode ser comum é a falta de relacionamento das Condições de Pagamento.
 
Neste caso o usuário deverá acessar o menu Integrações \ WooCommerce \ Condições de Pagamento, realizar o relacionamento da condição rejeitada e, posteriormente, retornar à janela de Pedidos WooCommerce e Importar o pedido.
