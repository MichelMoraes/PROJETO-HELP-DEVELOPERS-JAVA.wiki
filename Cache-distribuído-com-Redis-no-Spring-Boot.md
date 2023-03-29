Cache é uma das impplementações para otimizar acesso à dados dos sistemas, onde evitamos requisições repetitivas nas fontes originais dos dados, que geralmente são grandes estruturas, complexas e nem sempre performáticas, assim com cache, passamos a consultar locais mais otimizados, que provêm acessos rápidos através de chaves.

Há diversas tecnologias de cache para utilizarmos nas aplicações Java, como: EHCache, Redis, Infinispan, Caffeine, etc, porém quando começamos a se preocupar com escalabilidade das nossas aplicações, consequentemente em aumentar o número de instâncias simultâneas das nossas aplicações, precisamos pensar em provedores que nos forneçam a possibilidade de cache distribuído, de forma que as informações armazenadas em cache possam ser compartilhada entre as instâncias, assim aprimorando o uso dos cache entre as aplicações, além de evitar problemas de validade dos caches entre as aplicações concorrentes.

Neste exemplo usaremos o [Redis](https://redis.io/), que é uma solução open source para armazenamento de estrutura de dados em memória, o qual pode ser utilizada como banco de dados, cache ou message broker.

## Exemplo
No exemplo a seguir vamos configurar uma aplicação Spring Boot para utilizar o Redis como provedor de cache distribuído, assim a aplicação possui seu banco de dados, exemplificado na tecnologia do H2 e utiliza o Redis como provedor cache, dessa forma, o gerenciamento do cache não fica dentro da aplicação e sim no Redis, possibilitando que outras aplicações reaproveitem a mesma fonte de cache, caracterizando o cache como distribuído.



Redis
Vamos começar pela inicialização do Redis, o qual podemos subir através de uma imagem docker.



     docker run -it \
    --name redis \
    -p 6379:6379 \
    redis:5.0.3


## Configuração do Projeto

Vamos adicionar as seguintes dependências no projeto Spring Boot: starter-web para disponibilizar os serviços, starter-data-jpa pois vamos utilizar o banco relacional h2 para armazenamento definitivo dos dados.

`<dependency>`
    `<groupId>org.springframework.boot</groupId>`
    `<artifactId>spring-boot-starter-web</artifactId>`
    `<version>2.1.2.RELEASE</version>`
`</dependency>`
`<dependency>`
    `<groupId>org.springframework.boot</groupId>`
    `<artifactId>spring-boot-starter-data-jpa</artifactId>`
    `<version>2.1.2.RELEASE</version>`
`</dependency>`
`<dependency>`
    `<groupId>com.h2database</groupId>`
    `<artifactId>h2</artifactId>`
    `<version>1.4.197</version>`
    `<scope>runtime</scope>`
`</dependency>`

continua em :
fonte : https://emmanuelneri.com.br/2019/04/30/cache-distribuido-com-redis-no-spring-boot/




