Gerenciador de filas será uma API com GraphQL desenvolvida em JavaScript utilizando banco de dados não relacional MongoDB.

Esta API tem como regras de negócio:
 - Cadastrar pessoas que irão entrar na Fila
 - Cadastrar regiões de entidades.
 - Cadastrar entidades onde as pessoas da fila podem pleitear uma vaga. Cada entidade pode fazer parte de somente 1 região.
 - Inscrever uma pessoa em região de entidade. 
 - Quando uma pessoa se cadastra em uma entidade, irá receber a primeira vaga disponível na região desta entidade. Caso tenha vaga em mais de uma entidade a entidade de cadastro será privilegiada.
 - Cada pessoa pode estar inscrita na fila somente uma vez.
