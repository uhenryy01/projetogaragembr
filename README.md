# 🏍️ Garagem Motos

Sistema web de loja de motos, desenvolvido como projeto de defesa do curso **Técnico em Desenvolvimento de Sistemas** da **Escola Técnica 3D** (1º semestre · 5º período · 2026).

## 👥 Equipe

**Integrantes**# 🏍️ Garagem Motos

Sistema web de loja de motos, desenvolvido como projeto de defesa do curso **Técnico em Desenvolvimento de Sistemas** da **Escola Técnica 3D** (1º semestre · 5º período · 2026).

## 👥 Equipe

**Integrantes**
- Henry de Castro Santos
- Carlos Eduardo Martins Bastos

**Orientadores**
- Prof. Bruno
- Prof. Matheus
- Prof. Denise

## 🎯 Objetivo

| Necessidade | Solução |
|---|---|
| Divulgar motos de forma organizada | Catálogo com foto, marca, modelo e preço |
| Atender clientes em computadores e celulares | Layout responsivo para PC e celular |
| Controlar estoque e vendas da loja | Painel administrativo de estoque e vendas |
| Facilitar o contato com o cliente | Formulário de contato e botão de WhatsApp |

## 🧭 Minimundo

- Visitantes pesquisam as motos do catálogo.
- Cada moto tem marca, modelo, ano, cor, km e preço.
- O cliente adiciona motos ao carrinho e finaliza o atendimento pelo WhatsApp.
- O cliente também pode enviar contato com nome, e-mail, telefone e mensagem.
- O administrador responde os contatos e registra entradas e vendas.

## ✅ Requisitos

**Funcionais**
- RF01 – Login e cadastro de usuários
- RF02 – Catálogo de motos com foto e preço
- RF03 – Contato e resposta ao cliente
- RF04 – Cadastro e edição de motos
- RF05 – Estoque, vendas e relatórios
- RF06 – Carrinho e finalização pelo WhatsApp

**Não funcionais**
- RNF01 – Layout responsivo
- RNF02 – Senhas com hash
- RNF03 – Painel restrito ao admin

**Regras de negócio**
- RN01 – Preço maior que zero
- RN02 – Nome, marca e modelo obrigatórios
- RN03 – Frete grátis acima de R$ 1.500,00
- RN04 – 10% de desconto no Pix
- RN05 – Parcelamento em até 6x sem juros

## 🛠️ Tecnologias

- HTML, CSS e JavaScript
- PHP 8 no padrão MVC
- MySQL / MariaDB

## 📁 Estrutura do projeto

```
motosgaragembr/
├── config/         # configurações (conexão com o banco)
├── controllers/    # controladores (MVC)
├── models/         # modelos (acesso ao banco)
├── views/          # telas
├── public/         # arquivos públicos (CSS, JS)
├── img/            # imagens
├── index.php       # ponto de entrada
├── lojaview.php    # página da loja
├── schema.sql      # script de criação do banco
└── README.md
```

## 🗄️ Banco de dados

Banco **`garagem_motos`** com 7 tabelas: `usuarios`, `motos`, `entradas`, `vendas`, `contatos`, `contato_mensagens` e `whatsapp_config`.

O script completo de criação está em [`schema.sql`](schema.sql).

### DER (modelo conceitual)

![DER Garagem Motos](docs/DER.png)

| Relacionamento | Leitura |
|---|---|
| USUARIO **cadastra** MOTO | um usuário cadastra (0,n) motos · uma moto é cadastrada por (1,1) usuário |
| USUARIO **registra** ENTRADA | um usuário registra (0,n) entradas · uma entrada é registrada por (1,1) usuário |
| ENTRADA **abastece** MOTO | uma moto tem (0,n) entradas · uma entrada é de (1,1) moto |
| USUARIO **realiza** VENDA | um usuário realiza (0,n) vendas · uma venda é realizada por (1,1) usuário |
| VENDA **inclui** MOTO | uma moto tem (0,n) vendas · uma venda é de (1,1) moto |
| MOTO **gera** CONTATO | uma moto gera (0,n) contatos · um contato é sobre (1,1) moto |
| CONTATO **possui** MENSAGEM | um contato tem (0,n) mensagens · uma mensagem pertence a (1,1) contato |

> `whatsapp_config` é uma tabela de configuração (número da loja) e não se relaciona com as demais.

## 🚀 Como executar

**Pré-requisitos:** PHP 8+, MySQL ou MariaDB e um servidor local (XAMPP, WAMP, Laragon ou o servidor embutido do PHP).

1. Clone o repositório:
   ```bash
   git clone https://github.com/uhenryy01/motosgaragembr.git
   cd motosgaragembr
   ```
2. Crie o banco e as tabelas importando o script:
   ```bash
   mysql -u root -p < schema.sql
   ```
   (ou importe o `schema.sql` pelo phpMyAdmin)
3. Ajuste os dados de conexão com o banco (host, usuário, senha e nome do banco) no arquivo de configuração dentro da pasta `config/`.
4. Coloque a pasta no diretório do servidor (ex.: `htdocs` no XAMPP) ou rode:
   ```bash
   php -S localhost:8000
   ```
5. Acesse `http://localhost:8000` no navegador.
6. Para o botão de WhatsApp funcionar, cadastre o número da loja na tabela `whatsapp_config`.

## 🎨 Identidade visual

