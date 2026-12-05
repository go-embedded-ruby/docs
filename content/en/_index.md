---
title: "Home"
weight: 10
---

# go-embedded-ruby documentation {#go-embedded-ruby-documentation}

**A Ruby interpreter written in pure Go, with cgo disabled** — a bytecode VM with
the lexer, parser and compiler embedded in the binary. Embed it in a Go program, or
ship it as a single static executable that cross-compiles wherever Go does, with no
C toolchain and no libruby.

**How complete is it?** It passes **24,106** of ruby/spec's `language/` + `core/`
examples — a large and growing subset of Ruby, and **not** a drop-in replacement for
CRuby. That count is taken with ruby/spec's own version guards set to resolve at
Ruby **4.0.10**, the version this runtime reports and the latest MRI release: the
examples behind a `ruby_version_is "4.0"` guard are counted, and those behind
`ruby_version_is ""..."4.0"` are no longer asked for. The move from 3.4.1 was
measured before it was made, both engines built from one commit minus the
version string: **+144 passing**, and **27 examples that went red** — a figure
no pass total shows
([ruby#799](https://github.com/go-embedded-ruby/ruby/issues/799)).
[Conformance]({{< relref "conformance.md#where-it-stands-measured-2026-09-26" >}}) states
exactly what that counts and what it leaves out, and
[Known limitations]({{< relref "conformance.md#known-limitations" >}}) is worth reading before you
depend on it.

## Embedding it in a Go program {#embedding-it-in-a-go-program}

The public API is one function:

```go
import "github.com/go-embedded-ruby/ruby"

var out bytes.Buffer
err := ruby.Run(`puts "hello from Ruby"`, &out)   // out: "hello from Ruby\n"
```

Everything else lives under `internal/`, so this is the whole embedding surface
today. Measured behaviour worth knowing: there is **one writer, carrying both
streams** (`$stderr` and `warn` land in `out` too); a Ruby exception comes back as a
Go `error` (`ArgumentError: bad`), though `exit`, `exit!` and `abort` stop the
program and return **`nil`**, so a caller cannot tell “finished” from “stopped”;
**each call gets a fresh VM**, so the Ruby heap is not shared between `Run`s and
there is no exported way to hold a VM open, call a Ruby method from Go, or pass
Go values in; but **process state *is* shared** with the host and with every
other `Run` — `ENV`, the working directory, open files and signal handlers — which
is also why `require_relative` resolves against the **process working
directory**, since `Run` has no script to anchor to.

{{< callout type="warning" >}}
**`Run` is not a sandbox**


Conformance is the goal and MRI is not sandboxed either, so neither is this.
Through that one function, Ruby source can spawn `/bin/sh`, read and write
the filesystem as the host's uid, open sockets, `require` any absolute path,
and change the host's `ENV` and working directory. **Do not pass untrusted
Ruby to it.** Two things are deliberately out of reach: there is no path from
Ruby to the host's Go state, and the host's standard descriptors are not
exposed, so a script cannot write outside the `out` you passed. The
[repository README](https://github.com/go-embedded-ruby/ruby#run-is-not-a-sandbox)
carries the measurements.
{{< /callout >}}

go-embedded-ruby compiles Ruby source to bytecode and runs it on a stack VM in
the **mruby/YARV lineage**. Because the front-end (lexer + parser + compiler)
ships *inside* the binary, dynamic features like `eval` and runtime `require`
work without a separate toolchain. Ruby objects are ordinary Go heap objects, so
**Go's garbage collector is reused** rather than reimplemented.

Being pure Go buys three things at once: trivial cross-compilation, a single
static binary, and — most importantly — it is the **first Ruby embeddable in a
Go program with no C toolchain** ([go-mruby][go-mruby] needs cgo). The project
targets **Ruby 4.0** semantics and is grown test-first against a *differential
oracle* — every snippet's output is checked against **two independent reference
implementations, MRI (CRuby) 4.0.5 and JRuby**
([`scripts/oracle.sh`](https://github.com/go-embedded-ruby/ruby/blob/main/scripts/oracle.sh)
runs all three side by side) — with **100% coverage enforced in CI** on the two
POSIX lanes (ubuntu, macOS; the full `-race` suite also runs on windows, where a
few POSIX-only paths make the gate unreachable). Per-PR architecture cover is the
native `amd64` and `arm64` lanes plus a 32-bit `386` lane (and `go vet` for
32-bit `arm`); the four exotic 64-bit targets (riscv64, loong64, ppc64le, s390x)
and 32-bit `arm` are validated nightly under QEMU, the 64-bit ones also on
scheduled real hardware. Since v0.8.2 rbgo builds and passes its suite on 32-bit
targets, with the same Ruby semantics: Integer is a 64-bit Fixnum promoted to
Bignum on every target. See [Conformance]({{< relref "conformance.md#what-ci-enforces" >}}). Beyond synthetic tests, the bar is real-world Ruby: idioms and test suites
from **reference applications such as Rails** (ActiveSupport's pure-Ruby
`core_ext`) and **OpenVox**/Puppet drive the remaining work and double as
performance baselines against MRI and JRuby.

## Supported today {#supported-today}

Every feature below is **differential-tested against MRI Ruby 4.0.5**:

- **Values:** integers (`int64`, with automatic **Bignum** promotion on int64
  overflow and arbitrary-precision integer literals, **radix literals** `0x`/`0o`/
  bare-`0`-octal/`0b`/`0d` with underscores), floats (incl. **scientific
  notation** `1.5e3`/`1e-3`), strings (**single- and double-quoted**, with
  interpolation and heredocs), symbols (incl.
  **operator-method symbols** `:+`/`:<<`/`:[]=`/`:<=>`), arrays, hashes, ranges
  (incl. beginless/endless), `true`/`false`/`nil`, `self`, `Proc`/lambda,
  `Regexp`/`MatchData`, `Struct`.
- **Operators:** arithmetic (`+ - * / %`, Ruby floor division, `**`),
  comparison/`<=>`, `==`/`===`, bitwise/shift (`<< >> & | ^ ~`, arbitrary
  precision), `&&`/`||`, ternary, ranges; correct negative-literal precedence
  (`-2.abs == 2`, `-2**2 == -4`).
- **Control flow:** `if`/`elsif`/`else`, `unless`, `while`/`until`,
  `case`/`when`, statement modifiers (incl. modifier `rescue`,
  `expr rescue fallback`), `begin`/`rescue`/`ensure`/`else`/`retry`,
  `break`/`next`, `Kernel#loop`, and **`Fiber`** (cooperative coroutines on
  goroutines — `Fiber.new`/`resume`/`Fiber.yield`/`alive?`).
- **Concurrency:** **`Thread`** (`new`/`join`/`value`/`status`/`current`/`main`/
  `list`/`pass`, thread-locals, exception propagation on join), **`Mutex`**
  (`lock`/`try_lock`/`synchronize`/`owned?`) and **`Queue`** (blocking
  `push`/`pop`/`close`), on an **emulated GVL** — one Ruby thread runs at a time,
  matching MRI's memory model (race-free under the Go race detector).
- **Pattern matching (`case`/`in`):** value, variable-binding, class/constant,
  array (incl. splat and nested), hash (`deconstruct_keys`, `**rest`/`**nil`),
  find (`[*pre, x, *post]`), pin (`^x`) and alternative (`a | b`) patterns;
  the `=> name` binding suffix, guards (`if`/`unless`), the one-line forms
  `expr => pattern` and `expr in pattern`, and `NoMatchingPatternError`.
- **Assignment:** multiple assignment / destructuring (`a, b = 1, 2`,
  `x, *rest = …`, `*init, last = …`) and compound assignment
  (`+= -= *= /= %= <<= ||= &&=`).
- **Methods:** required / optional / `*splat` / keyword (`a:`, `b: 2`) /
  `**rest` / `&block` parameters, setter defs (`def name=`), **endless methods**
  (`def foo = expr`), **singleton method defs** (`def obj.foo` / `def Const.foo`),
  recursion, `return`, `super`.
- **Blocks / Procs / lambdas:** `{ }` / `do…end` closures, `yield`,
  `block_given?`, `&block` capture, **block params** with destructuring
  (`|(a, b)|`) and **rest** (`|*rest|`, `|head, *rest|`), **numbered params
  (`_1`/`_2`) and `it`**, `Proc`/`lambda`/**stabby `->(){}`**, `&proc` block-pass
  and `Symbol#to_proc` (the `&:sym` shorthand).
- **Classes & modules:** inheritance, `@ivars`, **`@@class variables`** (shared
  down the hierarchy), `new`/`initialize`, constants and constant assignment,
  **class methods** (`def self.foo`), modules + **`include`/`prepend`** (mixins,
  with ancestor-chain `super` through included/prepended modules and the
  singleton chain; `Module#ancestors`/`include?`),
  **`attr_accessor`/`reader`/`writer`**, **`Struct.new`**.
- **Metaprogramming:** dynamic dispatch via mutable method tables,
  `method_missing`, `send`/`public_send`, `respond_to?`, **`define_method`**,
  **`instance_eval`/`instance_exec`**, **`class_eval`/`module_eval`/`class_exec`**,
  `instance_variable_get`/`set`/`defined?`, **string `eval`** — the embedded
  front-end compiling Ruby at runtime (against the caller's `self`) — **`Binding`**
  (`binding`, `Binding#eval`, `eval(str, binding)`, `local_variable_get`/`set`/
  `defined?`, `local_variables`, `receiver` — capturing a frame's locals so
  eval'd code reads and writes them), the
  class/module **hooks** `inherited`/`included`/`method_added`/`extended`,
  **`define_singleton_method`/`extend`**, and **`$global variables`**.
- **Runtime loading:** **`require`/`require_relative`** load, compile and run a
  `.rb` file once (relative + search-path resolution, `LoadError` on miss) — the
  embedded front-end loading code at runtime.
- **Strings:** mutable (reference semantics) with `<<`/concat/replace/prepend/
  insert/`[]=`/slice!/the bang methods and `freeze`/`FrozenError`;
  interpolation, heredocs (`<<`/`<<-`/`<<~`), `%w`/`%i` literals,
  `%`/`format`/`sprintf`, case/strip/`split`/`each_char`/`lines`/`succ`(`next`)
  and friends.
- **Regular expressions:** `/re/imx` literals, `Regexp`/`MatchData`, `=~` /
  `match` / `match?` / `scan` / `gsub` / `sub` / `split`, and the match globals
  `$~` / `$1`..`$N` / `$&` / `` $` `` / `$'` — running on the standalone pure-Go
  [go-ruby-regexp][go-ruby-regexp] engine, so the build stays **CGO=0**.
- **Standard library leaves:** **`JSON`** (`generate`/`dump`/`pretty_generate`/
  `parse` + `Object#to_json`, key order preserved), **`Digest`** (MD5/SHA1/
  SHA256/SHA512), **`Base64`**, and **`Zlib`** (crc32/adler32 + Deflate/Inflate)
  — all `require`-able and pure-Go.
- **`Marshal`** (`dump`/`load`/`restore` + `MAJOR_VERSION`/`MINOR_VERSION`):
  Ruby's binary serialization, **byte-for-byte identical to MRI** across
  Integer/Bignum, Float, Symbol, String, Array and Hash (incl. defaults), with
  the symbol and object-link tables so shared objects and cycles round-trip.
  Runs on the standalone pure-Go [go-ruby-marshal][go-ruby-marshal] engine, so
  the build stays **CGO=0**.
- **File & Random:** **`File`** — path helpers and `read`/`write`/`exist?`/
  `size`/`delete` (`Errno::ENOENT` on a missing path); **`Random`** — a bit-exact
  reimplementation of MRI's seeded MT19937.
- **IO & Dir:** **`IO`** with `$stdout`/`$stderr`/`STDOUT`/`STDERR`/`$stdin` as
  real objects, **`StringIO`** (`require "stringio"`) with the full read/write
  surface, and `Kernel#warn` — `puts`/`print`/`p` route through the current
  `$stdout` so reassigning it to a `StringIO` captures output, as in MRI;
  **`Dir`** — `entries`/`children`/`glob`, `exist?`/`empty?`/`pwd`/`home`,
  `mkdir`/`rmdir`/`chdir`, raising `Errno::ENOENT`/`Errno::EEXIST`.
- **Collections:** Array / Hash / Range with `Enumerable` (map/select/reduce/
  `minmax`/…) and `Comparable`, both written once in embedded Ruby; Array **bang
  methods** (`map!`/`sort!`/`select!`/`reject!`/`compact!`/`uniq!`/`reverse!`),
  **structural/combinatorial ops** (`transpose`/`product`/`combination`/`to_h`),
  the **`Hash[…]`** constructor, **String ranges** (`("a".."e")` via
  `String#succ`); **`Range#step`/`Integer#step`**; an eager **`Enumerator`** — every blockless
  iterator returns one, with `next`/`peek`/`rewind`/`with_index`/`to_a` and full
  `Enumerable` chaining — and **`Enumerator::Lazy`** (`lazy`) for deferred chains
  over finite or infinite sources.
- **Objects:** `dup`/`clone`/`freeze`/`frozen?`, `equal?`,
  `object_id`/`__id__` (MRI's deterministic immediate-value ids, stable per
  reference object), `instance_variable_get`/`set`.
- **Numeric & scientific stack:** `Complex`, `Rational`, the `Math` module, and a
  **cgo-free scientific stack** — `NDArray` (NumPy-style arrays), an `FFT` module
  (numpy.fft-style transforms), `Special` and `Stats` (scipy.special's 67 functions
  and scipy.stats's 32 univariate distributions), `Integrate` and `Optimize`
  (scipy.integrate's quadrature and scipy.optimize's root finders and minimisers),
  `Image` (scikit-image-style processing) — plus container/value types `Set`, `Bag`
  (multiset), `Time`, `Date` and `BigDecimal`, each binding a pure-Go sibling library
  (go-ndarray / go-fft / go-numerics / go-statistics / go-images / go-composites). See
  [Scientific stack]({{< relref "scientific-stack.md" >}}).
- **Native capability modules:** a set of `require`-able modules, each backed by a
  canonical pure-Go `go-ruby-*` library so the build stays **CGO=0**. They wrap
  real I/O / network / crypto engines, so throughput tracks the underlying driver
  rather than the interpreter:
    - *Databases & KV stores* — **`mysql2`** (MySQL client), **`mongo`**+**`bson`**
      (MongoDB with ordered BSON docs), **`etcd`**/**`etcdv3`** (etcd v3 KV:
      get/put/txn/lease/watch/lock), **`bolt`** (embedded bbolt B+tree, files
      interoperable with reference bbolt).
    - *Messaging* — **`nats`** (publish/subscribe/request), **`kafka`**
      (producer/consumer/admin, over franz-go).
    - *RPC, serialization & columnar data* — **`grpc`** (server + client stub,
      one program can be both peers), **`google/protobuf`** (wire-compatible
      Protocol Buffers + well-known types), **`arrow`** (Apache Arrow arrays /
      record batches / tables), **`parquet`** (Arrow-backed reader / writer).
    - *Web & security* — **`faraday`** (HTTP client), **`puma`** (Rack HTTP server
      under the emulated GVL), **`graphql`** (type system + query execution),
      **`saml`**/**`ruby-saml`** (SAML SSO, `OneLogin::RubySaml`), **`webauthn`**
      (WebAuthn / FIDO2), **`acme`** (ACME / Let's Encrypt `Acme::Client`),
      **`rbnacl`** (NaCl / libsodium), **`age`** (age file encryption, interop with
      the reference `age` CLI).
    - *Documents & observability* — **`prawn`** (PDF generation, well-formed
      PDF 1.3+), **`bleve`** (full-text search), **`opentelemetry`** (distributed
      tracing over the OpenTelemetry Go SDK).
- **WebAssembly:** the **WASI** target (`GOOS=wasip1 GOARCH=wasm`) builds and runs
  — verified under [wazero](https://wazero.io), and gated in CI. The **browser**
  target (`GOOS=js GOARCH=wasm`) builds too, and has its own lane
  (`wasm (js, browser)`) since
  [ruby#684](https://github.com/go-embedded-ruby/ruby/pull/684). On any wasm target the gems whose backends need
  real TCP sockets or OS facilities (`grpc`, `nats`, `kafka`, `mysql2`, `mongo`,
  `arrow`, `parquet`, and the `redis`-backed `sidekiq`/`resque`) are **compiled
  out** and `require` raises a clean `LoadError`; the native build is unchanged.
  See [WebAssembly]({{< relref "webassembly.md" >}}).

Closed-world builds have landed (`rbgo build --closed` bakes the program in as
bytecode and drops the front-end; `--target wasm` cross-compiles it to the
browser). Still ahead (see the [roadmap]({{< relref "roadmap.md" >}})):
conformance and representation/perf tuning (Phase 8).

## Running real-world Ruby: Puppet {#running-real-world-ruby-puppet}

Beyond parsing real-world Ruby, **rbgo runs the real [Puppet](https://github.com/puppetlabs/puppet)
`puppet apply` CLI end-to-end**. `require "puppet"` **fully boots** the framework
(Puppet 8.11.0) on a pure-Go CGO=0 `rbgo` — its pure-Ruby gem dependencies
(`semantic_puppet`, `concurrent-ruby`, `facter`, …) load on the `$LOAD_PATH` — and
a manifest then travels the **complete** Puppet path: the genuine
`Puppet::Util::CommandLine` → `Puppet::Application::Apply` entry point (real
`OptionParser`), all types + providers loaded, the settings catalog applied to
disk, then the user catalog applied through the transaction / RAL. The real CLI
emits genuine Puppet output and exits `0` — `apply -e 'notify { "hello": message
=> "hi from rbgo cli" }'` prints `Notice: hi from rbgo cli` and `Notice:
…/Notify[hello]/message: defined 'message' as 'hi from rbgo cli'`.

This is the **C-extension → pure-Go shim** strategy validated end to end: a real
Ruby app ships as one static CGO=0 binary because its C-backed gem APIs are backed
by pure Go (Puppet's deps are pure Ruby, so they load as-is). Reaching the CLI
added a real `OptionParser`, `File::Stat`/`FileTest` + on-disk filesystem
operations, and deep Ruby fixes (`class_eval` lexical scope, `return` in
`define_method`, class-method `super`, …) on top of the earlier boot surface
(`autoload`, `ERB`, `openssl` with real crypto, `net/http`, `StringScanner`,
`fileutils`, …). Three resource types now converge end-to-end through the
transaction / RAL: **`notify`**, **`file`** (managing a real file on disk), and
**`exec`** — which runs its command via pure-Go process execution, honouring the
`onlyif` / `unless` / `creates` / `path` guards — and `puppet apply` exits
cleanly, the YAML run report / state round-tripping through the pure-Go Psych
emitter / loader. The honest frontier is the **broader resource providers**:
`user` / `group` are provider-ready, while `package` / `service` need a host
package manager / systemd and root. See
[Conformance]({{< relref "conformance.md#running-puppet-puppet-apply-runs-end-to-end" >}}).

## Repositories {#repositories}

| Repo | What it is |
| --- | --- |
| [`ruby`](https://github.com/go-embedded-ruby/ruby) | the interpreter — the bytecode VM, the compiler, and the `rbgo` CLI binary (it imports the front-end below) |
| [`docs`](https://github.com/go-embedded-ruby/docs) | this documentation site (MkDocs Material, versioned with mike) |
| [`go-embedded-ruby.github.io`](https://github.com/go-embedded-ruby/go-embedded-ruby.github.io) | the organization landing page (Hugo) |

## Ecosystem — the `go-ruby-*` family {#ecosystem-the-go-ruby-family}

rbgo is increasingly assembled from a family of **standalone pure-Go (CGO=0),
MRI-compatible libraries** living in **sibling orgs**, each with **100% coverage
and 6-arch CI**, that the interpreter composes and binds as native modules. The
design principle is a clean seam: a stdlib piece whose work is **pure compute and
needs no interpreter** — a regexp matcher, an ERB compiler, a YAML emitter, a
Marshal codec, an OptionParser argv engine — becomes a reusable standalone
library, while only the thin **interpreter-dependent glue** stays in rbgo. rbgo
still ships as a **single CGO=0 static binary**; every extracted piece is
independently reusable, tested and 6-arch by any Go program.

The family is a growing set of **standalone pure-Go modules — all CI-green, 100%
coverage and 6-arch**. The `go.mod` currently **binds 178 such modules across 176
orgs into rbgo** as
native modules — including the front-end ([go-ruby-parser](https://github.com/go-ruby-parser)),
the regexp engine ([go-ruby-regexp](https://github.com/go-ruby-regexp)), and
[go-ruby-erb](https://github.com/go-ruby-erb),
[go-ruby-marshal](https://github.com/go-ruby-marshal),
[go-ruby-yaml](https://github.com/go-ruby-yaml),
[go-ruby-format](https://github.com/go-ruby-format),
[go-ruby-optparse](https://github.com/go-ruby-optparse),
[go-ruby-strscan](https://github.com/go-ruby-strscan).

The full bound family (alphabetical, all native modules in `go.mod`):

[`aasm`](https://github.com/go-ruby-aasm/aasm), [`abbrev`](https://github.com/go-ruby-abbrev/abbrev), [`acme`](https://github.com/go-ruby-acme/acme), [`actioncable`](https://github.com/go-ruby-actioncable/actioncable), [`actionmailer`](https://github.com/go-ruby-actionmailer/actionmailer), [`actionpack`](https://github.com/go-ruby-actionpack/actionpack), [`actionview`](https://github.com/go-ruby-actionview/actionview), [`activejob`](https://github.com/go-ruby-activejob/activejob), [`activemodel`](https://github.com/go-ruby-activemodel/activemodel), [`activerecord`](https://github.com/go-ruby-activerecord/activerecord), [`activestorage`](https://github.com/go-ruby-activestorage/activestorage), [`activesupport`](https://github.com/go-ruby-activesupport/activesupport), [`addressable`](https://github.com/go-ruby-addressable/addressable), [`age`](https://github.com/go-ruby-age/age), [`arrow`](https://github.com/go-ruby-arrow/arrow), [`async`](https://github.com/go-ruby-async/async), [`augeas`](https://github.com/go-ruby-augeas/augeas), [`base64`](https://github.com/go-ruby-base64/base64), [`bbolt`](https://github.com/go-ruby-bbolt/bbolt), [`bcrypt`](https://github.com/go-ruby-bcrypt/bcrypt), [`benchmark`](https://github.com/go-ruby-benchmark/benchmark), [`bigdecimal`](https://github.com/go-ruby-bigdecimal/bigdecimal), [`bleve`](https://github.com/go-ruby-bleve/bleve), [`builder`](https://github.com/go-ruby-builder/builder), [`bundler`](https://github.com/go-ruby-bundler/bundler), [`cancancan`](https://github.com/go-ruby-cancancan/cancancan), [`capistrano`](https://github.com/go-ruby-capistrano/capistrano), [`capybara`](https://github.com/go-ruby-capybara/capybara), [`cgi`](https://github.com/go-ruby-cgi/cgi), [`chronic`](https://github.com/go-ruby-chronic/chronic), [`cmath`](https://github.com/go-ruby-cmath/cmath), [`commonmark`](https://github.com/go-commonmark/commonmark), [`concurrent-ruby`](https://github.com/go-ruby-concurrent-ruby/concurrent-ruby), [`confd`](https://github.com/go-ruby-confd/confd), [`connection-pool`](https://github.com/go-ruby-connection-pool/connection-pool), [`csv`](https://github.com/go-ruby-csv/csv), [`date`](https://github.com/go-ruby-date/date), [`deep-merge`](https://github.com/go-ruby-deep-merge/deep-merge), [`devise`](https://github.com/go-ruby-devise/devise), [`did-you-mean`](https://github.com/go-ruby-did-you-mean/did-you-mean), [`digest`](https://github.com/go-ruby-digest/digest), [`dotenv`](https://github.com/go-ruby-dotenv/dotenv), [`dry-struct`](https://github.com/go-ruby-dry-struct/dry-struct), [`dry-types`](https://github.com/go-ruby-dry-types/dry-types), [`dry-validation`](https://github.com/go-ruby-dry-validation/dry-validation), [`erb`](https://github.com/go-ruby-erb/erb), [`erubi`](https://github.com/go-ruby-erubi/erubi), [`etcd`](https://github.com/go-ruby-etcd/etcd), [`excon`](https://github.com/go-ruby-excon/excon), [`facter`](https://github.com/go-ruby-facter/facter), [`factory-bot`](https://github.com/go-ruby-factory-bot/factory-bot), [`faker`](https://github.com/go-ruby-faker/faker), [`faraday`](https://github.com/go-ruby-faraday/faraday), [`fast-gettext`](https://github.com/go-ruby-fast-gettext/fast-gettext), [`find`](https://github.com/go-ruby-find/find), [`format`](https://github.com/go-ruby-format/format), [`friendly-id`](https://github.com/go-ruby-friendly-id/friendly-id), [`getoptlong`](https://github.com/go-ruby-getoptlong/getoptlong), [`grape`](https://github.com/go-ruby-grape/grape), [`graphql`](https://github.com/go-ruby-graphql/graphql), [`grpc`](https://github.com/go-ruby-grpc/grpc), [`haml`](https://github.com/go-ruby-haml/haml), [`hanami`](https://github.com/go-ruby-hanami/hanami), [`hcl2`](https://github.com/go-ruby-hcl2/hcl2), [`hiera`](https://github.com/go-ruby-hiera/hiera), [`hocon`](https://github.com/go-ruby-hocon/hocon), [`http`](https://github.com/go-ruby-http/http), [`httparty`](https://github.com/go-ruby-httparty/httparty), [`i18n`](https://github.com/go-ruby-i18n/i18n), [`images`](https://github.com/go-ruby-images/images), [`ipaddr`](https://github.com/go-ruby-ipaddr/ipaddr), [`irb`](https://github.com/go-ruby-irb/irb), [`jbuilder`](https://github.com/go-ruby-jbuilder/jbuilder), [`jekyll`](https://github.com/go-ruby-jekyll/jekyll), [`json`](https://github.com/go-ruby-json/json), [`jwt`](https://github.com/go-ruby-jwt/jwt), [`kafka`](https://github.com/go-ruby-kafka/kafka), [`kaminari`](https://github.com/go-ruby-kaminari/kaminari), [`kramdown`](https://github.com/go-kramdown/kramdown), [`liquid`](https://github.com/go-liquid/liquid), [`logger`](https://github.com/go-ruby-logger/logger), [`mail`](https://github.com/go-ruby-mail/mail), [`marshal`](https://github.com/go-ruby-marshal/marshal), [`matrix`](https://github.com/go-ruby-matrix/matrix), [`mime-types`](https://github.com/go-ruby-mime-types/mime-types), [`minitest`](https://github.com/go-ruby-minitest/minitest), [`money`](https://github.com/go-ruby-money/money), [`mongodb`](https://github.com/go-ruby-mongodb/mongodb), [`msgpack`](https://github.com/go-ruby-msgpack/msgpack), [`multi-json`](https://github.com/go-ruby-multi-json/multi-json), [`mustache`](https://github.com/go-mustache/mustache), [`mysql`](https://github.com/go-ruby-mysql/mysql), [`nats`](https://github.com/go-ruby-nats/nats), [`net-ftp`](https://github.com/go-ruby-net-ftp/net-ftp), [`net-http`](https://github.com/go-ruby-net-http/net-http), [`net-imap`](https://github.com/go-ruby-net-imap/net-imap), [`net-pop`](https://github.com/go-ruby-net-pop/net-pop), [`net-sftp`](https://github.com/go-ruby-net-sftp/net-sftp), [`net-smtp`](https://github.com/go-ruby-net-smtp/net-smtp), [`nokogiri`](https://github.com/go-nokogiri/nokogiri), [`oauth2`](https://github.com/go-ruby-oauth2/oauth2), [`observer`](https://github.com/go-ruby-observer/observer), [`oidc`](https://github.com/go-ruby-oidc/oidc), [`omniauth`](https://github.com/go-ruby-omniauth/omniauth), [`openbao`](https://github.com/go-ruby-openbao/openbao), [`openstack`](https://github.com/go-ruby-openstack/openstack), [`opentelemetry`](https://github.com/go-ruby-opentelemetry/opentelemetry), [`opentype`](https://github.com/go-ruby-opentype/opentype), [`optparse`](https://github.com/go-ruby-optparse/optparse), [`ostruct`](https://github.com/go-ruby-ostruct/ostruct), [`pagy`](https://github.com/go-ruby-pagy/pagy), [`paper-trail`](https://github.com/go-ruby-paper-trail/paper-trail), [`parquet`](https://github.com/go-ruby-parquet/parquet), [`parser`](https://github.com/go-ruby-parser/parser), [`pathname`](https://github.com/go-ruby-pathname/pathname), [`pg`](https://github.com/go-ruby-pg/pg), [`prawn`](https://github.com/go-ruby-prawn/prawn), [`prettyprint`](https://github.com/go-ruby-prettyprint/prettyprint), [`prime`](https://github.com/go-ruby-prime/prime), [`protobuf`](https://github.com/go-ruby-protobuf/protobuf), [`pstore`](https://github.com/go-ruby-pstore/pstore), [`public-suffix`](https://github.com/go-ruby-public-suffix/public-suffix), [`puma`](https://github.com/go-ruby-puma/puma), [`pundit`](https://github.com/go-ruby-pundit/pundit), [`puppet`](https://github.com/go-ruby-puppet/puppet), [`puppet-resource-api`](https://github.com/go-ruby-puppet-resource-api/puppet-resource-api), [`racc`](https://github.com/go-ruby-racc/racc), [`rack`](https://github.com/go-ruby-rack/rack), [`rails`](https://github.com/go-ruby-rails/rails), [`railties`](https://github.com/go-ruby-railties/railties), [`rake`](https://github.com/go-ruby-rake/rake), [`ransack`](https://github.com/go-ruby-ransack/ransack), [`rdoc`](https://github.com/go-ruby-rdoc/rdoc), [`redis`](https://github.com/go-ruby-redis/redis), [`regexp`](https://github.com/go-ruby-regexp/regexp), [`reline`](https://github.com/go-ruby-reline/reline), [`resolv`](https://github.com/go-ruby-resolv/resolv), [`resque`](https://github.com/go-ruby-resque/resque), [`rexml`](https://github.com/go-ruby-rexml/rexml), [`roda`](https://github.com/go-ruby-roda/roda), [`rolify`](https://github.com/go-ruby-rolify/rolify), [`rouge`](https://github.com/go-rouge/rouge), [`rqrcode`](https://github.com/go-ruby-rqrcode/rqrcode), [`rspec`](https://github.com/go-ruby-rspec/rspec), [`rss`](https://github.com/go-ruby-rss/rss), [`rubocop`](https://github.com/go-ruby-rubocop/rubocop), [`rubygems`](https://github.com/go-ruby-rubygems/rubygems), [`saml`](https://github.com/go-ruby-saml/saml), [`sass`](https://github.com/go-ruby-sass/sass), [`scanf`](https://github.com/go-ruby-scanf/scanf), [`securerandom`](https://github.com/go-ruby-securerandom/securerandom), [`semantic-puppet`](https://github.com/go-ruby-semantic-puppet/semantic-puppet), [`sequel`](https://github.com/go-ruby-sequel/sequel), [`shellwords`](https://github.com/go-ruby-shellwords/shellwords), [`shrine`](https://github.com/go-ruby-shrine/shrine), [`sidekiq`](https://github.com/go-ruby-sidekiq/sidekiq), [`simplecov`](https://github.com/go-ruby-simplecov/simplecov), [`sinatra`](https://github.com/go-ruby-sinatra/sinatra), [`slim`](https://github.com/go-ruby-slim/slim), [`sodium`](https://github.com/go-ruby-sodium/sodium), [`sqlite3`](https://github.com/go-ruby-sqlite3/sqlite3), [`strscan`](https://github.com/go-ruby-strscan/strscan), [`thor`](https://github.com/go-ruby-thor/thor), [`timecop`](https://github.com/go-ruby-timecop/timecop), [`toml`](https://github.com/go-ruby-toml/toml), [`tsort`](https://github.com/go-ruby-tsort/tsort), [`typhoeus`](https://github.com/go-ruby-typhoeus/typhoeus), [`tzinfo`](https://github.com/go-ruby-tzinfo/tzinfo), [`unicode-normalize`](https://github.com/go-ruby-unicode-normalize/unicode-normalize), [`uri`](https://github.com/go-ruby-uri/uri), [`vcr`](https://github.com/go-ruby-vcr/vcr), [`warden`](https://github.com/go-ruby-warden/warden), [`webauthn`](https://github.com/go-ruby-webauthn/webauthn), [`webmock`](https://github.com/go-ruby-webmock/webmock), [`webrick`](https://github.com/go-ruby-webrick/webrick), [`widgets`](https://github.com/go-ruby-widgets/widgets), [`xslt`](https://github.com/go-xslt/xslt), [`yaml`](https://github.com/go-ruby-yaml/yaml), [`zeitwerk`](https://github.com/go-ruby-zeitwerk/zeitwerk), [`zlib`](https://github.com/go-ruby-zlib/zlib), [`activeldap`](https://github.com/go-ruby-activeldap/activeldap), [`ldap`](https://github.com/go-ruby-ldap/ldap), [`fast-gettext-locale`](https://github.com/go-ruby-fast-gettext-locale/fast-gettext-locale) — each at `github.com/go-ruby-<name>/<name>`, except `commonmark`, `kramdown`, `liquid`, `mustache`, `nokogiri`, `rouge` and `xslt`, which are bound from `github.com/go-<name>/<name>`. (`set` is **not** bound: `Set` is implemented in-tree, over rbgo's own `object.Hash`.)

The scientific / container stack ([go-ndarray](https://github.com/go-ndarray/ndarray),
[go-fft](https://github.com/go-fft/fft), [go-numerics](https://github.com/go-numerics),
[go-statistics](https://github.com/go-statistics), [go-images](https://github.com/go-images/images),
[go-composites](https://github.com/go-composites)) binds in the same way.

## How it differs from goruby {#how-it-differs-from-goruby}

There is an existing Go project also called [goruby][goruby]. go-embedded-ruby
takes a deliberately different path:

- **Bytecode VM, not an AST-walking interpreter.** Source is compiled to a YARV
  -style instruction sequence (ISeq) and executed on a stack machine, rather
  than re-walking the syntax tree on every call.
- **Single, tree-shaken static binary.** `rbgo build` selects only the reached
  stdlib and links one self-contained executable.
- **Dynamic `eval` / `require` via an embedded front-end.** The full compiler
  pipeline is in the binary, so code can be parsed and compiled at runtime.
- **Ruby 4.0 as the target.** Behaviour is checked against MRI rather than
  approximated.

## Where to go next {#where-to-go-next}

- [Architecture overview]({{< relref "architecture/_index.md" >}}) — the compilation pipeline and
  the packages that make it up.
- [Roadmap (phases)]({{< relref "roadmap.md" >}}) — the nine phases from vertical slice to
  conformance and performance.
- [Phase 0 — Vertical slice]({{< relref "phases/phase0.md" >}}) — what runs today and how it is
  tested.

Source lives at
[github.com/go-embedded-ruby/ruby](https://github.com/go-embedded-ruby/ruby).

[go-mruby]: https://github.com/mitchellh/go-mruby
[go-ruby-regexp]: https://github.com/go-ruby-regexp
[go-ruby-marshal]: https://github.com/go-ruby-marshal/marshal
[go-ruby-parser]: https://github.com/go-ruby-parser/parser
[goruby]: https://github.com/goruby/goruby
