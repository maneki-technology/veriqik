# Veriqik

A purpose-built database for fine-grained authorization.

> **Status:** early development. Only the authorization model lexer and parser exist today;
> storage and permission checks are not implemented yet.

## Authorization model

Models are written in `.vqk` files using types, relations, permissions, and conditions:

```
type User {}

type Team {
  relation member: User with expiration?
  permission members = member
}

type Project {
  relation workspace[1..1]: Workspace
  relation reader: User | Team#member
  relation banned: User

  permission read = reader - banned
}
```

See [`examples/model/project.vqk`](examples/model/project.vqk) for a complete example.

## Requirements

- [Zig](https://ziglang.org/download/) 0.17.0 or newer

## Development

```sh
zig build            # build
zig build test       # run tests
zig build style      # check formatting and TigerStyle rules
```

Enable the pre-commit hook to run the style check before each commit:

```sh
git config core.hooksPath .githooks
```

## License

[MIT](LICENSE)
