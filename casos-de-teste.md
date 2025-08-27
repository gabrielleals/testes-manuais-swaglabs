| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT01 | Login com credenciais válidas |

| **Pré-condições**                            |
| :------------------------------------------- |
| O usuário deve estar na página de login do Swag Labs. |

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que estou na página de login   |
| **QUANDO** eu preencho o usuário com "standard_user" e a senha com "secret_sauce"                  |
| **E** clico no botão de login                                                  |
| **ENTÃO** devo ser redirecionado para a página de inventário |
| **E** devo ver os produtos disponíveis                      |                               

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O usuário é redirecionado para a página de inventário (https://www.saucedemo.com/v1/inventory.html). <br> 2. A lista de produtos é exibida na tela. |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Login com sucesso](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT01.gif)|

___

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT02 | Login com credenciais inválidas |

| **Pré-condições**                            |
| :------------------------------------------- |
| O usuário deve estar na página de login do Swag Labs. |

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que estou na página de login   |
| **QUANDO** eu preencho o usuário com "usuario_inexistente" e a senha com "senha_errada"                  |
| **E** clico no botão de login                                                  |
| **ENTÃO** devo ver uma mensagem de erro informando credenciais inválidas |

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O usuário permanece na página de login. <br> 2. Uma mensagem de erro é exibida na tela, informando credenciais inválidas. Exemplo: "Epic sadface: Username and password do not match any user in this service."|

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Credenciais inválidas](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT02.gif)|

___

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT03 | Logout bem-sucedido |

| **Pré-condições**                            |
| :------------------------------------------- |
| O usuário deve estar logado no Swag Labs como standard_user.|

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que estou logado como "standard_user"   |
| **QUANDO** eu clico no menu de navegação                |
| **E** clico no botão de logout                                                  |
| **ENTÃO** devo retornar à página de login |


| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O usuário é redirecionado para a página de login (https://www.saucedemo.com/v1/index.html). |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Logout com sucesso](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT03.gif)|

---

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT04 | Exibição de produtos na página de inventário |

| **Pré-condições**                            |
| :------------------------------------------- |
| O usuário deve estar logado no Swag Labs como standard_user. |

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que estou logado como "standard_user"  |
| **QUANDO** estou na página de inventário                 |
| **ENTÃO** devo ver uma lista de produtos com nome, imagem, preço e botão "ADD TO CART"|

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. A página exibe uma lista de produtos.<br> 2. Cada produto na lista contém:<br>• Um nome<br>• Uma imagem<br>• Um preço<br>• Um botão ADD TO CART |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Exibição de produtos](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT04.gif)|

___

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT05 | Adicionar um item ao carrinho com sucesso |

| **Pré-condições**                            |
| :------------------------------------------- |
| • Estar logado como standard_user<br> • Estar na página de inventário|

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que estou logado como "standard_user"  |
| **E** estou na página de inventário                  |
| **QUANDO** clico no botão "ADD TO CART" de um produto                               |
| **ENTÃO** o botão muda para "REMOVE" |
| **E** o ícone do carrinho exibe "1"   |         

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O texto do botão no produto muda para REMOVE.<br> 2. O ícone do carrinho de compras exibe o número 1. |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Adicionar item no carrinho](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT05.gif)|

___

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT06 | Visualizar item no carrinho após adicionar |

| **Pré-condições**                            |
| :------------------------------------------- |
| Um produto deve ter sido adicionado ao carrinho de compras. |

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que adicionei um produto ao carrinho  |
| **QUANDO** clico no ícone do carrinho              |
| **ENTÃO** sou redirecionado à página do carrinho |
| **E** devo ver o produto listado ali                |

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O usuário é redirecionado para a página do carrinho (https://www.saucedemo.com/v1/cart.html).<br> 2. O produto está listado na página do carrinho. |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Visualizar item no carrinho](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT06.gif)|

___


| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT07 | Remover item do carrinho diretamente da página de inventário |

| **Pré-condições**                            |
| :------------------------------------------- |
| O usuário deve estar logado, na página de inventário, e ter pelo menos um produto adicionado ao carrinho. |

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que um produto está adicionado ao carrinho  |
| **QUANDO** clico no botão "REMOVE" desse produto                 |
| **ENTÃO** a página não mostra mais o produto |
| **E** o ícone do carrinho não mostra mais "1"   |                                    

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. A página não mostra mais o produto.<br> 2. O ícone do carrinho de compras no canto superior direito não exibe nenhum número.|

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Remover item do carrinho](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT07.gif)|

___


| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT08 | Adicionar múltiplos itens e verificar contagem |

| **Pré-condições**                            |
| :------------------------------------------- |
| O usuário deve estar logado e na página de inventário.|

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que estou na página de inventário   |
| **QUANDO** clico em "ADD TO CART" para dois produtos    |
| **ENTÃO** o ícone do carrinho exibe "2" |
| **E** ao abrir o carrinho, ambos os itens devem estar listados               |  

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O ícone do carrinho de compras, no canto superior direito, exibe o número 2.<br> 2. Ao clicar no ícone do carrinho, a página é redirecionada e os dois produtos estão listados.|

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Adicionar múltiplos itens](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT08.gif)|

___


| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| CT09 |  Navegar entre página de inventário e carrinho mantendo estado |

| **Pré-condições**                            |
| :------------------------------------------- |
| Um produto deve ter sido adicionado ao carrinho de compras.|

| **Passos**                                                                    |
| :---------------------------------------------------------------------------- |
| **DADO** que adicionei um produto ao carrinho  |
| **QUANDO** vou para a página do carrinho                 |
| **E** retorno para a página de inventário    |
| **ENTÃO** o item permanece no carrinho (ícone continua mostrando "1" e botão como "REMOVE") |

| **Resultado Esperado**                                                                            |
| :---------------------------------------------------------------------------------------------------- |
| 1. O usuário retorna à página de inventário.<br> 2. O ícone do carrinho de compras ainda exibe o número 1.<br> 3. O botão do produto exibe o texto REMOVE.|

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Navegar entre páginas](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/CT09.gif)|

___




