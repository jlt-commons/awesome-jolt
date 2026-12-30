# Awesome Jolt

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of libraries, tools, and resources for [Jolt](https://github.com/jolt-lang/jolt), a Clojure implementation that runs on Chez Scheme.

Jolt reads Clojure source, analyzes it to a host-neutral IR, and emits Scheme
that runs on [Chez](https://cisco.github.io/ChezScheme/) by default, or on
Gambit compiled to JavaScript for the browser. The compiler is self-hosted,
written in Clojure, and produces a single native binary with no JVM or Chez
install required, so it starts fast and runs light. Read the
[rationale](https://jolt-lang.net/docs/rationale.html) for why Chez Scheme,
or jump straight to [Getting Started](https://jolt-lang.net/docs/getting-started.html).

## Contents

- [Language and Compiler](#language-and-compiler)
- [Getting Started](#getting-started)
- [Official Libraries](#official-libraries)
- [Community Projects](#community-projects)
- [Applications and Libraries](#applications-and-libraries)
- [JVM and Clojure Libraries That Run on Jolt](#jvm-and-clojure-libraries-that-run-on-jolt)
- [Tooling, Testing and Examples](#tooling-testing-and-examples)
- [Documentation and Guides](#documentation-and-guides)
- [Ecosystem Infrastructure](#ecosystem-infrastructure)
- [Related Projects](#related-projects)
- [Community and Support](#community-and-support)
- [Contributing](#contributing)
- [License](#license)

## Language and Compiler

- [jolt](https://github.com/jolt-lang/jolt) - The core project: a self-hosted Clojure implementation that compiles to Chez Scheme by default, or to Gambit compiled to JavaScript for the browser. Ships a Clojure-compatible standard library.

## Getting Started

- [Getting Started guide](https://jolt-lang.net/docs/getting-started.html) - Installation for Linux and macOS: prebuilt binaries, Homebrew, or building from source.
- [homebrew-jolt](https://github.com/jolt-lang/homebrew-jolt) - The Homebrew tap (`brew install jolt-lang/jolt/jolt`), a formula that installs prebuilt binaries or builds from source.
- [deps.edn Internals](https://jolt-lang.net/docs/tools-deps.html) - How Jolt resolves dependencies straight from git repositories with no Maven involved, cached at `~/.jolt/gitlibs`.

## Official Libraries

First-party libraries maintained in the [jolt-lang](https://github.com/jolt-lang) organization. Many bind native code through Jolt's FFI to cover ground the JVM would get from `java.*`.

### Database and Storage

- [db](https://github.com/jolt-lang/db) - `jdbc.core` for Jolt: PostgreSQL and SQLite access binding `libpq` and `libsqlite3` through the FFI, running real `clojure.jdbc` and a `next.jdbc`-shaped surface with no JVM.
- [doltera](https://github.com/jolt-lang/doltera) - A pure-Jolt MySQL-protocol client for [Dolt](https://github.com/dolthub/dolt), speaking directly to `dolt sql-server` over TCP: handshake, `mysql_native_password` auth, packet framing, and prepared statements.

### Networking and Web

- [http-client](https://github.com/jolt-lang/http-client) - An HTTP client over POSIX sockets, OpenSSL for TLS, and zlib. Runs `clj-http-lite` unmodified.
- [ring-chez-adapter](https://github.com/jolt-lang/ring-chez-adapter) - A Ring adapter for serving HTTP, binding BSD sockets directly through the FFI, plus middleware whose Ring originals need a JVM library: multipart file uploads, gzip, and static files.
- [multipart](https://github.com/jolt-lang/multipart) - An RFC 7578 `multipart/form-data` parser for Clojure and Jolt, ported from [defnull/multipart](https://github.com/defnull/multipart), with an incremental push parser for streaming a body chunk by chunk and a `parse-form-data` call for parsing it all at once.
- [router](https://github.com/jolt-lang/router) - A routing trie that mirrors `reitit.Trie`, so `reitit-core` runs on Jolt unmodified.

### Serialization and Parsing

- [transit-jolt](https://github.com/jolt-lang/transit-jolt) - Transit (JSON) read and write.
- [jolt-fressian](https://github.com/jolt-lang/jolt-fressian) - [Fressian](https://github.com/Datomic/fressian) binary serialization, the format Datomic and `clojure.data.fressian` use, wire-compatible both ways and gated against a real JVM Fressian reader and writer.
- [xml](https://github.com/jolt-lang/xml) - `clojure.xml/parse` over libxml2, plus a `clojure.data.xml` emit API.
- [yaml](https://github.com/jolt-lang/yaml) - YAML load and dump over the system libyaml, with `jolt.yaml` and `clj-yaml.core` compatible APIs.

### Cryptography

- [crypto](https://github.com/jolt-lang/crypto) - OpenSSL bindings through the FFI for hashing, HMAC, and ciphers. Backs `ring-defaults`' session and CSRF crypto.

### Logging Metrics and Tracing

- [logging](https://github.com/jolt-lang/logging) - A logging API with a native backend that drives `clojure.tools.logging`.
- [otel](https://github.com/jolt-lang/otel) - An OpenTelemetry SDK: tracing (`with-span`, W3C Trace Context propagation) and metrics (counters, histograms), exported over OTLP. Reads the standard `OTEL_*` environment variables, and every API has a no-op fallback.

### Date and Time

- [time](https://github.com/jolt-lang/time) - The formatting and zone layer of `java.time` (`DateTimeFormatter`, `ZoneOffset`/`ZoneId`, `ZonedDateTime`/`OffsetDateTime`, localized formatting, `java.util.Locale`), plus [tick](https://github.com/juxt/tick)'s idiomatic API on top. The base value types (`Instant`, `LocalDate`, `Duration`, `Period`, ...) ship in core with no dependency; this library adds the rest.

### Math and Primitives

- [primitive-math](https://github.com/jolt-lang/primitive-math) - A compatibility port of [primitive-math](https://github.com/clj-commons/primitive-math), so code written against it (`clj-uuid`'s bit operations, for one) runs unchanged. Jolt has no primitive types, so this is about compatibility rather than speed.

### Process and Shell

- [babashka/process](https://github.com/babashka/process) - Built into Jolt, so there's nothing to add to `deps.edn`. Jolt vendors the upstream library unchanged and loads it as `babashka.process` for shelling out and managing sub-processes. The old jolt-lang/process fork is gone now that Jolt reads the library's `:clj` branch.

### The Glimmer GUI Toolkit

Glimmer is Jolt's reactive GUI toolkit. One portable core plus a backend per platform.

- [glimmer](https://github.com/jolt-lang/glimmer) - The portable core: Reagent-style reactive atoms, components that return hiccup, and a reconciler that patches the live widget tree in place. Widgets come from a backend, so the same components render as GTK widgets or as text in a terminal.
- [glimmer-gtk](https://github.com/jolt-lang/glimmer-gtk) - The GTK4 backend: widget constructors, prop setters and `:on-*` signals bound through the FFI, and the `g_application_run` app loop, including the main-thread marshalling that keeps nREPL-driven UI development safe.
- [glimmer-tui](https://github.com/jolt-lang/glimmer-tui) - The terminal backend, over ncursesw: a widget set, box layout, painting, and an input loop with keyboard focus and mouse support. Needs nothing installed beyond what macOS and Linux already ship.
- [glimmer-appkit](https://github.com/jolt-lang/glimmer-appkit) - The AppKit backend: the same hiccup renders as real macOS `NSWindow`/`NSStackView`/`NSButton` widgets, driven through the Objective-C runtime by a plain C FFI.
- [glimmer-uikit](https://github.com/jolt-lang/glimmer-uikit) - The UIKit backend for iPhone: hiccup renders as real `UIStackView`/`UILabel`/`UIButton` views, through the Objective-C runtime with no Objective-C source to build.
- [glimmer-android](https://github.com/jolt-lang/glimmer-android) - The Android backend: hiccup renders into real Android Views such as `LinearLayout`, `TextView` and `Button`, through a small C half that makes the JNI calls. The screens compile into an Android shared library and run on the UI thread.
- [glimmer-qt](https://github.com/jolt-lang/glimmer-qt) - A Qt Quick backend, extracted from [snitt](https://github.com/isaksky/snitt). Its native bridge builds on first use from a git dep, given Qt 6 and a C++17 compiler.
- [glimmer-gl](https://github.com/jolt-lang/glimmer-gl) - OpenGL primitives for glimmer: composable 3D geometry and shaders as data, plus `:gl-area` and `:scale` widgets registered into glimmer-gtk.
- [glimmer-datastar](https://github.com/jolt-lang/glimmer-datastar) - A web backend over [Datastar](https://data-star.dev): implements the server side of the Datastar v1.0 wire protocol, JSON signals on actions and `datastar-patch-*` SSE events, with no Ring middleware stack needed.
- [glimmer-datastar-client](https://github.com/jolt-lang/glimmer-datastar-client) - The client half of glimmer-datastar: a native thin client that draws a page streamed over SSE with whichever glimmer backend the app requires, keeps the page's signals, and posts user input back. Early, though the loop works end to end.
- [glimmer-cui](https://github.com/jolt-lang/glimmer-cui) - A backend for [CUI](https://github.com/yappologistic/CUI): reagent-style components and ratoms over CUI's native immediate-mode widgets, built on [cui-jolt](https://github.com/jlt-commons/cui-jolt)'s binding.

## Community Projects

Projects maintained at [jlt-commons](https://jlt-commons.github.io), a community-led home for adopted Jolt libraries and for new work the core team doesn't want to own directly. Eleven of these arrived by transfer from their original maintainer, with stars, issues, and history intact. Four moved over from jolt-lang, and their old URLs redirect. Thirty-three were started here, twenty-six of them by Jolt's author. Each keeps its own release cadence, and fourteen publish their own docs at `jlt-commons.github.io/<repo>/`.

### Graphics and Games

- [raylib-jlt](https://github.com/jlt-commons/raylib-jlt) - [raylib](https://www.raylib.com) bindings in native Clojure, calling the system `libraylib` over its C ABI through `jolt.ffi`, with a keyword-argument drawing API on top. [Docs](https://jlt-commons.github.io/raylib-jlt/).
- [raylib-jolt-demo](https://github.com/jlt-commons/raylib-jolt-demo) - 187 raylib examples built on raylib-jlt, each one its own small runnable project. [Docs and gallery](https://jlt-commons.github.io/raylib-jolt-demo/).
- [raygui-jlt](https://github.com/jlt-commons/raygui-jlt) - 24 examples of raygui, raylib's immediate-mode GUI library, bound the same way. [Docs and gallery](https://jlt-commons.github.io/raygui-jlt/).
- [raylib-ios](https://github.com/jlt-commons/raylib-ios) - raylib and SDL2 running on a physical iPhone as portable bytecode with no JIT, since iOS forbids generating code at runtime. The platform: host loop, bindings, and the build, deploy, and live tools. [Docs](https://jlt-commons.github.io/raylib-ios/).
- [raylib-ios-demo](https://github.com/jlt-commons/raylib-ios-demo) - What runs on raylib-ios: 137 scenes, each a sub-project that builds an iPhone app of its own, plus a gallery app holding them all. [Docs and gallery](https://jlt-commons.github.io/raylib-ios-demo/).
- [raylib-android](https://github.com/jlt-commons/raylib-android) - raylib on an Android phone as native arm64 code, with no JVM, Kotlin, or Java anywhere in the app. Seventeen scenes under an owner loop of about thirty lines. [Docs](https://jlt-commons.github.io/raylib-android/).
- [graviton](https://github.com/jlt-commons/graviton) - A physics game where you place gravitational attractors to steer a ship toward prizes and away from death zones. A Jolt and raylib port of a 2018 ClojureScript game, with its field math checked by [writ](https://github.com/jlt-commons/writ).
- [ents](https://github.com/jlt-commons/ents) - Bindings for [flecs](https://github.com/SanderMertens/flecs), the C entity component system, with an API modeled on [vybe](https://github.com/pfeodrippe/vybe). Components read and write as plain maps, and systems and observers are written as binding vectors over components. When a callback throws, the exception is rethrown from the `progress` or `set-c!` call that drove it, so the world stays usable.
- [slipstream](https://github.com/jlt-commons/slipstream) - GPU vector rendering over [Slughorn](https://github.com/AlphaPixel/slughorn): a declarative scene compiler, a reference GLFW renderer, and an incremental glimmer backend with gradients, masks, compositing, SDF/MSDF and shader effects.
- [upbge-jolt](https://github.com/jlt-commons/upbge-jolt) - A Jolt nREPL inside the UPBGE/Blender game engine in place of its Python API, so CIDER, Calva or Cursive can evaluate against the running editor or game.

### User Interfaces

- [glitter-core](https://github.com/jlt-commons/glitter-core) - The natives-free two-thirds of glitter: the [Replicant](https://codeberg.org/cjohansen/replicant)-style reconciler and `IRender`/`IMemory` protocols, with no GTK4/AppKit/anything-else toolkit dependency at all. What glitter, glitter-uikit, and uikit-demo all build on. [Docs](https://jlt-commons.github.io/glitter-core/).
- [nexus-jolt](https://github.com/jlt-commons/nexus-jolt) - A Jolt port of [nexus](https://codeberg.org/cjohansen/nexus): data-driven action/effect/placeholder dispatch. Not GUI-specific, but its only consumers today are glitter and friends, so it's listed here. [Docs](https://jlt-commons.github.io/nexus-jolt/).
- [glitter](https://github.com/jlt-commons/glitter) - The GTK4 renderer built on glitter-core: one state atom, a pure `state -> hiccup` view, and event handlers as data. [Docs](https://jlt-commons.github.io/glitter/).
- [glitter-gl](https://github.com/jlt-commons/glitter-gl) - OpenGL geometry, matrices, and shaders for glitter, plus a `:gl-area` widget to draw them in. [Docs](https://jlt-commons.github.io/glitter-gl/).
- [glitter-uikit](https://github.com/jlt-commons/glitter-uikit) - The same renderer model driving native macOS `NSView` widgets through AppKit instead of GTK4. [Docs](https://jlt-commons.github.io/glitter-uikit/).
- [uikit-demo](https://github.com/jlt-commons/uikit-demo) - A demo of glitter-uikit: a hub of live example windows (counter, currency converter, live FX, particle toy) built as a real macOS app bundle. [Docs](https://jlt-commons.github.io/uikit-demo/).
- [ftxui-jolt](https://github.com/jlt-commons/ftxui-jolt) - A reagent-style API over [FTXUI](https://github.com/ArthurSonzogni/FTXUI), the C++ terminal UI library: components as functions returning hiccup, rendered through FTXUI's own event loop, focus handling, and mouse support.
- [glimmer-bui](https://github.com/jlt-commons/glimmer-bui) - A glimmer backend over [BUI](https://github.com/ppmpreetham/BUI), Blender's UI as a standalone C library. Panels, number sliders and color swatches, with damage-driven rendering that costs nothing while the app sits idle.
- [cui-jolt](https://github.com/jlt-commons/cui-jolt) - Bindings for [CUI](https://github.com/yappologistic/CUI), about 150 native UI components for C, with the whole API (521 functions, 336 structs, 94 enums) generated from its headers.
- [jolt-skald](https://github.com/jlt-commons/jolt-skald) - Native desktop GUIs rendered by [Skald](https://github.com/BuLEEto/Skald), the Elm-architecture, Vulkan-rendered GUI framework for Odin.

### Concurrency

- [ebb](https://github.com/jlt-commons/ebb) - A port of [missionary](https://github.com/leonoel/missionary): composable tasks and flows with real cancellation and glitch-free dataflow, running on Chez fibers. [Docs](https://jlt-commons.github.io/ebb/).
- [ensemble](https://github.com/jlt-commons/ensemble) - Erlang processes and the OTP behaviours on Jolt's native fibers: links, exit signals, monitors, selective receive, `gen_server`, `gen_statem`, `gen_event`, supervisors, and applications. Distribution is not part of it yet.
- [tapestry](https://github.com/jlt-commons/tapestry) - Structured concurrency primitives for Clojure on Jolt, backed by `core.async` fiber handles rather than manifold. Marked pre-1.0.

### Fault Tolerance

- [warden](https://github.com/jlt-commons/warden) - Circuit breaker, retry, rate limiter, bulkhead, time limiter and cache, porting [resilience4j](https://github.com/resilience4j/resilience4j)'s semantics to plain Clojure so the same code runs on Jolt and on the JVM.

### Networking

- [plumeria](https://github.com/jlt-commons/plumeria) - A keep-alive HTTP/1.1 server that runs each connection on its own Jolt fiber, so handlers make plain blocking calls while the sockets underneath stay non-blocking. [Docs](https://jlt-commons.github.io/plumeria/).
- [h2o-jolt](https://github.com/jlt-commons/h2o-jolt) - A Ring adapter over the [h2o](https://github.com/h2o/h2o) HTTP server, serving HTTP/1.1 and HTTP/2 in cleartext or over TLS. Its API follows [ring-chez-adapter](https://github.com/jolt-lang/ring-chez-adapter), so switching between the two mostly means changing the require.

### Storage

- [duratom](https://github.com/jlt-commons/duratom) - A durable, dereffable atom that persists every mutation to a pluggable backend. It implements glimmer's `IReactiveCell` protocol, so it drops into a glimmer app unchanged.

### Parsing and Translation

- [instaparse](https://github.com/jlt-commons/instaparse) - A port of [Instaparse](https://github.com/Engelberg/instaparse): EBNF and ABNF grammars turned into parsers, with left-recursive and ambiguous grammar support, hiccup and enlive output, and detailed error reporting.
- [clj-to-ys](https://github.com/jlt-commons/clj-to-ys) - Translates Clojure source into idiomatic [YS (YAMLScript)](https://yamlscript.org), as a CLI or a library, built on the instaparse port.
- [buzz-parse](https://github.com/jlt-commons/buzz-parse) - An HTML parser built on [lexbor](https://github.com/lexbor/lexbor), with the API of [crouton](https://github.com/weavejester/crouton) plus CSS selectors and fragment parsing. The tree it returns is the one `clojure.xml/parse` produces, so `clojure.zip/xml-zip` works on it.
- [jotdown](https://github.com/jlt-commons/jotdown) - A dependency-free Markdown parser covering CommonMark and GitHub's extensions, with hiccup or HTML output and incremental reading for text that arrives in chunks. A port of [flowdown](https://github.com/localixai/flowdown)'s Rust crate that keeps its test suite.
- [yyjson-jolt](https://github.com/jlt-commons/yyjson-jolt) - JSON over the [yyjson](https://github.com/ibireme/yyjson) C library, with a `clojure.data.json`-shaped API.

### Cryptography

- [minisign-jolt](https://github.com/jlt-commons/minisign-jolt) - [minisign](https://github.com/jedisct1/minisign) signatures: generate keys, sign and verify, with files the minisign CLI reads and writes. Covers Ed25519 keys and the post-quantum SLH-DSA keys of minisign 2.0.

### Logging

- [mulog](https://github.com/jlt-commons/mulog) - A port of [BrunoBonacci/mulog](https://github.com/BrunoBonacci/mulog): structured event logging with global and lexical context, tracing with flake trace IDs, duration, and error capture, buffered dispatch to publishers.

### Cloud Services

- [aws-api-jolt](https://github.com/jlt-commons/aws-api-jolt) - Runs cognitect's [aws-api](https://github.com/cognitect-labs/aws-api) unmodified from Maven, supplying the HTTP client it expects over [http-client](https://github.com/jolt-lang/http-client) plus the classpath resource that makes it discoverable. All four AWS wire protocols are exercised against live AWS.

### Java Interop

- [jolt-openldk](https://github.com/jlt-commons/jolt-openldk) - Java libraries from Jolt with no JVM, by loading SBCL with [OpenLDK](https://github.com/atgreen/openldk) into the Jolt process and calling across a small C shim. Alpha.

### Machine Learning

- [lev](https://github.com/jlt-commons/lev) - Pure-Clojure inference for the [Laya](https://huggingface.co/convaiinnovations/laya) decision models: ModernBERT and mmBERT encoders plus a decision head, scorer and act head, f32 end to end with no JVM and no Python. Reproduces the Python package's answers across all three checkpoints and routes per request the way its `Router` does.

### Statistics and Geospatial

- [augur](https://github.com/jlt-commons/augur) - Statistics for forecasting and for learning from outcomes, with no dependencies: online Bayesian posteriors with forgetting, calibration, logistic hazards, change-point detection and forecast scoring. The statistics core of [bayesian-news-model](https://github.com/yogthos/bayesian-news-model), taken out as its own library.
- [dodeca](https://github.com/jlt-commons/dodeca) - A port of [A5](https://github.com/felixpalmer/a5), the equal-area pentagonal discrete global grid. It covers indexing, the cell hierarchy, cell measures and grid disks so far.

### Optimization

- [wanderlust](https://github.com/jlt-commons/wanderlust) - Discrete optimization with no dependencies: describe a problem as a map, then search it with descent, simulated annealing, parallel tempering, tabu or variable neighborhood strategies. Searches can run async, report progress and stop on time, steps or a target score. The API is inspired by [mister-rogers](https://github.com/Engelberg/mister-rogers).

### Specs and Verification

- [writ](https://github.com/jlt-commons/writ) - Checks plain Clojure against a spec of what the code is for: signatures for the public functions plus laws run through test.check, with static rules taken from [Bend](https://github.com/bendlang/bend). Built as a gate for code an LLM writes.
- [jolt-metrics](https://github.com/jlt-commons/jolt-metrics) - Code metrics for Clojure, Jolt and Scheme, from cyclomatic and cognitive complexity to Halstead, maintainability and coupling, led by a ranked refactoring queue. Reports come out as Markdown, EDN, JSON or one self-contained HTML page, and every metric is checked against a writ spec.

### Agents and Editor Tooling

- [jolt-lsp](https://github.com/jlt-commons/jolt-lsp) - A language server and agent toolset for Jolt projects. One pure engine works over an in-memory index, and MCP, a JSON CLI and LSP are thin transports over it, with a coding agent as the first consumer and the editor as the second.
- [jolt-nrepl-mcp](https://github.com/jlt-commons/jolt-nrepl-mcp) - An MCP server, written in Jolt, that gives a coding agent a persistent nREPL session to evaluate, reload, run tests, repair syntax and make structural edits in.
- [jolt-skills](https://github.com/jlt-commons/jolt-skills) - Agent skills for building on the jolt-lang and jlt-commons stack, covering projects and FFI through web, data, GUI, games and concurrency.
- [jolt-kimi-plugin](https://github.com/jlt-commons/jolt-kimi-plugin) - A Kimi Code plugin, written in Jolt, that evaluates in a persistent Jolt nREPL session.
- [jolt-claude-plugin](https://github.com/jlt-commons/jolt-claude-plugin) - A Claude Code plugin whose hook runs [jolt-lsp](https://github.com/jlt-commons/jolt-lsp) after every edit of a Clojure file. It repairs a dropped paren where it can, lints the file, and blocks on anything it can't fix so the agent sees the `file:line:col` list.
- [overseer](https://github.com/jlt-commons/overseer) - A local-first agent loop. Sensors watch the screen, camera or clipboard, [lev](https://github.com/jlt-commons/lev) answers typed questions about what they saw, and a Jolt function acts on the answers.

## Applications and Libraries

Independently maintained software built with Jolt, hosted and maintained outside jlt-commons and jolt-lang.

### Runtimes and Interop

- [champaca](https://github.com/b12n-oss/champaca) - A Java runtime inside Jolt, rebuilding Anthony Green's [OpenLDK](https://github.com/atgreen/openldk) on Jolt. JVM bytecode is translated to Chez Scheme and compiled to native code, and the classes are the JDK's own, so Jolt calls Java libraries in-process. Experimental.
- [clinj](https://github.com/johnmn3/clinj) - Runs JVM Clojure libraries unchanged on non-JVM runtimes such as Jolt, jank, let-go and ClojureScript, by shimming the JDK API surface those libraries call rather than emulating a JVM.
- [cohost.cljc](https://github.com/johnmn3/cohost.cljc) - A `clj`-style command, `cohost`, that runs Clojure 1.12's own `clojure.core` source unchanged on the runtime a project picks, Jolt among them, with `deps.edn`, Maven and git deps, a REPL and tools.build working as usual.
- [jolt-edge](https://gitlab.com/nandithebull/jolt-edge) - A Clojure HTTP server that runs as a WebAssembly module on [Wasmer Edge](https://wasmer.io): Jolt compiled to `wasm32-wasix`, with the source compiled on cold start and a second variant compiled ahead of time for comparison. No JVM, no JavaScript, no build step.
- [jolt-native](https://gitlab.com/nandithebull/jolt-native) - Native capabilities for Jolt, one shared object per capability: a retained-tree UI ABI over egui (also paintable to a terminal) and freeq's AV media plane over MoQ. What frq links against.
- [khachon](https://github.com/b12n-oss/khachon) - Compiles C functions written in a string beside your Clojure, in memory with [TinyCC](https://repo.or.cz/tinycc.git), and calls them like any other function. A port of [babashka.tinycc](https://github.com/babashka/babashka.tinycc), for macOS on Apple silicon so far.
- [lambda-mvp-jlt](https://github.com/b12n-oss/lambda-mvp-jlt) - An AWS Lambda custom runtime for Jolt, implementing the `provided.al2023` contract in about 60 lines of Clojure over Jolt's built-in HTTP client, with a benchmarking tool for cold vs. warm boot time.
- [lambda-mvp-jnk](https://github.com/b12n-oss/lambda-mvp-jnk) - The same custom-runtime contract implemented in [jank](https://jank-lang.org) (native Clojure via C++/Clang/LLVM) and deployed as a Lambda container image rather than a zip, since jank's toolchain needs a newer glibc than AL2023 ships.
- [lambda-mvp-cljs](https://github.com/b12n-oss/lambda-mvp-cljs) - The same family running on AWS Lambda's managed `nodejs24.x` runtime instead of a custom one, so the whole deployable is a `shadow-cljs`-compiled handler and a zip.
- [lambda-mvp-rst](https://github.com/b12n-oss/lambda-mvp-rst) - A fork of `lambda-mvp-jlt` that embeds a Rust capability into the runtime via [jolt-diplomat](https://github.com/jolt-lang/jolt-diplomat): the handler builds its JSON response with real `serde_json` instead of hand-assembled strings, since Jolt has no JSON library of its own.
- [lambda-mvp-bb](https://github.com/b12n-oss/lambda-mvp-bb) - The same family in [Babashka](https://babashka.org) via [blambda](https://github.com/jmglov/blambda). Nothing is compiled ahead of time here: the handler is `require`d and interpreted at cold start by Babashka's own SCI interpreter.

### Libraries

- [jolt-net](https://github.com/casselc/jolt-net) - A portable, dependency-free socket layer for Jolt: endpoints, name resolution, owned sockets and structured native errors. It was written because Jolt had three partial socket stacks, each duplicating the same raw FFI over `sockaddr` structs.
- [jolt-tcp](https://github.com/casselc/jolt-tcp) - A TCP server and blocking client compatible with [Teensyp](https://github.com/weavejester/teensyp), on Jolt's fiber-aware `java.net.Socket` and `ServerSocket`. Needs Jolt 0.8.32 or newer.
- [jolt-http](https://github.com/casselc/jolt-http) - An HTTP/1.1 server in the style of [Capra](https://github.com/weavejester/capra): an incremental parser and a Ring-shaped handler contract over jolt-tcp, with keep-alive, pipelining, chunked and streaming bodies, file responses and async handlers.
- [jjson](https://github.com/antlobach/jjson) - JSON encoding and decoding for Jolt, backed by [yyjson](https://github.com/ibireme/yyjson), with string and UTF-8 byte-array APIs and exact-number options.
- [jolt-sdl3](https://github.com/jbondeson/jolt-sdl3) - [SDL3](https://libsdl.org) bindings, all through `jolt.ffi`, so there's no JVM, JNI or C shim to build.
- [wxJolt](https://github.com/fricze/wxJolt) - [wxWidgets](https://www.wxwidgets.org) bindings through a small C shim, with layout as data. Covers the common controls, menus, dialogs, timers and events.
- [joltc-jlt](https://github.com/noonian/joltc-jlt) - The [Jolt Physics](https://github.com/jrouwe/JoltPhysics) engine for the Jolt runtime, an unrelated project that happens to share the name, bound through [joltc](https://github.com/amerkoleci/joltc), the engine's C API.
- [jolt-hegel](https://github.com/chucklehead-dev/jolt-hegel) - Property-based and stateful testing for Jolt, Babashka and JVM Clojure, backed by the [Hegel](https://hegel.dev/) generation and shrinking engine.
- [vibe.check](https://github.com/chucklehead-dev/vibe.check) - One property-testing interface for the Clojure family with several backends, among them test.check and jolt-hegel. Each backend reports what it can do, so a property that needs a missing feature is refused clearly instead of failing.
- [jolt-merkle](https://github.com/racklr-dev/jolt-merkle) - RFC9162 Merkle trees and RFC 4 subtree algorithms: bit/uint64 primitives, a pure-Clojure SHA-256, node tables + inclusion paths, subtree validity/inclusion/consistency proofs, and the two-subtree covering algorithm. Pure Clojure, no natives.
- [jolt-mtc](https://github.com/racklr-dev/jolt-mtc) - Merkle Tree Certificates (draft-ietf-plants-merkle-tree-certs): X.509 certificates whose signature is an inclusion proof into an append-only issuance log plus a quorum of cosignatures, with CA/witness/verifier services and nginx/envoy integrations. Composes jolt-merkle and jolt-x509.
- [jolt-x509](https://github.com/racklr-dev/jolt-x509) - A minimal DER (X.690) codec and X.509 Name / Validity / AlgorithmIdentifier / Certificate parsing. Pure Clojure, no natives.
- [jolt-otel-clickhouse](https://github.com/chucklehead-dev/jolt-otel-clickhouse) - Exports [otel](https://github.com/jolt-lang/otel) telemetry straight into an embedded, in-process chDB database, using ClickStack's column names so later ClickStack queries line up.
- [jolt-otel-viewer](https://github.com/chucklehead-dev/jolt-otel-viewer) - A small, host-agnostic HTML renderer for OpenTelemetry traces and logs. The host hands it bounded trace summaries and trees, and it owns no database, server or exporter.
- [oscope](https://github.com/chucklehead-dev/oscope) - An embeddable, local-first telemetry explorer for Jolt programs. One EDN contract drives a server-rendered web UI, a glitter/GTK UI and a glimmer UI over the chDB tables jolt-otel-clickhouse writes.
- [jolt-otel-instrumentation-http-server](https://github.com/chucklehead-dev/jolt-otel-instrumentation-http-server) - OpenTelemetry instrumentation for jolt-http servers, selected at build time so an unselected build carries none of it. Sibling packages cover the [HTTP client](https://github.com/chucklehead-dev/jolt-otel-instrumentation-http-client), [database drivers](https://github.com/chucklehead-dev/jolt-otel-instrumentation-db) and [core.async.flow](https://github.com/chucklehead-dev/jolt-otel-instrumentation-core-async-flow). Woven builds need an aspect-capable Jolt compiler.
- [jolt-aspect-packs](https://github.com/chucklehead-dev/jolt-aspect-packs) - Instrumentation manifests and conformance models for Jolt libraries, kept outside the libraries themselves and activated only when a build selects them.
- [eve](https://github.com/SeniorCareMarket/eve) - Persistent data structures in shared memory, the same values byte for byte across Jolt, the JVM, ClojureScript, babashka, ClojureCLR and more, so several runtimes can transact in parallel into one store.
- [lasertag](https://github.com/paintparty/lasertag) - Categorizes values across Clojure dialects, with Jolt supported from v0.8.5 alongside Clojure, ClojureScript and Babashka.
- [clojev](https://github.com/antlobach/clojev) - An unofficial Clojure SDK for TypeSafe's System One API: typed Noul, Choice and Score questions, validated answers, and retries with exponential backoff that respect `Retry-After`. The core is portable `.cljc` over a swappable transport, so the same code runs on the JVM over `java.net.http` or on Jolt over [http-client](https://github.com/jolt-lang/http-client).
- [farolero](https://github.com/antlobach/farolero) - A Jolt port of Farolero, implementing Common Lisp-style conditions, handlers, restarts, and interactive recovery while preserving JVM, ClojureScript, and Babashka support.
- [bayesian-news-model](https://github.com/yogthos/bayesian-news-model) - Models world events as a hierarchy of connected, self-exciting processes and forecasts how they're likely to evolve, learning online from events an LLM or an event dataset has coded from the news. The whole model is plain data.
- [distilla](https://github.com/yogthos/distilla) - A Jolt port of [Memorilla](https://github.com/snap-stanford/memorilla), which compresses a whole document collection into a fixed number of question-dependent memory tokens for a frozen LLM. It trains the memory module as well as running it.
- [jolt-llama](https://github.com/casselc/jolt-llama) - Embeds [llama.cpp](https://github.com/ggml-org/llama.cpp) through a small C shim, for programs that need a model to rank a finite set of choices rather than generate text.
- [jolt-admission](https://github.com/racklr-dev/jolt-admission) - Weighted admission control for a control plane. Requests are charged against a resource budget per resource, higher priority wins under contention, and a request that can't be granted before its timeout is denied. No runtime dependencies.
- [jolt-cedar](https://github.com/racklr-dev/jolt-cedar) - Authorization decisions in the [Cedar](https://github.com/cedar-policy/cedar) policy language, through the `cedar-policy` crate's JSON entry points wrapped in a thin C ABI that Jolt binds with `jolt.ffi`. Needs a Rust toolchain to build the shim.
- [jolt-markdown](https://github.com/racklr-dev/jolt-markdown) - A small markdown parser that returns blocks and inline spans and doesn't render anything, so a terminal, a web page or a console can each draw the same parse their own way. It also wraps spans to a column width and keeps their styles.
- [malai](https://github.com/b12n-oss/malai) - [Specter](https://github.com/redplanetlabs/specter) on Jolt: a fork that keeps the `com.rpl.specter` namespaces, so existing `require` lines work unchanged, and caches paths per call site.
- [phuttan](https://github.com/b12n-oss/phuttan) - A MySQL and MariaDB driver that binds libmariadb through `jolt.ffi`, so code written against next.jdbc runs on Jolt with no JVM or JDBC driver.
- [jolt-postgres](https://github.com/chucklehead-dev/jolt-postgres) - A minimal PostgreSQL driver for Jolt's shared `jdbc.core` driver SPI, calling the `libpq` client library through `jolt.ffi`.
- [jolt-duckdb](https://github.com/chucklehead-dev/jolt-duckdb) - An in-process DuckDB driver for the same `jdbc.core` driver SPI. Requiring it registers `duckdb:` without loading the native library, and a setup task fetches a pinned DuckDB release.
- [jolt-chdb](https://github.com/chucklehead-dev/jolt-chdb) - An in-process chDB driver for `jdbc.core`, calling `libchdb` through `jolt.ffi` with no server or sidecar.
- [dao-http](https://github.com/cannotkenpute/dao-http) - An explicit HTTP/1.1 client and server, plain and HTTPS, that speaks directly over Jolt's own `jolt.socket.native` sockets with no JVM and no `java.net`. Formerly jolt-http, now the HTTP layer of [datom.world](https://datom.world).
- [Tapi](https://github.com/binary-carrots/Tapi) - Work-in-progress GTK4 and libadwaita bindings for Clojure on Jolt, generated from GIR.
- [Giran](https://github.com/binary-carrots/Giran) - Reads GObject Introspection `.gir` files into plain Clojure data and answers questions across namespaces, such as which properties a class inherits. No dependencies, and it runs on the JVM and Jolt alike. It started as the parser of Tapi's binding generator.
- [glimmer-makepad](https://github.com/antlobach/glimmer-makepad) - A [glimmer](https://github.com/jolt-lang/glimmer) backend that draws its own widgets with [Makepad](https://github.com/makepad/makepad) through a Rust C ABI. Glimmer keeps the components and reconciliation, and Rust owns the widget tree, layout and input. Not a complete Makepad binding.
- [anchan](https://github.com/b12n-oss/anchan) - A terminal widget you can put in a GTK 4 window from Jolt, starting with a VTE backend. Early: it runs on Apple Silicon macOS, and Linux is untested.
- [srce](https://github.com/kmetia/srce) - A dependency-free Clojure kernel with a context tree, services claimed by keyword, plugins as data and reversible effects. Runs on Babashka, JVM Clojure and Jolt.
- [reakt](https://github.com/kmetia/reakt) - A standalone reactive engine over plain atoms, with auto-discovered reactions, cursors, batching and weak subscriptions, porting reagent.ratom semantics to Babashka, JVM Clojure and Jolt.
- [host](https://github.com/kmetia/host) - A portable host layer for Clojure programs: time and queue primitives, durable writes, file locking, an EDN settings and credential store, and process-tree management across Babashka, JVM Clojure and Jolt.
- [loader](https://github.com/kmetia/loader) - One contract for finding, resolving, loading and unloading namespaces, vars, classes and resources across Babashka, the JVM and Jolt, aimed at plugins and extensions.
- [net](https://github.com/kmetia/net) - The outbound and wire layer for kmetia's Clojure programs: one HTTP entry point, JSON, JSON-RPC, SSE framing and OAuth/JWT primitives, built on host. Its tests run under Jolt.
- [mcp](https://github.com/kmetia/mcp) - A Model Context Protocol client with stdio and streamable HTTP transports and OAuth for protected servers, built on host and net. Its tests run under Jolt.
- [ai](https://github.com/kmetia/ai) - Provider and authentication library for the kmet agent: model catalogs, wire adapters for Anthropic, OpenAI, Google, Bedrock and Mistral, OAuth and API-key resolution, and usage accounting. Its tests run under Jolt.
- [hikap](https://github.com/kmetia/hikap) - A toolkit-agnostic Hiccup component engine with keyed reconciliation, function components and per-instance state, built on reakt and shared by kmetia's terminal and Tk backends. Its tests run under Jolt.
- [tui](https://github.com/kmetia/tui) - A terminal UI library built on hikap and reakt, with components, input handling and differential rendering. Its tests run under Jolt.
- [tk](https://github.com/kmetia/tk) - A Tcl/Tk 8.6+ backend for hikap, covering the classic tk and themed ttk widget sets through a Tcl adapter over host FFI. Its tests run under Jolt.
- [sklop](https://github.com/kmetia/sklop) - The composition layer above srce: rows, bundles, profiles, patches and mounts as data, a small EDN language for assembling plugin trees. Its tests run under Jolt.
- [relatum](https://github.com/yogthos/relatum) - A relational store for Jolt that ports relic's query engine and adds a declarative schema layer. Tables are described in SQL-ish DDL, and the library enforces types, required columns, uniques, foreign keys and cascade deletes.
- [holon](https://github.com/yogthos/holon) - A sparse predictive lattice of small interacting models, written in Jolt as an attempt at an alternative to one monolithic Transformer. It ports HTM spatial poolers and temporal memory, with stores, encoders and an online readout around them.
- [cromulent](https://github.com/noonian/cromulent) - A persistent e-graph, the data structure of equality saturation, as a value: every operation returns a new e-graph and leaves the old one intact. One source for Jolt, the JVM and ClojureScript. Its author calls it a toy for learning.
- [bendix](https://github.com/noonian/bendix) - A symbolic simplifier built on cromulent e-graphs, running on Jolt and the JVM from one source. Also labelled a toy.
- [jolt-framebuffer](https://github.com/racklr-dev/jolt-framebuffer) - Guest framebuffers as data: one `frame` value, decoded to flat RGBA and handed to a sink that doesn't care about the display. Covers virtio-gpu scanout formats and libretro's pixel formats.
- [muschel](https://github.com/replikativ/muschel) - Parses bash and POSIX shell source into an AST, checks it against an allow/deny policy, and runs it through a pluggable host, built for LLM agent shells. Runs on Jolt 0.8.35 as well as the JVM, babashka, Node.js and the browser.
- [kabel](https://github.com/replikativ/kabel) - A connection library that models a bidirectional wire for passing Clojure values between peers over WebSockets. Its client runs on Jolt through the Jolt HTTP provider.
- [rephrase](https://github.com/seancorfield/rephrase) - Rephrases exceptions to be friendlier to beginners. Supports Clojure 1.10, Babashka and Jolt 0.8.8 or later.
- [sugar](https://github.com/paintparty/sugar) - Styles console text with ANSI SGR codes, adapts to the terminal's background and color level, and converts the same styles to CSS for browser consoles. Works with Clojure, ClojureScript, Babashka and Jolt.
- [jcss](https://github.com/kushidesign/jcss) - CSS written as Clojure maps, producing modern nested CSS with Malli-backed warnings. Works with Clojure, ClojureScript on Node, Babashka and Jolt.
- [cssyes](https://github.com/kushidesign/cssyes) - Prints CSS in the terminal with syntax highlighting and themes. Experimental, and needs Jolt v0.8.24 or higher.
- [lawful](https://github.com/irfannurhadis/lawful) - A small category-theory toolkit with no JVM interop: Maybe, Either, Reader, Writer and State, plus arrows, Kleisli composition and `mlet` do-notation. Every instance is checked against its laws, by hand and with `test.check`.

### Sandboxing and Virtualization

- [jolt-oci](https://github.com/racklr-dev/jolt-oci) - OCI image pull and unpack for Jolt: a Docker Registry v2 client with token auth, multi-arch manifest/index resolution, layer download, and a pure-Clojure tar.gz unpacker. Boot-tested as the rootfs source for jolt-microvm.
- [jolt-libkrun](https://github.com/racklr-dev/jolt-libkrun) - [libkrun](https://github.com/libkrun/libkrun) 2.0 bindings for Jolt: the builder/device C API (`krun_vmm_builder_*`, `krun_payload_*`, `krun_*_device_*`) through `jolt.ffi`'s by-value struct calls. The dlopen'd binding every jolt-microvm boot drives.
- [jolt-pty](https://github.com/racklr-dev/jolt-pty) - POSIX pseudo-terminal primitives over `jolt.ffi`: `open_pty`, raw mode, termios save/restore, stdin redirect, and a console relay.
- [jolt-exec](https://github.com/racklr-dev/jolt-exec) - An in-guest exec daemon for jolt-microvm: compile it to a standalone native binary, bake it into a glibc guest rootfs, boot it as the entrypoint, and run commands over a forwarded TCP port - no SSH handshake per call.
- [jolt-tapmasq](https://github.com/racklr-dev/jolt-tapmasq) - Host-side networking for jolt-microvm sandboxes: a TAP + dnsmasq + nftables layer that gives a VM its network on libkrun 2.0, which dropped `port_map`/TSI. The guest DHCPs on a TAP and the host reaches it at its leased address.
- [jolt-microvm](https://github.com/racklr-dev/jolt-microvm) - Boot and run OCI-image-backed libkrun microVMs over SSH from Jolt: exec commands, mount host directories, snapshot the rootfs, or run shell-less distroless images via direct exec. Layers a Nix devShell into the guest.
- [jolt-sandbox](https://github.com/racklr-dev/jolt-sandbox) - A convenience layer over jolt-microvm for running code and commands in a microVM sandbox: one-shot run/lang for cold-boot code execution, and warm sessions or a pool for long-running agents.

### Agents and LLM Tools

- [samizdat](https://github.com/samizdat-code/samizdat) - A self-hosting agentic harness for Clojure development. The harness is a live image, the agent's output space is the harness's own code, and the agent loop itself is data.
- [samizdat-gui](https://github.com/samizdat-code/samizdat-gui) - The GTK4 client for samizdat, showing a run's live solution graph, branch details, approvals and intervention controls over the server's HTTP API.
- [kmet-agent](https://github.com/kmetia/kmet-agent) - A minimal coding agent in the spirit of [pi](https://pi.dev), with a terminal UI, streaming LLM conversations and a local tool loop. The same source runs on Babashka, Jolt and the JVM.
- [kmet-extensions](https://github.com/jasalt/kmet-extensions) - Extensions for kmet-agent ported from pi, among them pinned messages, Codex usage, an image viewer and Claude Code session import. The README marks which are finished.
- [brainyard-jolt](https://github.com/grumatic/brainyard-jolt) - byj, a coding agent whose loop is data: [brainyard](https://github.com/grumatic/brainyard)'s agent runtime ported to Jolt along the lines samizdat set out.
- [march](https://github.com/not-unread/march) - DIRGE, an agentic coding loop and intent-grounding engine, translated from Rust to Jolt, covering its agent loop, compression engine and memory system.
- [veriframe](https://github.com/yogthos/veriframe) - An OpenAI-compatible server that wraps a model in a claim-first verification loop, checking each step of its reasoning with Z3 and Prolog before letting a combinatorial lemma through.
- [faraday](https://github.com/racklr-dev/faraday) - An agent harness with a control plane: it admits work against a resource budget, authorizes it with Cedar policy, runs it in libkrun microVMs and records every thread message in an append-only ledger, with a web console and a TUI to watch it live. A monorepo over jolt-microvm, jolt-cedar, jolt-oci and the rest of the racklr-dev libraries.
- [agent-orchestrator](https://github.com/yogthos/agent-orchestrator) - An MCP server, built with Jolt, that lets agents in different harnesses such as Claude Code and Codex message each other, take turns in gated workflows, hold leased claims on shared resources and search one shared history.
- [cognitive-hydraulics](https://github.com/yogthos/cognitive-hydraulics) - A neurosymbolic reasoning engine combining Soar and ACT-R, where the symbolic engine stays in control and consults an LLM as a heuristic oracle at defined points. Its specs are checked with [writ](https://github.com/jlt-commons/writ).
- [mycelium](https://github.com/mycelium-clj/mycelium) - Structures an application as a graph of cells, each a pure data transformation with Malli input and output schemas, so a coding agent implements one cell without seeing the rest. Runs on Jolt with [time](https://github.com/jolt-lang/time) and [crypto](https://github.com/jolt-lang/crypto) added.
- [seon](https://github.com/seantempesta/seon) - A Clojure runtime for coding agents built on Jolt, Datahike over LMDB and Datastar. Each agent works in a copy-on-write process on its own Datahike branch, and code, docs, tasks and tests all live as queryable data in one runtime.
- [my-agent](https://github.com/schneiderlin/my-agent) - A desktop agent app in three parts: a Clojure server on the JVM, a browser UI, and a Runner written in Jolt that does the work on your machine. The same Runner can connect to a remote server instead.

### Applications

- [newsroom](https://github.com/yogthos/newsroom) - Reads the day's news from RSS feeds and web searches and has an LLM write a briefing on how politics, economics, and science and tech push on each other. Released as builds for macOS, Linux and Windows.
- [almaz](https://github.com/yogthos/almaz) - AI denoise and sharpen for photos, camera RAW included, with a Blender-style UI through glimmer-bui. NAFNet models run through ONNX Runtime on Core ML, CUDA/TensorRT or the CPU.
- [splat-painter](https://github.com/yogthos/splat-painter) - Paints an oil-painting version of an image out of 2D Gaussian splats, starting from large soft strokes and refining with finer, more translucent layers traced along the edges. Built with glimmer.
- [talk](https://gitlab.com/nandithebull/talk) - An XMPP server speaking RFC 6120 (core) and RFC 6121 (IM and presence): SASL, SCRAM-SHA-256, resource binding, rosters, presence, offline delivery, and a Prosody-inspired module architecture.
- [frq](https://gitlab.com/nandithebull/frq) - A [freeq](https://github.com/codegod100/freeq) IRC client, its screens built as [glimmer](https://github.com/jolt-lang/glimmer) components over Vidya/egui, ported from a Rust client of the same shape. Runs unchanged on desktop, in a terminal, and on Android.
- [go-to-sleep](https://github.com/didibus/go-to-sleep) - A macOS menu-bar app that enforces a weekly bedtime schedule by locking the session during sleep blocks, and locking it again after each unlock. A root LaunchDaemon owns the schedule, so quitting the app doesn't stop enforcement, and once a block is within eight hours the schedule can only grow. Built and packaged as an Apple silicon `.pkg` with Jolt.
- [snitt](https://github.com/isaksky/snitt/tree/jolt) - A screenshot and screen-recording app for macOS and Windows that lives in the menu bar or tray, with region capture, annotation, and video trimming. The `jolt` branch ports it from C++ to Jolt, and its UI runs on a [glimmer](https://github.com/jolt-lang/glimmer) backend over Qt Quick, since extracted as [glimmer-qt](https://github.com/jolt-lang/glimmer-qt). The default branch is still the C++ app.
- [sound-jutsu](https://github.com/olivergg/sound-jutsu) - A soundboard for macOS with global hotkeys, in the spirit of Soundux, playing audio through a small C shim over [miniaudio](https://miniaud.io/).
- [tinifu](https://github.com/devcarbon-com/tinifu) - Push-to-talk speech-to-text for Linux that types into whatever window has focus on any Wayland compositor, and also transcribes WAV files from the command line.
- [metapaste](https://github.com/rvolz/metapaste) - A small paste server for thoughts, snippets and files, each stored with an explicit MIME type and a TTL, plus API-key access, Prometheus metrics and health endpoints. `jolt build` turns it into a single executable.
- [zent](https://github.com/olivergg/zent) - An orchestrator for local dev stacks such as Docker Compose services, processes and Quarkus apps, driven by a catalog of plain EDN data, with a live dashboard.
- [agentic-guitar-partner](https://github.com/gzmask/agentic-guitar-partner) - Guitar-input, pitch-detection and looping experiments around Jolt, Carp and Csound. The current focus is a looper, tested on hardware, that records and replays the real stereo signal from a CoreAudio input.
- [hyperjay](https://github.com/racklr-dev/hyperjay) - A barebones orchestrator for [jolt-microvm](https://github.com/racklr-dev/jolt-microvm) VMs on libkrun, with a GTK4 bench drawn by [glimmer-gtk](https://github.com/jolt-lang/glimmer-gtk). You pick a card, which is data describing a VM, then boot it, reboot it or stop it from the bench. Linux with KVM only.
- [jonquil](https://github.com/b12n-oss/jonquil) - A DrRacket-style Clojure IDE written in Jolt, with a Definitions editor, an Interactions console, and a Stop that really stops. Jolt programs run out of process over nREPL, and it can also attach to JVM Clojure, ClojureDart, ClojureScript and jank.
- [cloncher](https://github.com/licht1stein/cloncher) - A keyboard-first Linux launcher for apps, files and desktop actions, built with Jolt and [CUI](https://github.com/yappologistic/CUI), with its menu tree kept in EDN.
- [urania](https://github.com/fricze/urania) - A desktop chat app for Claude, drawn with [glimmer-cui](https://github.com/jolt-lang/glimmer-cui) and talking to the agent over the Agent Client Protocol. It has several chats, subchats branched from part of a reply, image attachments, and every chat saved as markdown.
- [narcis](https://github.com/johnmn3/narcis) - [jonquil](https://github.com/b12n-oss/jonquil) ported to [eve](https://github.com/SeniorCareMarket/eve): the editor's state lives in Eve disk atoms, so undo works across a restart, and the window is a browser page the launcher serves. Runs on Jolt v0.8.23 or later.
- [datom-maps](https://github.com/cannotkenpute/datom-maps) - An open map and place-discovery app on [datom.world](https://datom.world). One Clojure core drives a web server on the JVM plus native iOS and Android shells, with the mobile core cross-compiled by Jolt.
- [jolt-observability-demo](https://github.com/chucklehead-dev/jolt-observability-demo) - A self-contained Ring app that generates and receives OpenTelemetry traces, logs and metrics, stores them in embedded chDB, and shows them in a live trace workbench.
- [chequer](https://github.com/greglook/chequer) - A shared checklist app where reusable plans become lists people check off together, with live updates, history and full-text search. It's one binary with a SQLite database, and [Datastar](https://data-star.dev/) keeps the server-rendered pages current.
- [hoatzin](https://github.com/fncsftya/hoatzin) - A small modal text editor for macOS, using SDL3 for the window and CoreText for text. File modes are Clojure, evaluated by [SCI](https://github.com/babashka/sci) outside the editor.

### Graphics and Games

- [raylib-pacman](https://github.com/b12n-oss/raylib-pacman) - The same Pac-Man written four times against [raylib](https://www.raylib.com), once each for babashka, Clojure on the JVM, [jank](https://jank-lang.org) and Jolt, whose copy binds [raylib-jlt](https://github.com/jlt-commons/raylib-jlt) over `jolt.ffi`. The game logic barely changes between the four, so what they really compare is the drawing layer and each runtime's own route into C. [Docs and demos](https://b12n-oss.github.io/raylib-pacman/).
- [lisp-games](https://github.com/b12n-oss/lisp-games) - Two small graphical programs, borkdude's helitorus and [raylib](https://www.raylib.com)'s own mesh-instancing example, each ported to babashka, Clojure on the JVM, [jank](https://jank-lang.org) and Jolt, whose ports bind [raylib-jlt](https://github.com/jlt-commons/raylib-jlt). helitorus rebuilds and projects its whole surface every frame and reports compute and draw milliseconds separately, so what separates the four runtimes is measured rather than guessed. [Docs and demos](https://b12n-oss.github.io/lisp-games/).
- [voxel-siege](https://github.com/yogthos/voxel-siege) - An artillery sandbox where you fire a cannon at a voxel castle, rendered with raylib over the C ABI.
- [vector-feedback](https://github.com/jasalt/vector-feedback) - An interactive video-feedback instrument built on [slipstream](https://github.com/jlt-commons/slipstream). Previous frames are reprojected through a movable pinhole camera, so panning, rolling and dollying it produces spirals and tunnels.
- [floral-patterns](https://github.com/yogthos/floral-patterns) - Fills arbitrary shapes with procedural vines, leaves and flowers that never overlap, rendered on the GPU through [slipstream](https://github.com/jlt-commons/slipstream). A port of Lingdong Huang's ornamental pattern generator.
- [jolt-wasm-raylib-experiment](https://github.com/jasalt/jolt-wasm-raylib-experiment) - An experiment in running a Jolt app in the browser through Chez Scheme's Emscripten portable-bytecode target, rendering with raylib.
- [jolt-android-experiment](https://github.com/jasalt/jolt-android-experiment) - An early proof of concept running Jolt and Chez Scheme as the native core of an Android 15 app. The raylib demo gallery it started has since moved on to [raylib-android](https://github.com/jlt-commons/raylib-android).
- [joltlibretro](https://github.com/racklr-dev/joltlibretro) - A [libretro](https://www.libretro.com) frontend that `dlopen`s a core and drives it over `jolt.ffi`. Its terminal frontend draws frames as ANSI half-blocks and reads the keyboard, enough to play the free NES game Super Tilt Bro. in a TUI.
- [hegemony](https://github.com/yogthos/hegemony) - A territory-control tactics game for two to four players, where units surround enemy groups as in Go. Written in Jolt and rendered with UPBGE through [upbge-jolt](https://github.com/jlt-commons/upbge-jolt).
- [naval-battle](https://github.com/yogthos/naval-battle) - Two voxel warships duel on a simulated particle ocean until one sinks, rendered with raylib and simulated with Box3D.
- [wii-jolt](https://github.com/b12n-oss/wii-jolt) - Programs for the Nintendo Wii built from stock raylib 6.0, Chez Scheme 10.4.1 and Clojure through Jolt, compiled with devkitPro and tested in the Dolphin emulator.

## JVM and Clojure Libraries That Run on Jolt

Ordinary Clojure/JVM libraries confirmed to load and pass their conformance checks on Jolt unchanged, a few leaning on host shims Jolt provides. Loading is per-function, so a namespace can load with most functions working and a few not. See the [full compatibility list](https://jolt-lang.net/docs/libraries.html) for the details behind each one.

### Web and Routing

- [ring-core](https://github.com/ring-clojure/ring) - Via `:deps/root "ring-core"`, on the [ring-app example](https://github.com/jolt-lang/examples/tree/main/ring-app).
- [ring-codec](https://github.com/ring-clojure/ring-codec) - URL and form encoding.
- [ring-defaults](https://github.com/ring-clojure/ring-defaults) - The standard middleware stack (params, static resources with content type, session, security headers), with session and CSRF crypto via [crypto](https://github.com/jolt-lang/crypto).
- [reitit-core](https://github.com/metosin/reitit) - Data-driven routing. Its `reitit.Trie` Java class is mirrored by [router](https://github.com/jolt-lang/router).
- [integrant](https://github.com/weavejester/integrant) - Data-driven system configuration (`#ig/ref`), with its `dependency` and `meta-merge` dependencies.

### Data and Schemas

- [malli](https://github.com/metosin/malli) - Data schema validation, on the [malli-app example](https://github.com/jolt-lang/examples/tree/main/malli-app).
- [honeysql](https://github.com/seancorfield/honeysql) - A SQL formatter and helpers.
- [clojure.data.json](https://github.com/clojure/data.json) - JSON reading and writing.
- [clojure.spec.alpha](https://github.com/clojure/spec.alpha) - Data specs.
- [core.match](https://github.com/clojure/core.match) - Pattern matching.
- [core.cache](https://github.com/clojure/core.cache) - Caching (basic, FIFO, LRU, LU, TTL, soft, and wrapped), over `data.priority-map`.
- [core.memoize](https://github.com/clojure/core.memoize) - Function memoization over `core.cache`.
- [core.async](https://github.com/clojure/core.async) - CSP channels and `go` blocks (`<!`/`>!`/`alts!`, `pipeline`, `mult`/`mix`/`pub`/`sub`), on real OS threads or on [fibers](https://jolt-lang.net/docs/fibers.html).
- [core.logic](https://github.com/clojure/core.logic) - Relational logic programming (unification, `run`/`fresh`/`conde`, finite domains).
- [math.combinatorics](https://github.com/clojure/math.combinatorics) - Permutations, combinations, subsets, selections, cartesian products, partitions.
- [core.contracts](https://github.com/clojure/core.contracts) - Programming by contract (`contract`/`with-constraints`/`provide`), over `core.unify`.
- [data.zip](https://github.com/clojure/data.zip) - Zipper navigation, including `clojure.data.zip.xml`, via [xml](https://github.com/jolt-lang/xml).
- [data.csv](https://github.com/clojure/data.csv) - Reading and writing CSV.
- [data.codec](https://github.com/clojure/data.codec) - Base64 encode and decode over byte arrays.
- [data.priority-map](https://github.com/clojure/data.priority-map) - Priority maps (keyfn or a custom comparator), with `subseq`/`rsubseq`.
- [tools.macro](https://github.com/clojure/tools.macro) - Local macros (`macrolet`/`symbol-macrolet`), `mexpand`/`mexpand-all`.
- [algo.monads](https://github.com/clojure/algo.monads) - Monad macros and monads (maybe, seq, state, writer, reader, and more), over `tools.macro`.
- [test.check](https://github.com/clojure/test.check) - Property-based testing: generators, `quick-check`, shrinking.
- [tools.cli](https://github.com/clojure/tools.cli) - Command-line argument parsing.
- [tools.reader](https://github.com/clojure/tools.reader) - A Clojure reader written in Clojure, covering edn and the full reader, with indexing and pushback reader types.
- [rewrite-clj](https://github.com/clj-commons/rewrite-clj) - Parses and rewrites Clojure source while preserving whitespace and comments (nodes and a zipper), over `tools.reader`.
- [edamame](https://github.com/borkdude/edamame) - A configurable EDN/Clojure parser with source locations (`parse-string`, `parse-next`, syntax quote, reader conditionals, auto-resolve).
- [yamlstar](https://github.com/yaml/yamlstar) - YAML load and dump: a pure-Clojure parser with a JSON-safe integer policy.
- [medley](https://github.com/weavejester/medley) - Collection utilities.
- [ordered](https://github.com/clj-commons/ordered) - Insertion-ordered map and set (`ordered-map`/`ordered-set`), with transients and `#ordered/map`/`#ordered/set` reader tags.
- [config](https://github.com/yogthos/config) - Environment configuration.
- [aero](https://github.com/juxt/aero) - EDN configuration with tag literals (`#ref`/`#env`/`#or`/`#profile`/`#long`, and more).
- [mount](https://github.com/tolitius/mount) - Application state lifecycle (`defstate`, start/stop/swap, restart on recompile).
- [spindel](https://github.com/replikativ/spindel) - A cross-platform FRP runtime with a git-like memory model. Its experimental Jolt port runs the README example without a JVM, on a Jolt revision newer than v0.8.34.
- [boring](https://github.com/replikativ/boring) - CBOR serialization for Clojure and ClojureScript. On Jolt the same Maven dependency loads a portable codec that writes the JVM's bytes, while navigation, mmap and in-place editing stay JVM-only.

### Databases

- [clojure.jdbc](https://github.com/yogthos/clojure.jdbc) - Via [db](https://github.com/jolt-lang/db)'s `jdbc.core`, over built-in SQLite access.
- [migratus](https://github.com/yogthos/migratus) - Database migrations over [db](https://github.com/jolt-lang/db).
- [konserve](https://github.com/replikativ/konserve) - A key-value and document store protocol. Its file store runs on Jolt 0.8.31 on Linux with the same disk layout as the JVM and Node stores.

### Templating Markup and Text

- [Selmer](https://github.com/yogthos/Selmer) - Django-style templates.
- [hiccup](https://github.com/weavejester/hiccup) - HTML from Clojure data, on the [hiccup-app example](https://github.com/jolt-lang/examples/tree/main/hiccup-app).
- [markdown-clj](https://github.com/yogthos/markdown-clj) - Markdown to HTML, on the [markdown-app example](https://github.com/jolt-lang/examples/tree/main/markdown-app).
- [cuerdas](https://github.com/funcool/cuerdas) - String manipulation.
- [camel-snake-kebab](https://github.com/clj-commons/camel-snake-kebab) - Word-case conversions.
- [clj-rss](https://github.com/yogthos/clj-rss) - RSS feed generation, over [xml](https://github.com/jolt-lang/xml)'s `clojure.data.xml` emit.
- [text-diff](https://github.com/borkdude/text-diff) - Line-level diffing in unified `diff -u` format, with ANSI colorization.
- [supports-color](https://github.com/paintparty/supports-color) - Detects a terminal's color level and whether its background is dark or light.

### Date and Time

- [tick](https://github.com/juxt/tick) - Runs on Jolt through [time](https://github.com/jolt-lang/time), which adds the formatting and zone layer over core's base `java.time` types.

### Logging

- [tools.logging](https://github.com/clojure/tools.logging) - Runs verbatim over a native `clojure.tools.logging.impl` stderr backend.

## Tooling, Testing and Examples

- [nrepl](https://github.com/jolt-lang/nrepl) - nREPL middleware and client for editor connections, growing Jolt's built-in nREPL server into the op set editors like CIDER expect: sessions, completion, eldoc, macroexpand, tests, stack traces.
- [clojure-test-suite](https://github.com/jolt-lang/clojure-test-suite) - A `clojure.core` compliance test suite, originally built to characterize JVM Clojure's behavior for the [jank](https://github.com/clojurenative/clojurenative) native-code dialect, used here to validate Jolt's own conformance.
- [examples](https://github.com/jolt-lang/examples) - Runnable sample projects (an HTTP client and server, a Ring app, hiccup, Markdown, malli, a ray tracer, FFI) that double as a tour of the ecosystem. Each has a `deps.edn`; run one with `jolt run -m app.core` or `jolt -M:alias`.
- [standard-clojure-style-jolt](https://github.com/crimeminister/standard-clojure-style-jolt) - A port of [Standard Clojure Style](https://github.com/oakmac/standard-clojure-style-js) to Jolt: a `standard-clj` CLI (`check`/`fix`/`list`, stdin support, `.standard-clj.edn` config) plus a library API (`format`/`parse`/`parse-ns`), compiling to a native binary with no JVM.
- [fizzjolt](https://github.com/dxnn/fizzjolt) - A differential fuzzer that generates Clojure forms as data, runs each one on Jolt and on JVM Clojure, and reports where the results disagree.
- [grenadine](https://github.com/clojurestar/grenadine) - A portable dependency resolver in pure Clojure, pomegranate without the JVM, used by Glojure and Jolt. It resolves Maven, Git and local coordinates into tools.deps-shaped bases with deterministic locks.
- [jolt-bindgen](https://github.com/noonian/jolt-bindgen) - A binding generator that reads C headers with clang and writes `jolt.ffi` namespaces from them.
- [jolt-diplomat](https://github.com/jolt-lang/jolt-diplomat) - Generates Jolt bindings for a Rust crate annotated with [Diplomat](https://github.com/rust-diplomat/diplomat), with a small runtime library that handles lifetimes and marshaling.
- [yeesun](https://github.com/jlt-commons/yeesun) - Finds outdated dependencies in Jolt projects and updates them in place, reading `deps.edn`, `bb.edn` and GitHub Actions workflows, including the Jolt version they pin. A standalone binary that began as a fork of [antq](https://github.com/clj-commons/antq).
- [compiler-playground](https://github.com/jolt-lang/compiler-playground) - A place for experiments on the Jolt compiler, with a copy of jolt as a git subtree, a seeded workload generator with reference oracles, and `core.match` correctness tests and benchmarks.
- [clj-conformance](https://github.com/chucklehead-dev/clj-conformance) - Runs small Clojure programs on JVM Clojure, Jolt, Babashka, jank and ClojureCLR to find where they disagree, with a runtime and property matrix and a daily CI run.
- [jolt-ui-test](https://github.com/racklr-dev/jolt-ui-test) - One test language for Jolt UIs, whether terminal, CUI, native GUI or Blender-style. A state tier reads glimmer's reactive atoms without rendering, and a rendered tier drives the real process through a pty, widget tree or browser. Needs Jolt 0.8.34 or later.
- [tbd](https://github.com/racklr-dev/tbd) - A Gherkin BDD runner for Jolt, formerly jolt-gherkin, that sets scenarios beside tests, property laws and proofs against one behaviour graph, checked with [writ](https://github.com/jlt-commons/writ).
- [jolt-slopfuge](https://github.com/racklr-dev/jolt-slopfuge) - Lints prose against a list of stock AI phrasing and reports counts without rewriting anything unless asked. Runs under Jolt or Babashka, with JSON, grep and pretty reporters and a `--fix` mode.
- [is-jolt-fast-yet](https://github.com/jlt-commons/is-jolt-fast-yet) - Benchmarks tracking how Jolt performs against JVM Clojure, babashka and jank over time, with a [results page](https://jlt-commons.github.io/is-jolt-fast-yet/). A fork of is-jank-fast-yet.
- [glitter-uikit-demo](https://github.com/statonjr/glitter-uikit-demo) - Example macOS apps built with [glitter-uikit](https://github.com/jlt-commons/glitter-uikit), such as a particles demo and an FX demo, with a Brewfile that installs Jolt and its native dependencies.
- [heddle](https://github.com/bjeanes/heddle) - A language server proxy, built with Jolt, that sends each file to the right server for its part of the repo, whether that runs on the host or inside a Compose container. Editors and agents see one ordinary language server.

## Documentation and Guides

- [Getting Started](https://jolt-lang.net/docs/getting-started.html) - Requirements and installation for Linux and macOS.
- [b12n-gamedev-course](https://github.com/burinc/b12n-gamedev-course) - A free course that teaches Lisp and game programming together, in six phases from a first line of Clojure to a shipped raylib game, with Jolt as one of its three Lisps.
- [jolt-raylib](https://github.com/zhaoyul/jolt-raylib) - A game-development practice ground in Chinese: eleven lessons and small games that call raylib 6.0 straight through `jolt.ffi`, followed by an API gallery, each lesson ending in homework.
- [Rationale](https://jolt-lang.net/docs/rationale.html) - Why Jolt targets Chez Scheme instead of the JVM.
- [Differences from Clojure](https://jolt-lang.net/docs/differences.html) - Where Jolt's semantics diverge from JVM Clojure.
- [Host Interop](https://jolt-lang.net/docs/host-interop.html) - Supplying a missing `clojure.core` function or shimming a Java class Jolt doesn't cover yet.
- [Native Interop, the FFI](https://jolt-lang.net/docs/native-interop.html) - Calling C libraries directly from Jolt.
- [Cljc Interop](https://jolt-lang.net/docs/cljc-interop.html) - Writing `.cljc` code that runs on both the JVM and Jolt.
- [REPL-Driven Development](https://jolt-lang.net/docs/repl-driven-development.html) - Working against a live Jolt process.
- [Writing Libraries](https://jolt-lang.net/docs/writing-libraries.html) - Conventions for publishing a Jolt library.
- [Testing](https://jolt-lang.net/docs/testing.html) - How Jolt's own test suite and conformance checks run.
- [Building and Running](https://jolt-lang.net/docs/building-and-deps.html) - Building `jolt` from source and running projects.
- [deps.edn Internals](https://jolt-lang.net/docs/tools-deps.html) - How dependency resolution works under the hood.
- [Scheme Backends](https://jolt-lang.net/docs/scheme-backends.html) - Chez by default, Gambit compiled to JavaScript for the browser.
- [Fibers](https://jolt-lang.net/docs/fibers.html) - Jolt's lightweight concurrency primitive, underneath `core.async`.
- [Extension Points](https://jolt-lang.net/docs/extension-points.html) - Where and how to hook into the compiler.
- [Numeric Performance](https://jolt-lang.net/docs/numeric-performance.html) - The numeric tower and where its costs show up.
- [Module Map](https://jolt-lang.net/docs/MODULES.html) - A contributor-oriented tour of the `jolt` codebase.
- [RFCs](https://jolt-lang.net/docs/rfc/README.html) - Design notes behind Jolt's language decisions: transients, type hints, structural type inference, the numeric tower, and more.
- [Language Specification](https://jolt-lang.net/docs/spec/README.html) - The formal spec, including a coverage report against `clojure.core`.
- [jolt-lang.github.io](https://github.com/jolt-lang/jolt-lang.github.io) - The source of the jolt-lang.net documentation site.
- [writ-vs-tdd](https://github.com/yogthos/writ-vs-tdd) - An experiment that has one LLM solve four tasks from a plain spec, test-first, and spec-first with [writ](https://github.com/jlt-commons/writ), then scores each against a hidden reference and hundreds of mutants. The write-up includes the caveats and how to rerun it.

## Ecosystem Infrastructure

Shared tooling behind the jlt-commons and jolt-lang organizations, so no individual project maintainer has to build it alone.

- [docs-engine](https://github.com/jlt-commons/docs-engine) - A small Babashka static-site generator, its only external dependency `markdown-clj`, that turns a project's `docs/` markdown and a `site.edn` config into a GitHub Pages-ready site.
- [ci-builds](https://github.com/jlt-commons/ci-builds) - A fan-out CI tool that dispatches every project's own workflow against one pinned Jolt version and renders a single pass/fail table across the org, so a Jolt release regression is caught fleet-wide rather than repo by repo.
- [jolt-lang/ci-builds](https://github.com/jolt-lang/ci-builds) - The release cascade for jolt-lang, adapted from the one above. When a library gets a new tag, every library that depends on it moves its pin, passes its checks and gets a tag of its own, until the whole organization has caught up.
- [setup-jolt](https://github.com/jlt-commons/setup-jolt) - A GitHub Action that installs jolt on a runner from its prebuilt releases and verifies the published sha256, covering Linux x86_64 and macOS x86_64/arm64.
- [meta](https://github.com/jlt-commons/meta) - Governance and the project-proposal queue: how to propose a project, volunteer to maintain one, or ask for something the org isn't doing yet.
- [.github](https://github.com/jlt-commons/.github) - Org-wide default community health files (profile README, code of conduct, contributing guide, security policy, issue and PR templates), applied to any org repo that doesn't define its own.

## Related Projects

Other projects worth knowing about while exploring the Jolt ecosystem.

- [ClojureNative](https://github.com/clojurenative/clojurenative) - A native-code Clojure dialect on LLVM, formerly called jank. Its `clojure.core` compliance suite is what [clojure-test-suite](https://github.com/jolt-lang/clojure-test-suite) started from.
- [spool](https://github.com/jimmyhmiller/spool) - Clojure as a native program, derived from Jolt but on its own runtime written in [Coil](https://github.com/jimmyhmiller/coil). It compiles to machine code at the REPL and ahead of time.
- [clj-commons](https://github.com/clj-commons) - The community-maintained home for Clojure/JVM libraries. jlt-commons is modeled openly on it.
- [Clojure](https://clojure.org) - The language Jolt implements, still running on the JVM.
- [raylib-jnk](https://github.com/b12n-oss/raylib-jnk) - A guide to calling C and C++ from [jank](https://jank-lang.org), written while porting raylib's examples. The 213 ported examples live in [raylib-jank-demo](https://github.com/b12n-oss/raylib-jank-demo), one small project each, so they sit side by side with [raylib-jolt-demo](https://github.com/jlt-commons/raylib-jolt-demo). [Guide](https://b12n-oss.github.io/raylib-jnk/) and [gallery](https://b12n-oss.github.io/raylib-jank-demo/).
- [raygui-jnk](https://github.com/b12n-oss/raygui-jnk) - The 24 [raygui-jlt](https://github.com/jlt-commons/raygui-jlt) examples ported to jank, with the same names and descriptions so the two read as one library through two Clojure implementations. [Docs and gallery](https://b12n-oss.github.io/raygui-jnk/).
- [raylib-clj](https://github.com/b12n-oss/raylib-clj) - raylib bindings for Clojure on the JVM, calling the C library through [coffi](https://github.com/IGJoshua/coffi) over JDK 22's foreign-function API. Its 113 examples moved to [raylib-clj-demo](https://github.com/b12n-oss/raylib-clj-demo), laid out the same way as the Jolt and jank demos. [Docs](https://b12n-oss.github.io/raylib-clj/) and [gallery](https://b12n-oss.github.io/raylib-clj-demo/).
- [ClojureWasm](https://github.com/clojurewasm/ClojureWasm) - A JVM-free Clojure runtime written in Zig that calls WebAssembly from Clojure. It can load a library built with `jolt build --library` and call its exports through `jolt_lookup`.
- [clojure-cloaks](https://github.com/grav/clojure-cloaks) - Platform-idiomatic hello-world demos across Clojure dialects and runtimes, Jolt among them, with a dated comparison table of where each one runs.
- [clojure-like](https://github.com/ilevd/clojure-like) - A list of Clojure-like languages, ports, dialects, compilers and interpreters, Jolt included, with stars and last-push dates.
- [datomworld](https://github.com/sonwh98/datomworld) - datom.world, a multi-platform system that treats all computation as streams of tuples, with its own compiler frontend and CESK VMs. Its docs record an evaluation of Jolt as a test runner and a plan to port the codebase to it.
- [bioscoop](https://github.com/danielsz/bioscoop) - A Lisp DSL that compiles to FFmpeg filtergraphs. Its tools for extracting filter metadata from FFmpeg run on Jolt and call FFmpeg through `jolt.ffi`.

## Community and Support

- [#jolt on the Clojurians Slack](https://clojurians.net) - Development discussion, questions, and design decisions, shared with the wider Jolt community rather than split by organization.
- [jolt-lang/jolt issues](https://github.com/jolt-lang/jolt/issues) - Bug reports and feature requests for the language and compiler.
- [jlt-commons/meta issues](https://github.com/jlt-commons/meta/issues) - Propose a project, volunteer to maintain one, or ask for something new.
- [jolt-lang on GitHub](https://github.com/jolt-lang) - The core language organization.
- [jlt-commons on GitHub](https://github.com/jlt-commons) - The community organization for adopted and new libraries.

## Contributing

Contributions welcome. Read the [contribution guidelines](https://github.com/jlt-commons/awesome-jolt/blob/main/CONTRIBUTING.md) first, then open a pull request.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors to this list have waived
all copyright and related or neighboring rights to it, under the
[CC0 1.0 Universal](https://github.com/jlt-commons/awesome-jolt/blob/main/LICENSE) public domain dedication. This list only points
to and describes other people's work; each linked project keeps its own
license, so check a repository before depending on it.
