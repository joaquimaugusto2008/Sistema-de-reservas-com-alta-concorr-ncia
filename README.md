# Sistema de Reservas com Alta Concorrência

Sistema de reserva de ingressos para eventos (assentos numerados), focado em
evitar overbooking quando muitos usuários disputam o mesmo assento ao mesmo tempo.

## Stack
- Java 25
- Spring Boot 4.2 (Web MVC, Data JPA, Validation)
- PostgreSQL
- Lombok

## Como rodar
Pré-requisitos: JDK 25 e Docker.

```bash
./mvnw spring-boot:run
```

> O banco PostgreSQL (Docker Compose) ainda será configurado.

## Fluxo de branches
- `main`: versões estáveis. Recebe PR apenas da `develop` (ou `hotfix/*`).
- `develop`: branch de integração, sempre a mais atualizada.
- `feature/*`, `fix/*`: criadas a partir da `develop`, voltam por Pull Request.

Commits seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/)
(`feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `chore:`).
