# ARTEM KOBZAR

Amsterdam, Netherlands • [a.kobzar.nlt@gmail.com](mailto:a.kobzar.nlt@gmail.com)

[https://github.com/JSMonk](https://github.com/JSMonk) • [https://www.linkedin.com/in/artem-kobzar-b63576153/](https://www.linkedin.com/in/artem-kobzar-b63576153/)

Software engineer with 10+ years of experience across full-stack applications, developer tools, compilers and programming language infrastructure. Background in technical leadership, product strategy, open standards development and building developer communities.

## PROGRAMMING LANGUAGES

**Primary** JavaScript, TypeScript, Kotlin • **Also used** Java, Dart, C#, Python, C, C++, Rust

## PROFESSIONAL EXPERIENCE

### JetBrains / Team Lead & Senior Compiler Engineer *Aug 2021 - Present*

*Kotlin, Java, JavaScript, TypeScript, WebAssembly*

**Team Lead since Jan 2025**

- Led a three-engineer Kotlin/JS team and defined its product strategy and technical goals. Presented the story at [KotlinConf 2026](https://www.youtube.com/watch?v=oNdxQohr2jY).
- Established direct feedback channels with enterprise users, library authors and the Kotlin community. Used their feedback to revise the roadmap and set development priorities.
- Modernized Kotlin/JS output with ECMAScript modules, classes and generators. Introduced file-to-file and incremental compilation, and integrated [SWC](https://swc.rs) into the toolchain.
- Redesigned Kotlin/JS interoperability to support features such as coroutines, interfaces and collections.
- Built Kotlin/Wasm debugging for IntelliJ IDEA and browser DevTools with source maps, [DWARF generation](https://github.com/JetBrains/kotlin/commit/1c1b3803af9810395c1024dd26c436d5427c4d98) and [custom object formatters](https://github.com/JetBrains/kotlin/commit/7e8b9e560a8e734729ddbde4bc412d741a19752d). Added [Wasm ignore-list support](https://github.com/v8/v8/commit/fd4ec8e144e16901981753c41144c84460c4e9aa) to V8. Presented the work at [WasmCon 2024](https://www.youtube.com/watch?v=JZExHNWRfHI).
- Designed [webMain](https://kotlinlang.org/docs/whatsnew2220.html#shared-source-set-for-js-and-wasmjs-targets) so libraries can share code across JS and Wasm and Compose Multiplatform apps can compile to both targets, with a JS fallback for browsers lacking Wasm features.
- Integrated emerging WebAssembly features into the Kotlin compiler, including [exception handling](https://github.com/WebAssembly/exception-handling).
- Advised the WebStorm team on how ECMAScript proposals could affect IDE features and usability.

### Auth0 / Senior Software Engineer, Consultant *Feb 2021 - Aug 2021*

*TypeScript, Node.js, Docker*

- Refactored the test suite with custom codemods, cutting execution time by 15%.
- Built isolated CLI integration tests using Docker and the system keychain.
- Created a Makefile-based linter to keep build commands consistent across internal projects.
- Introduced an RFC process for proposing and reviewing engineering changes.

### Wrike / Senior Software Engineer *Aug 2019 - Jun 2020*

*TypeScript, Dart, Angular*

- Redesigned API calls to reduce time to interaction in the web client by 30%.
- Built an extensible CI analytics platform using GraphQL to define analyses.
- Co-developed a system to show code owners in VS Code and automatically assign merge requests in CI.

### Hell Yeah LLC / Software Engineer *Feb 2019 - Aug 2019*

*JavaScript, Node.js, NestJS, React, AWS, DynamoDB*

- Reduced [chokidar](https://github.com/paulmillr/chokidar)’s package size by a factor of 17.
- Improved [readdirp](https://github.com/paulmillr/readdirp) and [chokidar](https://github.com/paulmillr/chokidar) performance by 200% and cut RAM use by 30% with stream backpressure.
- Wrote the first versions of Noble’s [RIPEMD-160](https://github.com/paulmillr/noble-hashes/blob/main/src/legacy.ts), [secp256k1](https://github.com/paulmillr/noble-secp256k1), [Ed25519](https://github.com/paulmillr/noble-ed25519) and [BLS12-381](https://github.com/paulmillr/noble-curves/blob/main/src/bls12-381.ts) libraries.

### WookieeLabs / JavaScript Developer *Dec 2017 - Feb 2019*

*JavaScript, Node.js (Koa, Express), Vue.js, React, React Native, PostgreSQL, CouchDB, MongoDB*

- Developed a declarative React Native animation module for doc.ai.
- Built NextLead’s page builder and cut end-to-end test execution time by 50%.

## OPEN SOURCE

- **[Hegel](https://github.com/JSMonk/hegel)** Created a static type checker for JavaScript with Hindley–Milner type inference.
- **[Sweet Monads](https://github.com/JSMonk/sweet-monads)** Built a zero-dependency TypeScript library for functional programming and lazy iteration.

## STANDARDS AND COMMUNITY

- **[TC39](https://tc39.es/)** Invited Expert, then JetBrains Delegate. Worked on the [source map spec](https://tc39.es/source-map/) and [Scopes](https://github.com/tc39/ecma426/blob/main/proposals/scopes.md). Jul 2023 - Present
- **[Google Summer of Code](https://summerofcode.withgoogle.com/archive/2024/projects/ukbrVzY3)** Mentored a contributor developing [Kotlin Storytale](https://github.com/Kotlin/Storytale). 2024
- **[UnderJS](https://underjs.ru/)** Hosted a JavaScript and web podcast on engines, framework internals and open source. 2019 - 2021
- **[HolyJS](https://holyjs.ru/)** Co-organized the JavaScript conference and served on its program committee. 2019 - 2021
- **[JavaScript.Ninja](https://javascript.ninja/)** Taught introductory and advanced courses in JavaScript, Node.js and React. 2017 - 2021

## EDUCATION

### National Technical University “Kharkiv Polytechnic Institute”

### Master’s in Computer Engineering *2019 - May 2021*

Thesis: Implementing iterator helpers for polyglot virtual machines with GraalJS and Truffle.

### Bachelor’s in Computer Engineering *2015 - Jun 2019*

Bachelor’s project: Built a static type checker for ahead-of-time compilation of JavaScript.
