### Aqui explicarei sobre as decisões tomadas nas configurações iniciais do projeto, envolvendo a pasta config, application.yaml e o docker-compose

## docker-compose.yaml

Nesse arquivo eu utilizo faço uma breve configuração para que utilizando a ferramenta docker, eu consiga criar o banco de dados da aplicação sem nenhum problema, podendo criar ele da mesma forma em qualquer máquina. Optei por essa abordagem por achar melhor, uma vez que como eu disse, poderia criar ele em qualquer máquina e seria uma ferramenta a menos pra instalar na minha máquina ou na maquina de qualquer pessoa que viesse a utilizar docker.

```yaml
version: '3.1'
services:
  db-desafio:
    image: postgres:latest
    restart: unless-stopped
    environment:
      POSTGRES_DB: db-desafio-votacao
      POSTGRES_USER: usuario
      POSTGRES_PASSWORD: senha

      PGDATA: /var/lib/postgresql/data
    volumes:
      - db-desafio:/var/lib/postgresql/data
    ports:
      - "5432:5432"
volumes:
  db-desafio:
```

## application.yaml 

Nesse arquivo faço algumas configurações base do projeto, que serão aplicadas quando a aplicação real estiver executando.

Aqui nas primeiras linhas podemos ver que temos configurações de server, configurei nesse arquivo o context-path, que eu acreditei ser mais adequado pensando naquilo de versionar minha API, uma vez que eu iria botar um "/v1" em todos os endpoints, valia mais a pena configurar aqui do que em cada um dos endpoints.

```yaml
server:`
  `servlet:`
    `context-path: /v1`
```
A partir daqui eu basicamente fiz a conexão com o banco na parte do datasource, e no jpa eu configurei para usar o dialeto do postgres ao escrever a queries, também defini pra ele não ficar mostrando os sqls que ele executa nos logs.

```yaml
`spring:`
  `datasource:`
    `username: usuario`
    `url: jdbc:postgresql://localhost:5432/db-desafio-votacao`
    `driverClassName: org.postgresql.Driver`
    `password: senha`

  `jpa:`
    `database-platform: org.hibernate.dialect.PostgreSQLDialect`
    `hibernate:`
    `show-sql: 'false'
```

## configs

Na classe a abaixo, eu configuro o Swagger, que é uma biblioteca para documentar a aplicação.
Encima da classe eu anoto ela com a anotação` @Configuration ` para sinalizar o spring que é uma classe de configuração e que ele precisa gerenciar e executar ela antes das outras.

Dentro dessa classe eu tenho um método anotado com `@Bean` para indicar que o método é um bean e precisa ser gerenciado pelo spring.
Aí falando do método em si, ele retorna uma documentação do swagger, a interface que ele gera ao acessarmos o endpoint que eu botei no readme `http://localhost:8080/v1/swagger-ui/index.html#/`, ali eu configurei a o titulo, descrição e versão da API, o resultado está logo abaixo do código.

```java
@Configuration
public class SwaggerConfig {
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("desafio votação")
                        .description("Documentação do desafio sicredi de Daniel Rodrigues ")
                        .version("1.0.0"))
                .components(new Components());
    }
}
```

![image](https://github.com/DRodrigues17/desafio-votacao/assets/91800053/c7c11429-0d2b-475c-b9fc-5768f77396f8)