| Uso | Cor |
|---|---|
| Fundo escuro | `#1F1F1F` |
| Destaque | `#1466E8` |
| Azul claro | `#5AA2FF` |
| Texto | `#F4F4F4` |

Tema escuro, cantos arredondados de 18 px e fonte **Inter**.

## 📄 Licença

Projeto acadêmico, sem fins comerciais.

- Henry de Castro Santos
- Carlos Eduardo Martins Bastos

**Orientadores**
- Prof. Bruno
- Prof. Matheus
- Prof. Denise

## 🎯 Objetivo

| Necessidade | Solução |
|---|---|
| Divulgar motos de forma organizada | Catálogo com foto, marca, modelo e preço |
| Atender clientes em computadores e celulares | Layout responsivo para PC e celular |
| Controlar estoque e vendas da loja | Painel administrativo de estoque e vendas |
| Facilitar o contato com o cliente | Formulário de contato e botão de WhatsApp |

## 🧭 Minimundo

- Visitantes pesquisam as motos do catálogo.
- Cada moto tem marca, modelo, ano, cor, km e preço.
- O cliente adiciona motos ao carrinho e finaliza o atendimento pelo WhatsApp.
- O cliente também pode enviar contato com nome, e-mail, telefone e mensagem.
- O administrador responde os contatos e registra entradas e vendas.

## ✅ Requisitos

**Funcionais**
- RF01 – Login e cadastro de usuários
- RF02 – Catálogo de motos com foto e preço
- RF03 – Contato e resposta ao cliente
- RF04 – Cadastro e edição de motos
- RF05 – Estoque, vendas e relatórios
- RF06 – Carrinho e finalização pelo WhatsApp

**Não funcionais**
- RNF01 – Layout responsivo
- RNF02 – Senhas com hash
- RNF03 – Painel restrito ao admin

**Regras de negócio**
- RN01 – Preço maior que zero
- RN02 – Nome, marca e modelo obrigatórios
- RN03 – Frete grátis acima de R$ 1.500,00
- RN04 – 10% de desconto no Pix
- RN05 – Parcelamento em até 6x sem juros

## 🛠️ Tecnologias

- HTML, CSS e JavaScript
- PHP 8 no padrão MVC
- MySQL / MariaDB

## 📁 Estrutura do projeto

```
motosgaragembr/
├── config/         # configurações (conexão com o banco)
├── controllers/    # controladores (MVC)
├── models/         # modelos (acesso ao banco)
├── views/          # telas
├── public/         # arquivos públicos (CSS, JS)
├── img/            # imagens
├── index.php       # ponto de entrada
├── lojaview.php    # página da loja
├── schema.sql      # script de criação do banco
└── README.md
```

## 🗄️ Banco de dados

Banco **`garagem_motos`** com 7 tabelas: `usuarios`, `motos`, `entradas`, `vendas`, `contatos`, `contato_mensagens` e `whatsapp_config`.

O script completo de criação está em [`schema.sql`](schema.sql).

### DER (modelo conceitual)

![DER Garagem Motos](docs/DER.png)

| Relacionamento | Leitura |
|---|---|
| USUARIO **cadastra** MOTO | um usuário cadastra (0,n) motos · uma moto é cadastrada por (1,1) usuário |
| USUARIO **registra** ENTRADA | um usuário registra (0,n) entradas · uma entrada é registrada por (1,1) usuário |
| ENTRADA **abastece** MOTO | uma moto tem (0,n) entradas · uma entrada é de (1,1) moto |
| USUARIO **realiza** VENDA | um usuário realiza (0,n) vendas · uma venda é realizada por (1,1) usuário |
| VENDA **inclui** MOTO | uma moto tem (0,n) vendas · uma venda é de (1,1) moto |
| MOTO **gera** CONTATO | uma moto gera (0,n) contatos · um contato é sobre (1,1) moto |
| CONTATO **possui** MENSAGEM | um contato tem (0,n) mensagens · uma mensagem pertence a (1,1) contato |

> `whatsapp_config` é uma tabela de configuração (número da loja) e não se relaciona com as demais.

## 🚀 Como executar

**Pré-requisitos:** PHP 8+, MySQL ou MariaDB e um servidor local (XAMPP, WAMP, Laragon ou o servidor embutido do PHP).

1. Clone o repositório:
   ```bash
   git clone https://github.com/uhenryy01/motosgaragembr.git
   cd motosgaragembr
   ```
2. Crie o banco e as tabelas importando o script:
   ```bash
   mysql -u root -p < schema.sql
   ```
   (ou importe o `schema.sql` pelo phpMyAdmin)
3. Ajuste os dados de conexão com o banco (host, usuário, senha e nome do banco) no arquivo de configuração dentro da pasta `config/`.
4. Coloque a pasta no diretório do servidor (ex.: `htdocs` no XAMPP) ou rode:
   ```bash
   php -S localhost:8000
   ```
5. Acesse `http://localhost:8000` no navegador.
6. Para o botão de WhatsApp funcionar, cadastre o número da loja na tabela `whatsapp_config`.

## 🎨 Identidade visual

| Uso | Cor |
|---|---|
| Fundo escuro | `#1F1F1F` |
| Destaque | `#1466E8` |
| Azul claro | `#5AA2FF` |
| Texto | `#F4F4F4` |

Tema escuro, cantos arredondados de 18 px e fonte **Inter**.

## 📄 Licença

Projeto acadêmico, sem fins comerciais.[README.md](https://github.com/user-attachments/files/35556058/README.md)
