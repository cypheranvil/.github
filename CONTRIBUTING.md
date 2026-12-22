# Contributing · Contribuir

[English](#english) · [Español](#español)

## English

1. **Open an issue first** for anything larger than a small fix, so we can agree on the approach.
2. **Fork and branch** from `main`: `feat/short-description`, `fix/short-description` or `docs/short-description`.
3. **Keep changes small.** One pull request, one purpose.
4. **Add tests** for new behaviour and for every bug you fix.
5. **Run the checks** for the language before you push:

| Language | Checks |
|---|---|
| Rust | `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` |
| Go | `gofmt -l .`, `go vet ./...`, `go test -race ./...` |
| Ada/SPARK | Build without warnings; run `gnatprove` where the project uses SPARK |

If the repository's README gives other commands, follow those.

**Cryptography.** Do not add home-made primitives to production code. Cite the standard or paper you implement and include its official test vectors.

**Dependencies.** Justify each new one in the pull request.

**Secrets.** Never commit keys, tokens or real data, including in tests.

Security flaws do not go in issues or pull requests: follow the [security policy](https://github.com/cypheranvil/.github/blob/main/SECURITY.md).

By contributing, you agree that your work is published under the license of the repository.

## Español

1. **Abre antes un issue** para todo lo que no sea un arreglo pequeño, así acordamos el enfoque.
2. **Haz un fork y una rama** desde `main`: `feat/descripcion-corta`, `fix/descripcion-corta` o `docs/descripcion-corta`.
3. **Cambios pequeños.** Un pull request, un propósito.
4. **Añade pruebas** para lo nuevo y para cada fallo que corrijas.
5. **Pasa las comprobaciones** del lenguaje antes de subir:

| Lenguaje | Comprobaciones |
|---|---|
| Rust | `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` |
| Go | `gofmt -l .`, `go vet ./...`, `go test -race ./...` |
| Ada/SPARK | Compilar sin avisos; ejecutar `gnatprove` donde el proyecto use SPARK |

Si el README del repositorio indica otros comandos, sigue esos.

**Criptografía.** No añadas primitivas caseras a código de producción. Cita la norma o el artículo que implementas e incluye sus vectores de prueba oficiales.

**Dependencias.** Justifica cada dependencia nueva en el pull request.

**Secretos.** No subas nunca claves, tokens ni datos reales, tampoco en las pruebas.

Los fallos de seguridad no van en issues ni en pull requests: sigue la [política de seguridad](https://github.com/cypheranvil/.github/blob/main/SECURITY.md).

Al contribuir, aceptas que tu trabajo se publique bajo la licencia del repositorio.
