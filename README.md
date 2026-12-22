# catalogo-admin

Projeto Gradle multi-módulo (domain, application, infrastructure).

<!-- fluxo -->
## Exemplo de execução

O domínio valida o nome da categoria, rejeitando valores nulos, vazios ou fora de 3 a 255 caracteres após remover espaços nas pontas. Desativar registra a data de exclusão e reativar limpa essa data. A execução cobre os testes Gradle dos módulos. A aplicação usa classes de domínio e ainda não expõe rotas HTTP.

![Compilação dos módulos e execução dos testes de categoria](docs/fluxo/1.png)
<!-- /fluxo -->
