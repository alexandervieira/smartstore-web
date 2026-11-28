<p align="center">
  <img src="images/infnet.png" width="150" >
</p>

<h3 align="center">INSTITUTO INFNET</h3>

<p align="center">
  <strong>GRADUAÇÃO ENGENHARIA DE COMPUTAÇÃO</strong>
  <br>
  <strong>SISTEMAS EMBARCADOS</strong>
  <br>
  <strong>2022</strong>
</p>

<p align="right">
  <strong>ALEXANDER VIEIRA DA SILVA</strong>
</p>

## Índice

- [Índice](#índice)
- [Começo rápido](#começo-rápido)
- [Cenário atual](#cenário-atual)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Começo rápido (desenvolvimento)](#começo-rápido-desenvolvimento)
  - [Servidor de desenvolvimento](#servidor-de-desenvolvimento)
  - [Geração de código](#geração-de-código)
  - [Build](#build)
  - [Execução de testes unitários](#execução-de-testes-unitários)
  - [Execução de testes end-to-end](#execução-de-testes-end-to-end)
  - [Mais ajuda](#mais-ajuda)
- [Erros e solicitações de recursos](#erros-e-solicitações-de-recursos)
- [Contribuição](#contribuição)
- [Criador](#criador)
- [Agradecimentos](#agradecimentos)
- [Direitos e licença](#direitos-e-licença)

## Começo rápido

**Projeto acadêmico**

SmartStore.Web — Front-End SPA de loja virtual desenvolvido em Angular 9. Interface de consumidor para catálogo de produtos, carrinho de compras, cadastro/login, efetivação de pedidos e painel de notificações. Trabalho acadêmico de conclusão de curso.

**Stack utilizada**

- Angular 9 (SPA)
- TypeScript ~3.8.3
- Angular CLI ~9.1.6
- RxJS ~6.5.4
- @aspnet/signalr ^1.1.4 (notificações em tempo real)
- ng2-truncate ^1.3.17
- Bootstrap / CSS
- Karma + Jasmine (testes unitários)
- Protractor (testes end-to-end)
- Consumo de API REST: SmartStore.API (ASP.NET Core Web API 2.1)
- Integração com sistema digital embarcado (ESP32 Master/Slave + RFID)

## Cenário atual

Projeto acadêmico de front-end para loja virtual (e-commerce). A aplicação Angular consome a API REST SmartStore.API para autenticação de usuários, catálogo de produtos, gerenciamento de carrinho de compras e finalização de pedidos. Possui componentes de home, navegação, cadastro/login, pesquisa de produtos, loja, carrinho, efetivação de compra e painel de notificações via SignalR. Integra-se com o sistema de checkout embarcado SmartStore.IoT para recepção de carrinhos RFID.

## Estrutura do repositório

Veja como navegar entre pastas aqui:

```text
smartstore-web/
   ├── src/
   │    ├── app/
   │    │    ├── app.component.*               (componente raiz)
   │    │    ├── app.module.ts                (módulo principal)
   │    │    ├── app-routing.module.ts        (rotas da aplicação)
   │    │    ├── model/                       (modelos TypeScript)
   │    │    │    ├── Usuario.ts
   │    │    │    ├── Produto.ts
   │    │    │    ├── Pedido.ts
   │    │    │    └── ItemPedido.ts
   │    │    ├── services/                    (serviços de consumo de API)
   │    │    │    ├── usuario/usuario.service.ts
   │    │    │    ├── produto/produto.service.ts
   │    │    │    ├── pedido/pedido.service.ts
   │    │    │    ├── notificacao/notificacao.service.ts
   │    │    │    └── error/error.service.ts
   │    │    ├── components/                  (componentes de UI)
   │    │    │    ├── home/
   │    │    │    ├── nav-menu/
   │    │    │    ├── cadastro/login/
   │    │    │    ├── cadastro/registro/
   │    │    │    ├── produto/
   │    │    │    │    ├── pesquisa-produto/
   │    │    │    │    └── produto.component.*
   │    │    │    ├── loja/
   │    │    │    │    ├── produto/loja-produto.component.*
   │    │    │    │    ├── pesquisa/loja-pesquisa.component.*
   │    │    │    │    ├── carrinho-compras/carrinho-compras.component.*
   │    │    │    │    └── efetivar/
   │    │    │    │         ├── loja-efetivar-compra/
   │    │    │    │         └── loja-compra-realizada/
   │    │    │    └── notificacao/notificacao.component.*
   │    │    └── *.spec.ts                    (testes unitários Jasmine)
   │    ├── assets/img/                       (imagens estáticas)
   │    ├── environments/                     (environment.ts, environment.prod.ts)
   │    ├── index.html
   │    ├── styles.css
   │    ├── main.ts
   │    ├── polyfills.ts
   │    └── test.ts
   ├── e2e/                                   (testes end-to-end Protractor)
   │    ├── protractor.conf.js
   │    └── src/
   ├── angular.json
   ├── package.json
   ├── package-lock.json
   ├── tsconfig.json
   ├── tsconfig.app.json
   ├── tsconfig.spec.json
   ├── tslint.json
   ├── karma.conf.js
   ├── browserslist
   ├── images/infnet.png                      (logo Infnet)
   └── README.md
```

## Começo rápido (desenvolvimento)

Este projeto foi gerado com [Angular CLI](https://github.com/angular/angular-cli) versão 9.1.6.

### Servidor de desenvolvimento

Execute `ng serve` para iniciar um servidor de desenvolvimento. Navegue até `http://localhost:4200/`. A aplicação será recarregada automaticamente se você alterar qualquer arquivo de origem.

### Geração de código

Execute `ng generate component nome-do-componente` para gerar um novo componente. Você também pode usar `ng generate directive|pipe|service|class|guard|interface|enum|module`.

### Build

Execute `ng build` para criar o projeto. Os artefatos de build serão armazenados no diretório `dist/`. Use a flag `--prod` para um build de produção.

### Execução de testes unitários

Execute `ng test` para executar os testes unitários via [Karma](https://karma-runner.github.io).

### Execução de testes end-to-end

Execute `ng e2e` para executar os testes end-to-end via [Protractor](http://www.protractortest.org/).

### Mais ajuda

Para mais ajuda com o Angular CLI, use `ng help` ou consulte o [README do Angular CLI](https://github.com/angular/angular-cli/blob/master/README.md).

## Erros e solicitações de recursos

Tem um bug ou uma solicitação de recurso? Abra um novo problema no repositório.

## Contribuição

Este é um projeto acadêmico individual. Contribuições externas não são esperadas.

## Criador

**Criador**

- Alexander Vieira da Silva

## Agradecimentos

Obrigado por consultar, divulgar ou contribuir.

## Direitos e licença

Código e documentação com copyright 2022 do autor.

Licenciado sob a MIT License. Veja o arquivo `LICENSE` para mais detalhes.
