## Como fazer um post?

O primeiro passo para fazer um post, é ter realizado o fork do projeto e fazer o clone:

```sh
$ git clone https://github.com/<seu-user>/blog.git
```

Feito isso, mantenha sempre seu repositório atualizado usando os comandos:

```sh
# Primeiro adicione o repositório oficial, ao upstream
$ git remote add upstream https://github.com/DeveloperParana/blog.git

# Sincronize os repositórios
$ git fetch upstream

# Faça o merge/rebase com o seu fork
$ git merge upstream/master master
```

Instale as dependências do projeto

```sh
$ npm install
```

Crie um post, com o seguinte comando:

```sh
# Evite utilizar caracteres especiais
./initpost.sh -c Meu Primeiro Post
```

E um arquivo será criado dentro da pasta `_posts` com o seguinte conteúdo:

```sh
---
layout: post
title: Meu primeiro Post
date: 0000-00-00 00:00:00
image: '/assets/img/blog-image.png'
description:
tags:
categories:
twitter_text:
username: devparana
user_description: Grupo de desenvolvedores do estado do Paraná
email: contato@devparana.org
photo: blog-author.jog
---
```

| Campo  | Descrição  | Observação |
|---|---|---|
| layout | __post__ por padrão do jekyll   | -- |
| date | data do __post__ | é gerado automaticamente pelo `initpost.sh`. |
| image | __imagem__ que vai aparecer nas redes sociais, correspondente ao seu __post__| A imagem deve ter o tamanho de __600x315__.  |
| description | Pequena descrição do seu post | -- |
| tags | As __tags__ correspondente ao seu __post__ | -- |
| categories | A __categories__ só deve ser usado para criar series no blog | Caso inicie uma série, no titulo do post coloque #1 e sequencial  |
| twitter_text | Mensagem que irá ser publicada no __twitter__. | -- |
| username | Nome do autor do __post__ | -- |
| user_description | Pequena descrição do autor do __post__ | -- |
| email | Email do autor do __post__ | -- |
| photo | Foto do autor do __post__ | _verifique se sua foto está na pasta_ `src/img/user/` no tamanho maximo de __200x200__. |

Antes de enviar seu __Pull Request__, é necessário executar algumas tarefas, que automatizamos utilizando o __Gulp__, então no terminal:

Se você tem o __Jekyll__ executando na sua máquina:
```sh
$ gulp
```

Caso você utilize o __Jekyll__ no __Docker__ ou __Vagrant__ é possivel executar o seguinte comando:

```sh
$ gulp without-jekyll
```

Com isso, você está pronto para enviar o seu __Pull Request__.