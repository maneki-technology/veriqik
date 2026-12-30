# Model language (.vqk)

> **Status:** draft. This document describes the `.vqk` model language as it exists today and
> lists the decisions that are still open. It is not yet a full specification.

Each rule names its source:

- **[lexer]** `src/model/lexer.zig`
- **[parser]** `src/model/parser.zig`
- **[limits]** `src/model/limits.zig`
- **[symbol]** `src/model/symbol.zig`
- **[example]** `examples/model/project.vqk`
- **[design]** a design rule the project has settled that the code doesn't show yet

A rule from [lexer], [parser] or [limits] is what the code does today. A rule from [example]
only is the shape the example uses; the parser does not check it yet. Open decisions are marked
**D1**, **D2** and so on, and are collected in [Open decisions](#open-decisions).

## 1. Lexical structure

### 1.1 Whitespace and comments [lexer]

- Whitespace (space, tab, newline, carriage return, vertical tab, form feed) separates tokens and
  is otherwise ignored.
- A comment starts with `//` and runs to the end of the line. There are no block comments.

### 1.2 Identifiers [lexer] [limits] [symbol]

```
identifier = ( letter | "_" ) { letter | digit | "_" } ;
letter     = "A".."Z" | "a".."z" ;
digit      = "0".."9" ;
```

- Only ASCII letters, digits and `_`. Identifiers are case-sensitive.
- At most 255 bytes.

### 1.3 Keywords [lexer]

`type`, `relation`, `permission`, `condition`, `with`, `in`, `self`

Keywords are reserved and can't be used as names.

### 1.4 Integers [lexer] [parser]

A sequence of decimal digits. In cardinality bounds the value must fit in a u32.

### 1.5 Punctuation and operators [lexer]

| Token | Used in |
| --- | --- |
| `{` `}` `(` `)` `[` `]` | grouping, bodies, cardinality, collection types |
| `:` | relation and parameter declarations |
| `,` | parameter lists, condition bodies |
| `=` | permission declarations |
| `#` | userset references (`Team#member`) |
| `.` | paths (`workspace.members`) |
| `..` | cardinality ranges |
| `\|` `&` `-` | set and qualifier operators |
| `?` | optional qualifiers |
| `!` `==` `!=` `<` `<=` `>` `>=` `*` | lexed, but not used by the example or the parser |

Any other character is an illegal token, and the parser rejects the model.

## 2. Model structure

### 2.1 Declarations [parser]

```
model       = { type_decl | condition_decl } ;
type_decl   = "type" identifier "{" { relation_decl | permission_decl } "}" ;
```

A model is a sequence of type and condition declarations in any mix. Anything else at the top
level is an error.

Not checked yet: unique type, relation and condition names; references to undeclared types;
whether declaration order matters (**D14**).

### 2.2 Relations [parser] [example]

```
relation_decl = "relation" identifier [ cardinality ] ":" relation_expr ;
cardinality   = "[" [ integer ] ".." [ integer ] "]" ;
```

Cardinality [parser]:

| Written | Minimum | Maximum |
| --- | --- | --- |
| no brackets | none | none |
| `[..]` | 0 | unbounded |
| `[..M]` | 0 | M |
| `[N..]` | N | unbounded |
| `[N..M]` | N | M |

The parser doesn't check that N ≤ M. When the minimum and maximum are enforced is **D11**.

Relation expression [example]. The parser stores the expression as a span of tokens up to the
next `relation`, `permission` or `}` and doesn't read it yet; it must not be empty. The shape the
example uses:

```
relation_expr = branch { "|" branch } ;
branch        = subject [ "with" qualifier { "&" qualifier } ] ;
subject       = identifier [ "#" identifier ] ;
qualifier     = "expiration" [ "?" ]
              | identifier [ "?" ]
              | "(" identifier "in" path ")" ;
path          = identifier { "." identifier } ;
```

- **Subject** [example]: a type (`User`), a userset (`Team#member`, every subject in a Team's
  `member` relation), or a predefined value type (`Network`, **D10**).
- **Branches** [example]: `|` lists the subject kinds a relation accepts. Each branch has its own
  `with` clause, as in `Workspace.admin`. That `with` applies to its branch only is a reading of
  the example (**D2**).
- **Qualifiers** [example]: `expiration` (required), `expiration?` (optional), a condition name
  (`allowed_ip`, `allowed_ip?`) or a write constraint (`(u in member)`). `&` joins qualifiers
  (**D3**).

### 2.3 Write constraints [example] [design]

```
"(" variable "in" path ")"
```

- The variable stands for the subject being written. For a userset subject it stands for the
  object: in `Team#member with (t in workspace.team)`, `t` is the Team.
- The path starts on the resource being written: `member`, or `workspace.team` (follow
  `workspace`, then `team`).
- [design] A path can name relations only, never permissions.

Not settled: whether the variable name matters (**D4**), whether the rule is checked only at
write time (**D5**), and whether a path may start from the variable, as in `d.principal` (**D6**).

### 2.4 Permissions [parser] [example]

```
permission_decl = "permission" identifier "=" perm_expr ;
perm_expr       = perm_term { ( "|" | "&" | "-" ) perm_term } ;
perm_term       = path | "(" perm_expr ")" ;
```

- [parser] `permission` is reserved: the parser rejects any type that declares one. No `.vqk` file
  with permissions parses today, including the example.
- [example] `|` is union, `&` is intersection, `-` is difference. A path names a relation or a
  permission on the same type (`member`, `eligible`) or one reached through a relation
  (`team.members`, `workspace.admins`).
- [example] Every expression that mixes operators uses parentheses, such as
  `(member | team.members | service) - banned`. Precedence is **D1**. Arrows through more than one
  relation and recursion are **D12**.

### 2.5 Conditions [parser] [example]

```
condition_decl = "condition" identifier "(" [ parameter { "," parameter } ] ")" "{" body "}" ;
parameter      = identifier ":" value_type ;
value_type     = identifier [ "[" "]" ] ;
```

- [parser] Parameters have a type name, with `[]` for a collection. The body is any tokens up to
  the first `}`, so a body can't contain `}`. The parser doesn't read the body.
- [example] `IpAddress` and `Network` are predefined value types (**D15**).
- [example] In `allowed_ip`, `self.allowed_networks` reads a relation of the Service that the
  condition is attached to, so `self` is the subject of the tuple, not the resource (**D7**).
- [example] The body uses `.any(variable, expression)` and `.contains(value)`. The body language
  is **D13**. Which parameters come from the request and which from stored data is **D8**.

### 2.6 Expiration [example]

`expiration` means every tuple of that branch must carry an expiry. `expiration?` means it may.
What an expired tuple does, and whether it is ever removed, is **D9**.

## 3. Limits [limits]

| Limit | Default |
| --- | --- |
| Source size | 1 MiB |
| Identifier length | 255 bytes |
| Types per model | 1,024 |
| Conditions per model | 1,024 |
| Relations per type | 1,024 |
| Parameters per condition | 64 |
| Distinct identifiers per model | 65,536 |

A model over a count limit is rejected. A syntax error is reported ahead of a count limit.

## 4. Errors [parser] [symbol]

- [parser] `SourceTooLarge`, `TooManyTypes`, `TooManyConditions`, `TooManyRelations`,
  `TooManyParameters`, `IllegalCharacter`, `UnexpectedToken`, `ReservedKeyword` (any
  `permission` today), `CardinalityOverflow`.
- [symbol] `TooManySymbols` (more distinct identifiers than the limit) and `IdentifierTooLong`
  (an identifier over the byte limit), raised when an identifier is interned.

Errors carry no position yet.

## Open decisions

Each item has a suggestion. None of them is decided.

- **D1 Operator precedence in permissions.** Suggestion: no precedence between different
  operators. Mixing `|`, `&` and `-` without parentheses is an error. The example already writes
  every mix this way.
- **D2 What `with` applies to.** Suggestion: the branch it follows, as the example reads.
- **D3 `&` in `with` clauses and in permissions.** The position tells the parser which is which.
  Suggestion: keep `&` and document both meanings, unless readers trip over it.
- **D4 Constraint variables.** The variable always stands for the subject. Suggestion: keep it,
  scoped to its branch, if D6 allows paths from it; drop it otherwise.
- **D5 Constraints: write-time check or always true.** Suggestion: a write-time check for now,
  documented as such. Keeping constraints always true needs an index from each tuple to the grants
  that depend on it.
- **D6 Paths from the constraint variable** (`d.principal in user`). Suggestion: allow one step,
  only through a `[1..1]` relation that can't change once set.
- **D7 What `self` means in a condition.** Suggestion: say it in the signature, such as
  `condition allowed_ip(self: Service, source_ip: IpAddress)`, so a condition can't be attached to
  the wrong type.
- **D8 Where condition parameters come from.** The request, stored data, or both. Suggestion:
  parameters come from the request; stored data is read through `self` only.
- **D9 Expired tuples.** Suggestion: ignored by checks from the moment they expire, and kept for
  audit until an explicit cleanup.
- **D10 Value types as relation subjects** (`relation allowed_networks: Network`). Suggestion:
  decide whether values belong in relations or in a separate attribute declaration, since they
  need different storage and queries.
- **D11 Cardinality enforcement.** When a minimum applies, on the first write or on every write,
  and whether N ≤ M is checked. Suggestion: check N ≤ M when the model loads, and enforce the
  maximum on every write.
- **D12 Arrows.** Whether a path may follow more than one relation, and whether a permission may
  refer to itself through an arrow (a folder tree). Suggestion: allow recursion with a fixed
  depth limit in [limits].
- **D13 The condition body language.** Suggestion: a small typed expression language with a
  fixed set of functions, checked when the model loads.
- **D14 Declaration order.** Suggestion: any order; resolve names after parsing.
- **D15 Predefined value types.** Today only `IpAddress` and `Network` appear. Suggestion: list
  them here, with their functions (`contains`).
