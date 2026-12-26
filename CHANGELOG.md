# @repost/sdk-jvm

## 1.4.0

### Minor Changes

- [#760](https://github.com/repost-sh/monorepo/pull/760) [`352f81e`](https://github.com/repost-sh/monorepo/commit/352f81efccdd772f48d1d18b9fc1f956dc450375) Thanks [@schulzfel](https://github.com/schulzfel)! - A sample payload lists its fields in the order the `.repost` schema declares them. Each object in an event type's JSON Schema now carries that order, as `x-propertyOrder`: the wire names of its properties, nested objects and list items included.

  ```json
  {
    "type": "object",
    "properties": {
      "amount": { "type": "string" },
      "status": { "type": "string" }
    },
    "x-propertyOrder": ["amount", "status"],
    "required": ["amount", "status"]
  }
  ```

  The samples and the field lists in the event docs, the customer portal and the dashboard follow it. They followed the order in which the schema was stored, shorter names first.

  **Upgrading needs one migration.** Every event type's JSON Schema gains the list, so until you record it, `repost schema migrate status` reports unmigrated changes and `repost schema migrate deploy` stops on them. Run `repost schema migrate dev --name property_order` with this CLI, commit the migration and the regenerated clients, then deploy. CI that installs the latest CLI needs that commit first.
  - **No version changes.** The migration is `(metadata only)`, and the deploy plan does not call it breaking. Samples follow the declared order once it is deployed.
  - **Reordering fields.** Moving a field within a model changed nothing that `migrate dev` recorded. From now on it is a metadata-only migration.
  - **Generated clients.** Regenerate once: the `schemas.json` in a client gains the lists. The Gradle and Maven plugins of this release use the same schema engine, and `Repost.Client.MSBuild` packs it.
  - **`import svix`.** The latest version of each event type in the initial migration carries the lists. A schema in the export that has an `x-propertyOrder` is imported in that order, so a `schemas.json` that Repost wrote keeps its order; a list that does not name every property of its object once fails the import.
  - **Validators.** `x-propertyOrder` says nothing about which payloads are valid. A validator that refuses keywords it does not know has to be told of it: for Ajv in strict mode, `ajv.addKeyword("x-propertyOrder")`.

## 1.3.0

### Minor Changes

- [#752](https://github.com/repost-sh/monorepo/pull/752) [`6ada409`](https://github.com/repost-sh/monorepo/commit/6ada409363da503a4bda258ee9dd6709b1029913) Thanks [@schulzfel](https://github.com/schulzfel)! - A `.repost` schema can say what its data looks like. `@example(value)` on a model's field is that field's example, and `@example({ field: value })` on an `event` gives the fields whose example differs for that event:

  ```repost
  model Payment {
    amount String        @example("1234.00")
    status PaymentStatus @example(APPROVED)
  }

  event PaymentReturned {
    type      @type(Payment.returned)
    data      Payment
    timestamp DateTime

    @example({ status: RETURNED })
  }
  ```

  `repost schema validate` checks each example against the field's type. A string on an `Int`, a name that is not a member of the enum, `null` on a field that is not optional and a field the model does not declare are errors (`E079` to `E084`), each at the value or the key at fault, and the VS Code extension underlines it. Keys and enum members are the names the schema declares: where one is a `@map` wire name, the error names the one to write.

  Each event type's JSON Schema carries the value as `examples` on the property, resolved for that event. The sample payload in the event docs, the customer portal and the dashboard, the request snippets, **Try it**, a portal test event and `repost send event-types sample` show or send it, where they had `"string"` and `0`. Examples are public: never write a real customer's data, a secret or a token in one.
  - **No migration, one regeneration.** A schema without `@example` compiles to the JSON Schema it did before, so `repost schema migrate status` stays up to date. A generated client records the version of the compiler that wrote it, so `repost schema generate --check` reports drift until you run `repost schema generate` with this CLI and commit the result.
  - **Versions.** Adding, changing or removing an example is `(metadata only)` in `repost schema migrate dev` and never bumps a version. The pages show it once that migration is deployed.
  - **Samples.** A sample takes a property's first example before its `default`, and reaches any depth, where it stopped five levels down. An app that installed the registry's `event-format` item gets the same builder with `npx shadcn@latest add @repost/event-format --overwrite`.
  - **Generated clients.** A field's doc comment ends with its example, as `Example: "1234.00"`, in every language.
  - **Lists and objects.** A list or an object in an attribute can span lines, and `repost schema fmt` writes one with a line break after its opening bracket one item per line. What it can put right is not an error: it removes a comma after the last item, also after the last argument of an attribute, where `validate` refused one; it writes a key in quotes without them, and the comma between two members of an object that only a line break separates. A comment inside the brackets is an error.
  - **Deploy plan.** An edit to a description or an example inside a list of models is no longer called breaking, and a property removed there is named, as `lines[].sku`.
  - **Request snippets.** A value or a key of the body can no longer end its string, or run as code when a reader runs the snippet. It could in curl, Python, JavaScript, Node.js, Ruby, PHP, Rust, Swift, Objective-C, C, Kotlin, Crystal and Clojure, by a backslash, a quote, `#{...}`, `$name` and a few rarer forms; a sample could already hold such a string, from a `@default` or a `@map` name. The PHP snippet no longer doubles its indentation at each level of nesting, which made a deeply nested body enormous. Each language is rendered from the whole request again: twelve had lost the `content-type` header, and PowerShell, whose snippet failed and was left out, is among them now. A `null`, a list of one, a whole number past 32 or 64 bits and a field named `body` are written as each language takes them, and the HTTP snippet counts the bytes of a body that is not ASCII.
  - **Generated types.** A description, a wire name or an enum value can no longer end the comment or the string it is written into, and run as code when a reader compiles what **Generate types** or `repost send event-types generate-types` gave them. It could in 24 of the 27 languages, by `*/`, a line end, a quote, `#{...}` and a few rarer forms. The types of a catalog without such text are the same as before. Where a name or a value holds an apostrophe or a character outside ASCII, PHP, Elm, Haskell, Scala and Smithy now write a form their compiler reads, where they wrote one it refused (`'it's'` in PHP, `\U0001f680` in Elm and Haskell), Elixir writes the character as an escape, and C# writes `&` and `<` of a description as `&amp;` and `&lt;`, as its XML comments need. Nor can a description become a test that a runner executes (`cargo test`, `python -m doctest`, `deno test --doc`, ExUnit's and Haskell's `doctest`, `sbt-doctest`): a fenced code block or a prompt (`>>>`, `iex>`) in it is written as the text it is, so a fenced block no longer renders as code in the docs of Rust, TypeScript, Flow and Scala types. A bidirectional control character in a description, a name or a value is written as its escape.
  - **`fmt` and `validate`.** `repost schema fmt` shows the syntax errors of a file it cannot format, with their lines, and no longer ends with `All N file(s) already formatted.` when one could not be read. `repost schema validate` names a schema directory once, with how many files it holds, where it listed every file. The help of `--dry-run` says what it prints with `--environment`: the environment's plan.
  - **`repost send`.** The human view writes a control character in a value, a key or a warning as text (`\u001b`), so an escape sequence in a payload or a catalog cannot act on your terminal; `--json` is unchanged. Over MCP and the API, `send_event_type_sample`, both `send_sample` tools and `send_request_snippets` build from the deployment or the version their selector names, where they used the current schema whatever it said.
  - **MCP.** Each tool's output schema is the `repost.send.envelope/v1` envelope the tool answers, with the operation's output as its `data`. A client that checks an answer against the listed schema, as the official SDK's does, no longer refuses the tools.

  **Six things `repost schema validate` accepted are now errors.**
  - `tags String[]? @default("new")` wrote a default that the list's own JSON Schema refuses, while `@default(["new"])` was refused. An optional list now takes a list, as `String[]` does.
  - A `Float` default too large to be a number is refused.
  - `@description(value: "...")` on a `model` or an `event` block. The text of a block's description is written unnamed or as `text:`, as a field's is; any other name was read as the text.
  - A field of type `Unsupported("...")`. It validated, and `generate` and `migrate dev` then failed.
  - `ids String[] @default(uuid())`. A function gives one value, and the generated client held one where the schema says a list. A list field takes a list.
  - `__proto__` as a wire name (`@map("__proto__")`) or as a key inside a `Json` default or example (`E086`). A JavaScript reader takes it for an object's prototype, so the payload would lose the key, and the event's catalog page did not load.

  Some messages changed for input that was already refused. A `DateTime` or an `Int` default that is not one no longer ends with the parser's own words, unless they say why. A single value as the default of a list of an enum says that a list field takes a list. On a block, a second `@description` is reported on both (`E006` twice), and a second argument to one is `E007`, where it was `E004`. An attribute that stands where it does not belong, such as `@description` on an enum value or `@default` on a field that holds a model, is rule `E085`, with the hint to move or remove it, where it was `E007` with a hint about its arguments; the messages are the same. A block-level `@description` or `@example` on a block that takes none is `E085` too, where it was `E076`, and its message now begins `Error parsing attribute "@example":` as the others do. An attribute the language does not have, such as `@id`, `@unique` or `@@index`, is `E008` with the hint to remove it, where it was `E007` or `E076`; its message is the same without the `Error parsing attribute` or `Error validating` it began with.

  A CLI older than this one refuses a schema that uses `@example`: as an attribute it does not know (`E008` on a field, `E076` on an event), or, where a value spans lines, as lines it cannot read. Upgrade it in CI and in your repository together. The Gradle and Maven plugins of this release use a schema engine that reads it, and `Repost.Client.MSBuild` packs it.

## 1.2.1

### Patch Changes

- [#733](https://github.com/repost-sh/monorepo/pull/733) [`aaa3bf7`](https://github.com/repost-sh/monorepo/commit/aaa3bf7e7cd3653c5b5cc42c06b6f7023bf91ab1) Thanks [@schulzfel](https://github.com/schulzfel)! - The schema engine has a version of its own for the code generator CLI 2.6.0 introduced.
  - **Java and Kotlin.** Version 1.2.0 was not published. This release has its changes, and the Gradle and Maven plugins generate the same clients as the CLI: a send takes the customer's name. A client generated with CLI 2.6.0 needs `sh.repost:repost-client` 1.2.0 or later, so this version.
  - **.NET.** `Repost.Client.MSBuild` packs the same generator as 1.3.0, under its new version number.
  - **CLI.** `repost schema generate` writes the new engine version beside the clients it generates.

## 1.2.0

### Minor Changes

- [#730](https://github.com/repost-sh/monorepo/pull/730) [`1540779`](https://github.com/repost-sh/monorepo/commit/154077910141e374030e27f4782d993529640a26) Thanks [@schulzfel](https://github.com/schulzfel)! - A send can name its customer. The optional customer name goes out as the Publish API's `customerName` field, exactly as given: Repost creates a new customer with that name, or renames an existing one whose stored name differs, at most once a minute. Without it the stored name is left as it is, and a publish that repeats the stored name writes nothing. The dashboard shows the name in place of the customer ID.
  - `@repost/client`: `customerName` in the send input.
  - `@repost/sdk-go`: `SendInput.CustomerName` and `CustomerName` on every generated input struct; an empty string leaves it out.
  - `@repost/sdk-python`: the `customer_name=` keyword on `Runtime.send`, `repost_client.send` and every generated send method.
  - `@repost/sdk-jvm`: `SendOptions.Builder.customerName(String)`; generated Kotlin send methods take `customerName: String? = null`.
  - `@repost/sdk-dotnet`: `SendInput(customerId, data, idempotencyKey, customerName)` and `SendInput.CustomerName`; generated inputs carry `CustomerName`. `Repost.Client.MSBuild` packs the schema compiler that emits it.
  - `@repost/cli`: `repost schema generate` emits the option in every language, so a regenerated client needs the runtime release that adds it: `@repost/client` 1.7.0, `repost-go` v0.5.0, `repost-client` 0.6.0 on PyPI, `sh.repost` 1.2.0 or `Repost.Client` 1.3.0. The command prints which, and the client refuses an older runtime when it is constructed, naming the release to upgrade to. In Go, Java, Kotlin and C#, it does not compile on one. `repost send messages publish` takes `--customer-name`, and the MCP tool `send_message_publish` takes `customerName`.

  Each runtime states what it offers a generated client as its runtime level: `RUNTIME_LEVEL` in TypeScript and Python, `RuntimeLevel` in Go, `RepostRuntime.level()` on the JVM and `RepostRuntime.Level` in C#. Clients generated before this release work on the new runtimes unchanged.

## 1.1.1

### Patch Changes

- [#627](https://github.com/repost-sh/monorepo/pull/627) [`afabc1d`](https://github.com/repost-sh/monorepo/commit/afabc1dcc4c607d8c31eb357c1fa1920312d9aec) Thanks [@schulzfel](https://github.com/schulzfel)! - `repost-client-kotlin` no longer publishes a strict `org.jetbrains:annotations` 23.0.0 constraint. Every release from 1.0.16 to 1.1.0 did, so a Gradle consumer that used a newer `org.jetbrains:annotations`, such as 26.0.2, failed to resolve its runtime classpath. Maven 3 consumers are unaffected: they resolve the Kotlin stdlib's 13.0 from both versions.

- [#623](https://github.com/repost-sh/monorepo/pull/623) [`22438f0`](https://github.com/repost-sh/monorepo/commit/22438f0ae21eec41db7673edf24df9f3748b707d) Thanks [@schulzfel](https://github.com/schulzfel)! - The JVM SDK reports its own version. In 1.1.0, the runtime's user agent (`repost-jvm/1.0.0`) and the OpenTelemetry instrumentation version said 1.0.0. The Maven plugin's help and its compile-graph check already used 1.1.0, but its engine request (`pluginVersion`) and its incremental-state hash used 1.0.0, and so did the Gradle plugin's engine request.

- [#628](https://github.com/repost-sh/monorepo/pull/628) [`54ee832`](https://github.com/repost-sh/monorepo/commit/54ee832e42499cd68a52ecee58f0c53b60f87f18) Thanks [@schulzfel](https://github.com/schulzfel)! - The Spring Boot starter compiles and tests on Spring Boot's managed versions, as a Boot application resolves them: its Boot 4.0 lane compiles against Boot 4.0's dependency management and its Boot 4.1 lane tests on Boot 4.1's. The starter's POM, Gradle module metadata and jars are unchanged; its compile classpath, and with it the released SBOM, moves to Boot 4.0's OpenTelemetry 1.55.0 and commons-logging 1.3.6 and lists `spring-boot-dependencies` 4.0.7.
