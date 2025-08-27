# 🧪 Projeto de Testes Manuais - SauceDemo

Este repositório foi criado com o objetivo de **estudar e praticar QA (Quality Assurance)** através de testes manuais no site [SauceDemo](https://www.saucedemo.com/v1/index.html).  
Aqui você encontrará **casos de teste documentados** em Gherkin e **bug reports detalhados** para treinar como seria a rotina de um QA em um projeto real.

---

## 🎯 Objetivos do Projeto

- Praticar a escrita de **cenários de teste em Gherkin**.  
- Treinar a **documentação de bugs** seguindo modelo de QA.  
- Compreender como organizar casos de teste em tabelas (ID, descrição, pré-condições etc).  
- Exercitar a análise de comportamento esperado x encontrado em diferentes fluxos do sistema.  

---

## 📂 Estrutura do Repositório

- `casos-de-teste.md` → Casos de teste em **Gherkin** (cenários escritos em linguagem BDD).  
- `bug-reports.md` → Relatórios de bugs em **Markdown**, cada um detalhado em tabela.  
- `evidencias/` →  GIFs com a execução dos casos de teste e BUGs.

---

## ✅ Casos de Teste Criados

Foram criados cenários de **login** e de **inventário**.  

### 🔐 Login
- Login bem-sucedido com usuário válido.  
- Login com credenciais inválidas.  
- Logout bem-sucedido 

### 📦 Inventário
- Verificar a exibição de todos os produtos.  
- Adicionar e remover produtos do carrinho.  
- Validar funcionamento do filtro de ordenação.  
- Garantir persistência dos itens no carrinho ao navegar.  

---

## 🐞 Bug Reports

Durante os testes com o usuário **`problem_user`**, foram encontrados os seguintes problemas:

1. **As imagens dos produtos não aparecem.**  
2. **O filtro de ordenação não funciona corretamente.**  
3. **Alguns produtos não podem ser adicionados ao carrinho** (ex.: Sauce Labs Bolt T-Shirt, Fleece Jacket, Test.allTheThings() T-Shirt Red).  

Cada bug foi registrado em uma **tabela de bug report** contendo:
- Passos para reprodução  
- Resultado esperado  
- Resultado encontrado  
- Ambiente de teste  
- Prioridade  
- Tipo  
- Evidência (GIFs)  

---

## 💻 Ambiente de teste

- **Sistema:** Aplicação Web de Cadastro de Usuários  
- **URL:** https://www.saucedemo.com/v1/index.html
- **Navegador utilizado:** Google Chrome Versão 137.0.7151.104 (Versão oficial) 64 bits
- **Sistema Operacional:** Windows 11  

---

## 📖 Como Utilizar Este Repositório

1. Acesse o arquivo `casos-de-teste.md` e leia os **casos de teste** escritos em Gherkin.  
2. Veja como transformar os cenários em tabelas com **ID, descrição e pré-condições**.  
3. Consulte o arquivo `bug-reports.md` para entender como documentar **bugs encontrados**.  
4. Use os exemplos como base para **seus próprios estudos de QA**.  

---

## 📌 Próximos Passos no Estudo

- Criar novos cenários cobrindo o fluxo de **checkout** completo.  
- Montar uma planilha de **rastreabilidade** (ligando requisito → caso de teste → bug).  
- Explorar testes em diferentes navegadores e dispositivos (testes de compatibilidade).  
- Evoluir para **testes automatizados** 

---

## 👤 Autor

- **Nome:** Gabriel Leal  
- **Objetivo:** Estudo e prática de QA manual, com foco em casos de teste e bug reports.  
