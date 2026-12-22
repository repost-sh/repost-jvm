# @repost/sdk-jvm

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
