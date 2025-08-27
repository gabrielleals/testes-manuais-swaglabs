| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| BUG01 | Imagens de produtos não aparecem ao logar com `problem_user` |

| **Passos para reprodução**  | **Resultado esperado**  | **Resultado encontrado**  | **Ambiente de teste**   | **Prioridade** | **Tipo** |
| :-------------------: | :------------------------: | :--------: | :--------: | :--------: | :--------: |
|         1. Acessar `https://www.saucedemo.com/v1/index.html` <br> 2. Inserir usuário `problem_user` e senha `secret_sauce` <br> 3. Clicar em **Login** <br> 4. Observar a página de inventário   | Todas as imagens dos produtos devem carregar corretamente | Algumas imagens aparecem quebradas ou não carregam | Ambiente de produção <br> Navegador: Google Chrome Versão 137.0.7151.104 (Versão oficial) 64 bits <br> SO: Windows 11 | Alta | Funcional / UI |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Imagens não aparecem](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/BUG01.gif)|

---

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| BUG02 | Filtro de ordenação não funciona com `problem_user`  |

| **Passos para reprodução**  | **Resultado esperado**  | **Resultado encontrado**  | **Ambiente de teste**   | **Prioridade** | **Tipo** |
| :-------------------: | :------------------------: | :--------: | :--------: | :--------: | :--------: |
| 1. Logar com `problem_user` <br> 2. Acessar página de inventário <br> 3. Alterar filtro de ordenação (A-Z, Z-A, preço) <br> 4. Observar a listagem de produtos | Produtos devem ser exibidos conforme o filtro selecionado  | A listagem permanece igual| Ambiente de produção <br> Navegador: Google Chrome Versão 137.0.7151.104 (Versão oficial) 64 bits <br> SO: Windows 11 | Média | Funcional |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Filtro não funciona](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/BUG02.gif)|

---

| ID                     | Título                                                             |
| :--------------------- | :-------------------------------------------------------------------- |
| BUG03 | Produtos não adicionam ao carrinho com `problem_user`|

| **Passos para reprodução**  | **Resultado esperado**  | **Resultado encontrado**  | **Ambiente de teste**   | **Prioridade** | **Tipo** |
| :-------------------: | :------------------------: | :--------: | :--------: | :--------: | :--------: |
| 1. Logar com `problem_user` <br> 2. Na página de inventário, clicar em **ADD TO CART** para: <br> - Sauce Labs Bolt T-Shirt <br> - Sauce Labs Fleece Jacket <br> - Test.allTheThings() T-Shirt (Red) <br> 3. Clicar no ícone do carrinho |O contador do carrinho deve aumentar e os itens devem aparecer listados | O produto não é adicionado ao carrinho e o botão continua com "ADD TO CART" | Ambiente de produção <br> Navegador: Google Chrome Versão 137.0.7151.104 (Versão oficial) 64 bits <br> SO: Windows 11 | Muito Alta | Funcional |

| **Evidência:** | 
| :---------------------------------------------------------------------------------------------------- |
|![Adicionar ao carrinho não funciona](https://github.com/gabrielleals/testes-manuais-swaglabs/blob/main/evidencias/BUG03.gif)|


