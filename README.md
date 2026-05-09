# ddd-value-objects

An opinionated [Claude Skill](https://agentskills.io/specification) for designing value objects in a Domain-Driven Design project on Quarkus. When an AI coding agent is modeling Money, EmailAddress, Address, a typed ID wrapper, or any other class with no identity and equality by value, this skill loads into context and tells it the canonical shape: **a plain Java record with validation in the canonical constructor — no `jakarta.persistence` imports, no `@Embeddable`**.

The full guidance lives in [`SKILL.md`](./SKILL.md). The short version:

- **A value object is a plain Java `record`** in `<bc>.domain`. Records give you immutability, value-based `equals`/`hashCode`/`toString`, and a compact declaration without boilerplate.
- **No `jakarta.persistence.*` imports on the record.** No `@Embeddable`, no `@Id`, no `@Column`. Domain depends on nothing in your code (per `ddd-foundations`); the persistence layer maps the record to columns — or to its own `@Embeddable` mirror class in `<bc>.infrastructure` — via the repository implementation (per `ddd-repositories`).
- **Validate in the canonical (compact) constructor.** `public Money { Objects.requireNonNull(currency); if (amount.signum() < 0) throw ...; }`.
- **Normalize via canonical-constructor reassignment.** `value = value.trim().toLowerCase()` inside the compact constructor.
- **Equals by value.** Records produce equality automatically. Don't override.
- **Immutable.** No setters. No mutating methods. Operations like `Money.plus(other)` return a *new* `Money`.
- **Never `@Id` on a value object.** Identity makes it an entity (per `ddd-aggregates`).
- **Behavior on the value, not in a service.** `Money.plus`, `EmailAddress.domain()` — operations belong to the value's own type. A `MoneyService.add(BigDecimal, BigDecimal, String, String)` taking primitives is the smell that the value object should have been born.
- **Typed ID wrappers are value objects too.** `record OrderId(UUID value) {}` makes argument-swap mistakes (`placeOrder(UUID, UUID)`) a compile error.
- **Don't use Lombok `@Value` or `@Data`.** Records already do what `@Value` was designed for, without an annotation processor.

The named failure mode this skill prevents is **primitive obsession** — modeling money as `BigDecimal amount + String currency` two-fields, modeling email as raw `String email`, threading `(BigDecimal, String)` pairs through method signatures.

The skill also ships an Excuse / Reality table for resisting the rationalizations captured in baseline pressure tests: "BigDecimal and String are simpler — a wrapper is over-engineering," "JPA needs a no-arg constructor and setters, so records are awkward," "Lombok `@Value` removes the boilerplate," "records can't have validation logic — they're just data carriers," "adding a typed `OrderId` wrapper around `UUID` is over-engineering."

## Installation

The skill is a single `SKILL.md` file with YAML frontmatter. Drop the directory containing it into your agent's skills location.

### Claude Code

User-level (active across every project):

```bash
git clone https://github.com/jeremyrdavis/ddd-value-objects.git ~/.claude/skills/ddd-value-objects
```

Project-level (active only in one project):

```bash
git clone https://github.com/jeremyrdavis/ddd-value-objects.git <your-project>/.claude/skills/ddd-value-objects
```

### Other agents

| Agent | Skills directory |
|---|---|
| Codex | `~/.agents/skills/ddd-value-objects/` |
| Copilot CLI | follow Copilot's plugin install docs; the skill is loaded by the same `Skill` tool |
| Gemini CLI | follow Gemini's `activate_skill` docs |

Only the directory containing `SKILL.md` is required. The other files in this repo (`README.md`, `LICENSE`) are repo metadata and don't affect skill loading.

## How triggering works

Agents read the `description:` field in `SKILL.md`'s YAML frontmatter to decide whether to load the body of the skill into context. The current trigger fires when the agent is:

- designing or modifying a value object (`Money`, `EmailAddress`, `Address`, etc.) or a typed ID wrapper (`OrderId`, `CustomerId`)
- reviewing a diff with raw `BigDecimal amount + Currency currency` (or `String currency`) two-field declarations on an entity
- reviewing a diff with raw `String email` / `String sku` / `String phoneNumber` fields on a domain class
- declaring a JavaBean class with setters as a "value object"
- writing hand-rolled `equals`/`hashCode`/`toString` on a value-shaped class
- adding a `*Validator` companion class for a value-shaped type
- writing a mutating method (`this.amount = ...`) on a class that should be immutable
- using Lombok `@Value` or `@Data` on a value-object class
- placing `@Id` on a value-object record (the type is an entity now — apply `ddd-aggregates`)
- writing `import jakarta.persistence.*` (or any JPA annotation) on a value-object record in `<bc>.domain`

If you want to broaden or narrow that trigger, edit the `description:` field — that's the part agents read every time.

## Companion skills

This skill assumes the layering and term definitions from `ddd-foundations` and pairs with the rest of the DDD bucket:

- **[ddd-foundations](https://github.com/jeremyrdavis/ddd-foundations)** — the layering map (`domain` / `application` / `infrastructure` / `interfaces.rest`) and the package value objects live in.
- **[ddd-aggregates](https://github.com/jeremyrdavis/ddd-aggregates)** — aggregates that own and embed these value objects (`Order` embeds `Money`; `Customer` embeds `EmailAddress`).
- **[ddd-services](https://github.com/jeremyrdavis/ddd-services)** — application service vs domain service: how value objects flow through use cases.
- **[ddd-repositories](https://github.com/jeremyrdavis/ddd-repositories)** — repository interfaces use typed ID wrappers (`OrderId`, `CustomerId`) at their method signatures.
- **[ddd-domain-events](https://github.com/jeremyrdavis/ddd-domain-events)** — events are also records; the canonical-constructor validation rule applies to event payloads.
- **[ddd-repositories](https://github.com/jeremyrdavis/ddd-repositories)** — the persistence-layer mapping that turns a value-object record into columns or a sibling `@Embeddable` mirror class in `<bc>.infrastructure`.
- **[quarkus-skill-persistence](https://github.com/jeremyrdavis/quarkus-skill-persistence)** — Hibernate ORM 6 mechanics for the persistence-layer types that *do* use `@Embeddable`. Those concerns live in `<bc>.infrastructure`, not in the domain record.

## Authoring methodology

This skill was developed and verified using the [`superpowers:writing-skills`](https://github.com/anthropics/claude-code-plugins) RED-GREEN-REFACTOR workflow:

1. **RED** — run a multi-pressure scenario against a subagent without the skill loaded; capture the verbatim wavering rationalizations the agent almost acted on (primitive-obsession-is-simpler, JPA-needs-setters, Lombok-removes-boilerplate).
2. **GREEN** — write the skill addressing those specific rationalizations; re-run; verify the agent now picks the right shape and cites the rule.
3. **REFACTOR** — capture any new rationalizations that surface and add them to the rule list, the Anti-patterns table, or the Excuse / Reality table.

The Excuse / Reality table is built from rationalizations real subagents produced in baseline tests — including the most seductive one in this domain ("BigDecimal and String are simpler — a wrapper is over-engineering"), with the verbatim defeater ("Validation that lives somewhere else than the type is validation that will be bypassed").

## License

MIT — see [`LICENSE`](./LICENSE).

## Contributions

PRs welcome, especially:

- Pressure-test scenarios that surface rationalizations the current skill doesn't address (compliance/auditor framing — "auditor wants the email validator centralized for SOC 2," internal-precedent / cargo-cult, exhaustion).
- Coverage for value-object evolution: schema changes, splitting a value object, currency-conversion methods, range types (`DateRange`, `MoneyRange`).
- Guidance for sealed interfaces / pattern matching as a value-object union (`sealed interface PaymentMethod permits CreditCard, ACH, Wire`).

When proposing a rule change, please include the pressure scenario you used to validate it.
