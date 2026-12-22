# catalogo-admin

Projeto Gradle multi-módulo (domain, application, infrastructure).

<!-- fluxo -->
## Ciclo de vida das categorias

| Operação | Efeito no domínio |
| --- | --- |
| Criar | A fábrica gera um ID e inicializa as datas de criação e atualização. Uma categoria criada inativa já nasce com `deletedAt` preenchido. |
| Validar | A chamada a `validate` encaminha as violações do nome ao manipulador de validação. A criação por si só não executa essa etapa. |
| Desativar | Define `active` como falso e preserva a data da primeira desativação em chamadas consecutivas. |
| Reativar | Limpa `deletedAt`, altera o estado para ativo e atualiza a data de modificação. |

## Exemplo de execução

O domínio valida o nome da categoria, rejeitando valores nulos, vazios ou fora de 3 a 255 caracteres após remover espaços nas pontas. Desativar registra a data de exclusão e reativar limpa essa data. A execução cobre os testes Gradle dos módulos. A aplicação usa classes de domínio e ainda não expõe rotas HTTP.

![Compilação dos módulos e execução dos testes de categoria](docs/fluxo/1.png)
<!-- /fluxo -->
