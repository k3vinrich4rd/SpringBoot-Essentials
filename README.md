# Spring Boot Essentials (Anime API)
> 📘 Repositório de estudo · curso DevDojo (Spring Boot) · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

SpringBoot2 

## O que pratiquei aqui
- CRUD de animes com MapStruct (`AnimeMapper`) e DTO de request (`AnimePostRequestBody`)
- Tratamento global de erros (`RestExceptionsHandler`, `ExceptionDetails`, `ValidationExceptionDetails`)
- 13 testes com `@Mock`/`@InjectMocks` e um `SpringClient` para consumir a própria API

## Stack
- Java 11 · Spring Boot 2.7.14 · JPA · Bean Validation · MapStruct · PostgreSQL · H2 · Lombok · Maven

## Como rodar
Suba o PostgreSQL com o `docker-compose.yml` (aplicação em `localhost:5441`, banco `anime`) e rode:
```bash
./mvnw spring-boot:run
```
Testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/academy/devdojo/springboot2essentials/controller/AnimeController.java`](src/main/java/academy/devdojo/springboot2essentials/controller/AnimeController.java) — endpoints
- [`src/main/java/academy/devdojo/springboot2essentials/handler/RestExceptionsHandler.java`](src/main/java/academy/devdojo/springboot2essentials/handler/RestExceptionsHandler.java) — erros globais
- [`src/main/java/academy/devdojo/springboot2essentials/mapper/AnimeMapper.java`](src/main/java/academy/devdojo/springboot2essentials/mapper/AnimeMapper.java) — MapStruct

## O que eu faria diferente hoje
- Adicionar segurança (Spring Security + JWT) e paginação padronizada.
- Migrar para Spring Boot 3/4 com `record` nos DTOs.
