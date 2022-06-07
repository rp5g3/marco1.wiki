## UI
Para a UI, as tecnologias utilizadas (HTML, CSS, Javascript) ainda fazem sentido em um projeto moderno. Porém, é necessário pensar em componentizar a interface do usuário, de modo a facilitar a manutenibilidade do código no front-end. Para isso, surgem as alternativas de framework:
- React
- Angular
- Vue
- NextJS

## Serviços
Na camada de serviços atual, utiliza-se Spring como framework principal. Sugere-se, então, para facilitar a transição entre frameworks, utilizar o **Spring Boot**, que nada mais é do que uma extensão do framework antigo. Ele conta com ferramentas que visam facilitar a configuração do ambiente (evitando arquivos como [esse](https://github.com/rp5g3/marco1/blob/main/src/com/adapit/portal/util/global/GlobalVariables.java)), além de permitir o uso de métricas para o software.

## Banco de dados
O banco de dados utilizado atualmente é o pgSQL. O banco de dados possui muitos relacionamentos complexos, com inúmeras tabelas e colunas. Para facilitar o o desenvolvimento e evitar confusões futuras, sugere-se a migração para um banco de dados não-relacional, como o MongoDB. Desse modo, também é possível utilizar dos serviços de armazenamento em nuvem, como o MongoDB Atlas.