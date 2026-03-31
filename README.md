# 🍕 SISTEMA PIZZARIA

Oii, esse README vai servir de apoio para você que quer fazer esse sistema funcionar certinho. 

## 👥 Integrantes

 * Isabelly Sofia Domingues

 * Sarah Kohn Baldoini

---
# 📌 Sobre o Projeto

Nós utilizamos um site pronto, do nosso próprio professor, porém, precisamos entender quais mudanças são necessárias para o site funcionar corretamente.

# 📂 Estrutura de Pastas
O projeto deve seguir esta hierarquia:

**ESTRUTURA** 

![estrutura](./docs/images/estrutura.png)

Primeiramente organizamos as pastas seguindo essa estrutura fornecida pelo professor, assim como na imagem acima. Tem arquivos a mais, porém vamos colocar eles mais para frente, continue seguindo o passo a passo.

## 🛠️ Passo a Passo da Organização:

Como precisavamos criar as pastas e colocar no lugar certo, vou ensinar com as minhas palavras, caso não tenha entendido pela foto da estrutura.

1. Pasta Raiz: Crie a pasta sistema-pizzaria/ (ela guardará tudo).

2. Pasta Public: Crie public/ e mova para lá: index.html, script.js e style.css.

3. Pasta Src: Crie a pasta src/.

    * Dentro de src/, crie database/ e coloque o arquivo sqlite.js.

    * Dentro de src/, crie middlewares/ e coloque o arquivo auth.js.

    * Dentro de src/, crie models/ e coloque os arquivos: Cliente.js, Pedido.js, Pizza.js e Usuario.js.

    * Dentro de src/, crie routes/, coloque o arquivo index_routes.js e renomeie-o para index.js.

4. Arquivos Finais: Na raiz (sistema-pizzaria/), crie os arquivos vazios .gitignore e pizzaria.db.

[!TIP]
Prontinho, agora é necessário instalar na area de extensões do VScode o SQLite3 Editor, para que sua tabela funcione. Depois que você instalar vai ver que dentro de pizzaria.db (que voce criou anteriormente) surgiram diversas informações.

---

# ⚙️ Instalação de Dependências

Como você já tem todos os cÓdigos disponíveis, agora vamos tentar fazer esse sistema rodar. Primeiro abra a linha de comando do VScode, você pode utilizar o atalho (Ctrl + ") e mude de powershell para cmd clicando na opção "Command Prompt" onde vamos instalar algumas dependências necessárias, entao digite os seguintes comandos, um de cada vez, no seu terminal:

1. npm install express
2. npm install sql.js
3. npm install jsonwebtoken
4. npm install bcryptjs
5. npm install cors
6. npm install dotenv

---

# 🚀 Como Rodar o Sistema

agora que esta tudo instalado, volte para a opção powershell da linha de comando para finalmente fazer o servidor rodar e digite as seguintes infromações:

1. Entre na pasta:

cd sistema-pizzaria

2. Popule o banco de dados:

node seed.js

3. Inicie o servidor:

node index.js

Quando o servidor iniciar, links aparecerão no terminal. Clique no segundo para abrir o site.

## 🔑 Acesso Padrão (Login)

* Usuário: admin@pizzaria.com

* Senha: 123456

---

# 📸 Prints do Sistema

**TELA DE LOGIN** 

![tela login](./docs/images/telalogin.png)

**TELA INICIAL** 

![tela inicial](./docs/images/telainicial.png)

**TELA DOS PEDIDOS** 

![tela pedidos](./docs/images/telapedidos.png)

**TELA DAS PIZZAS** 

![tela pizzas](./docs/images/telapizzas.png)

**TELA DOS CLIENTES** 

![tela clientes](./docs/images/telaclientes.png)

**TELA DOS USUÁRIOS** 

![tela usuarios](./docs/images/telausuarios.png)