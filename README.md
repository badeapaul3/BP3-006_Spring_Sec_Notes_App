# Spring Security Notes App

A Spring Boot application built to work through Spring Security end to end: stateless JWT authentication,
password hashing, role-based access control and per-user data scoping.

## What it covers

- **Authentication** â€” registration and login issuing signed JWTs
- **Authorisation** â€” role checks on protected endpoints
- **User scoping** â€” notes belong to their owner and are not visible across accounts
- **Persistence** â€” Spring Data JPA against PostgreSQL

## Configuration

The database password is read from the environment:

| Variable | Purpose |
| :--- | :--- |
| `DB_PASSWORD` | PostgreSQL password |

```bash
cp .env.example .env    # then fill in a real value
```

> **Note:** an earlier commit contained a literal database password. History was rewritten to remove it
> and the configuration now reads from the environment.

## Running it

```bash
git clone https://github.com/badeapaul3/BP3-006_Spring_Sec_Notes_App.git
cd BP3-006_Spring_Sec_Notes_App
./mvnw spring-boot:run
```

## Why it exists

This is a deliberate study repository: the point is the security configuration, not a product. The
companion piece with the same JWT approach in a full application is
[BP3-002_SBeCom](https://github.com/badeapaul3/BP3-002_SBeCom).

## Known limitations

No automated tests; the focus was on the configuration itself.

## License

MIT â€” see [LICENSE](./LICENSE).
