# lepic-flutter usage guide

This guide covers how a Flutter app uses the `lepic` package: building and bundling the native
library, starting the runtime, creating and opening a wallet, keeping its secrets in the app's
storage, sending and receiving by each method, contacts, errors and tests. The package wraps
[LEPIC](https://github.com/BTLabsUK/lepic), the Rust wallet core, through
[flutter_rust_bridge](https://github.com/fzyzcjy/flutter_rust_bridge) 2.13.0. The
[README](../README.md) has the short version.

Every call is an `async` method that returns a Future or a Stream. A failed call throws a
[`WalletError`](#errors). LEPIC's own documents describe the behaviour behind each call: the
[FFI reference](https://github.com/BTLabsUK/lepic/blob/main/docs/ffi.md), the
[protocols](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/README.md) and the
[configuration](https://github.com/BTLabsUK/lepic/blob/main/docs/configuration.md). The Dart doc
comments in `lib/src/rust/api/` are generated from the Rust doc comments and list the errors of
every call.

## Contents

- [Package layout](#package-layout)
- [Build and generate](#build-and-generate)
- [Native libraries](#native-libraries)
- [The runtime](#the-runtime)
- [Configuration](#configuration)
- [Wallet lifecycle](#wallet-lifecycle)
- [Secret store, password and PIN](#secret-store-password-and-pin)
- [Events](#events)
- [Sending and receiving](#sending-and-receiving)
- [Listeners and Tor](#listeners-and-tor)
- [Invoices](#invoices)
- [Contacts and pairing](#contacts-and-pairing)
- [Delivery](#delivery)
- [QR codes and in-person transfers](#qr-codes-and-in-person-transfers)
- [epic1 links](#epic1-links)
- [Sign in with Epic Cash](#sign-in-with-epic-cash)
- [Offline sessions](#offline-sessions)
- [Secrets that cross the boundary](#secrets-that-cross-the-boundary)
- [Errors](#errors)
- [Testing](#testing)

## Package layout

`import 'package:lepic/lepic.dart';` exports the public API:

| Item | Source |
|---|---|
| `EpicWallet`, `LepicRuntime`, the config, result and event types | `lib/src/rust/api/*.dart`, generated |
| `SecretStore`, `lepicSecretStore` | `lib/lepic.dart`, hand-written |
| `RustLib` | `lib/src/rust/frb_generated.dart`, generated |

`import 'package:lepic/testing.dart';` exports the scripted node and relay for tests
([Testing](#testing)). It needs a library built with LEPIC's `mock` feature and is not for apps.

`lib/lepic.dart` does not export `lib/src/rust/api/in_person.dart` or
`lib/src/rust/api/contact.dart`. The top-level functions `inPersonQrParts`, `inPersonQrRead`,
`inPersonLinkParse`, `inPersonRequestVerify` and `sealedFileExtension` live in those two files.

The Rust half of the bridge, `frb_generated.rs`, lives in LEPIC. One codegen run writes both
halves, so the Dart code and the native library must come from the same LEPIC commit. `lepic.rev`
holds that commit.

## Build and generate

`tool/lepic.sh` is the one entry point. It clones LEPIC at the commit in `lepic.rev` into
`third_party/lepic` and runs every build and check there.

| Command | Does |
|---|---|
| `sync` | clones or updates LEPIC at the pin |
| `build linux`, `android`, `windows`, `all` or Rust target triples | builds release libraries into `native/<triple>/`; `all` builds every target the host can |
| `test [flutter test args]` | builds the mock library into `test_native/`, then runs `flutter test` |
| `emulator-test [serial]` | runs `emulator_test/` on an attached Android device or emulator |
| `generate` | runs flutter_rust_bridge codegen from LEPIC's `crates/lepic-ffi/src/api`; writes the Dart half into `lib/src/rust/` and the Rust half and `bridge.sha256` into the LEPIC checkout |
| `check` | fails when either half of the bridge differs from what the pinned LEPIC generates |
| `lib` | prints the path of the Linux library, `native/x86_64-unknown-linux-gnu/liblepic_ffi.so` |

Environment variables:

| Variable | Effect |
|---|---|
| `WFE_TOR` | `0`, `false` or `off` builds without Tor |
| `LEPIC_DIR` | uses this LEPIC checkout instead of `third_party/lepic` |
| `LEPIC_REPO` | clones LEPIC from this URL |

`build`, `test` and `check` need a clean LEPIC checkout at the pin. `generate` accepts any commit.
`bridge.sha256` in LEPIC's `crates/lepic-ffi` records what the two halves were generated from, and
`tool/generate.dart` holds the codegen settings. The same flutter_rust_bridge version must appear
in `pubspec.yaml`, in LEPIC's `Cargo.lock` and in the `flutter_rust_bridge_codegen` binary
(2.13.0); `generate` stops when they differ.

To use another LEPIC commit whose Rust half is committed, write it into `lepic.rev`, run
`tool/lepic.sh sync` and `tool/lepic.sh generate`, commit the regenerated `lib/src/rust/`, and
rebuild the libraries.

## Native libraries

The package ships no binary. `tool/lepic.sh build` compiles `lepic-ffi` into
`native/<rust target>/` and writes three files next to each library:

| File | Holds |
|---|---|
| `SHA256SUMS` | the SHA-256 of the library, in `sha256sum` format |
| `SOURCE` | `lepic <commit>` and `tree clean` |
| `FEATURES` | one line per `lepic-ffi` feature the library was built with, such as `tor` |

At app build time `hook/build.dart` finds the library for the target, checks it and registers it
as a native asset named `src/rust/frb_generated.io.dart`, loaded as a bundled dynamic library.
The hook throws when:

- the library or `SHA256SUMS` is missing, or `SHA256SUMS` does not record exactly one hash for the
  library, or the hash differs;
- `SOURCE` lacks the line `lepic <commit>` for the commit in `lepic.rev`, or lacks `tree clean`;
- the `tor` user define does not match `FEATURES` (below);
- the app asks for a static link mode.

A missing `FEATURES` file counts as a library with Tor.

| Target | Library path under `native/` |
|---|---|
| `aarch64-linux-android` | `aarch64-linux-android/liblepic_ffi.so` |
| `armv7-linux-androideabi` | `armv7-linux-androideabi/liblepic_ffi.so` |
| `x86_64-linux-android` | `x86_64-linux-android/liblepic_ffi.so` |
| `aarch64-apple-ios`, `aarch64-apple-ios-sim` | `<triple>/liblepic_ffi.dylib` |
| `x86_64-unknown-linux-gnu` | `x86_64-unknown-linux-gnu/liblepic_ffi.so` |
| `x86_64-pc-windows-msvc` | `x86_64-pc-windows-msvc/lepic_ffi.dll` |

macOS builds get no asset. The Android libraries link against API 24: an app with a lower
`minSdk` fails the hook with `UnsupportedError` ("raise minSdk").

### User defines

An app sets the hook's options in its own `pubspec.yaml`. Dart reads user defines from the
pubspec of the root package only.

```yaml
hooks:
  user_defines:
    lepic:
      tor: true
      native_dir: third_party/lepic-natives
```

| Define | Meaning |
|---|---|
| `native_dir` | directory that holds the `<triple>/` folders; a relative path resolves against the pubspec of the package that defines it; default is `native/` in the `lepic` package |
| `tor` | `true` or `false`; the hook fails unless the library was built with (true) or without (false) Tor; unset accepts either; any other value fails the build |

### Without Tor

A library built with `WFE_TOR=0 tool/lepic.sh build all` leaves out the Tor client. The API is the
same, so one generated binding serves both builds. Calls that need Tor behave as follows:

| Call | Without Tor |
|---|---|
| `startTor`, `refreshTor`, `onionAddress`, `sendTor`, `resendTor` | fail with `WalletErrorKind.unsupported` |
| `torStatus()` | reports `TorStatusKind.off` |
| `validateOnionAddress` | returns `false` for every address |
| `onionRoutes` in `WalletConfig` and `setOnionRoutes` | keep no route |
| `torWanted` | ignored |
| `nodeTip` through a SOCKS route | fails with `unsupported` |

To bundle a library without Tor, build it with `WFE_TOR=0` and set `tor: false` in the user
defines, so a library with Tor cannot be bundled by mistake.

## The runtime

Call `RustLib.init()` once, before any other call. Then create one `LepicRuntime` for the
process. A runtime serves any number of wallets and holds the log stream and the PIN rules.

```dart
await RustLib.init();
final runtime = LepicRuntime(logLevel: LogLevel.info);
```

`LepicRuntime.withPinSettings(logLevel:, pin:)` starts a runtime with PIN rules of the app's
choice ([PIN rules](#pin-rules)).

| Method | Does |
|---|---|
| `logs()` | streams `LogEntry` records at the runtime's level and above; a new call replaces the earlier stream |
| `stopLogs()` | ends the stream |
| `logMessage(level:, tag:, message:)` | writes one line from the app under the target `dart`; `tag` keeps ASCII letters, digits and `_` (32 at most), `message` its first 1,024 bytes |
| `openLogRing(dir:, maxBytes:)` | keeps redacted records in a ring of files in `dir`; `maxBytes` is 4 KiB to 16 MiB; `dir` should hold nothing else |
| `storeMigrationProgress()` | streams `StoreMigrationProgress` while a plain database is copied into an encrypted one |

`RustLib.dispose()` is a static method; the bridge is also disposed when the app stops. Records on
the stream and in the ring are redacted: secrets, slates and amounts are removed, host names and
IPs stay in clear, error reasons are kept in full, and addresses show their first 6 and last 4
characters. Each time the ring opens it writes `log ring opened lepic_version=<version>`. LEPIC's
[logging page](https://github.com/BTLabsUK/lepic/blob/main/docs/logging.md) lists the rules. Never
pass a secret to `logMessage`.

## Configuration

`WalletConfig` carries everything a wallet reads when it is created, restored or opened.

| Field | Type | Meaning |
|---|---|---|
| `dataDir` | `String` | directory that holds the wallet database (`wallet.enc.sqlite3`, or `wallet.sqlite3` for a plain store); it must exist and only this wallet may use it |
| `chain` | `Chain` | the network, such as `Chain.mainnet` |
| `nodeUrl` | `String` | the Epic node's foreign API URL |
| `nodeApiSecret` | `String?` | the node's API secret, when it needs one |
| `epicboxDomain` | `String` | the Epicbox relay's domain; empty turns Epicbox off |
| `epicboxPort` | `int` | the relay's port |
| `onionRoutes` | `List<OnionRoute>` | hosts known to be onion services (256 at most) |
| `tuning` | `NetTuning` | timeouts, retries and limits for the node, relay, HTTP and Tor |
| `offline` | `bool` | an [offline session](#offline-sessions) |
| `torWanted` | `bool` | the app will start Tor this session |
| `hostFeatures` | `int` | feature bits the app claims to other LEPIC wallets; only bits 4 and 5 are kept |
| `profile` | `int` | the app's profile bits, sent to paired contacts in bits 16 to 31 of the pairing features |
| `domain` | `String?` | a domain the wallet claims to its contacts, for a service wallet; `null` for an app wallet |
| `policy` | `HostPolicy` | limits and defaults the app chooses |

An Epicbox relay on a loopback host (`localhost` or `127.x.x.x`) is reached over a plain
websocket. Any other host is reached over TLS. `torWanted` is ignored on iOS and in a build
without Tor.

`NetTuning` holds four groups, `node`, `epicbox`, `http` and `tor`. Every field is required:
LEPIC has no defaults of its own, and a zero or a minimum above its maximum fails the call with
`InvalidArgument`. `test/shipped_tuning.dart` is a complete example.

`HostPolicy` holds the app's limits and defaults. Every field is nullable, and `const
HostPolicy()` leaves all of them to LEPIC, which applies the defaults below.
`await HostPolicy.default_()` returns a policy with those values filled in.

| Field | Default | Range |
|---|---|---|
| `defaultStrategy` | `SelectionStrategy.smallest` | |
| `sendTtlBlocks` | 10,080 | |
| `invoiceTtlBlocks` | 1,440 | |
| `maxChangeOutputs` | 10 | |
| `maxExcludedOutputs` | 500 | |
| `invoiceExpiryDefaultS` | 86,400 | |
| `invoiceExpiryMaxS` | 172,800 | |
| `maxInvoiceTtlLeadBlocks` | 2,880 | 1 to 525,600 |
| `maxOpenReceiptsPerSender` | 10 | |
| `maxOpenReceipts` | 100 | |
| `defaultMinimumConfirmations` | 6 | |
| `contactCheckAnswersPerHour` | 1 | 1 to 24 |
| `contactCheckAnswersPerDay` | 3 | 1 to 24 |
| `contactHoldAttempts` | 3 | 1 to 10 |
| `contactHoldPatienceS` | 180 | 1 to 86,400 |
| `refuseUnsolicitedPayments` | `false` | |
| `refuseUnsolicitedInvoices` | `false` | |
| `listenerHeldRounds` | none | 1 to 64 |
| `listenerChallengeRounds` | 3 | 2 to 10 |
| `quarantineMaxBytes` | none | 1 to 67,108,864 |
| `earlyNoticeMaxCount` | none | 1 to 10,000 |
| `earlyNoticeMaxAgeS` | none | 1 to 2,592,000 |
| `publishPreviousOnion` | `false` | |

`earlyNoticeMaxCount` and `earlyNoticeMaxAgeS` are set together or not at all; one without the
other fails the call with `InvalidArgument`.

`setServers(config:)` moves an open wallet to another node or relay. The new `WalletConfig` must
keep the wallet's `dataDir`, `chain` and `offline` value, and cannot switch Epicbox on or off.

`nodeTip(runtime:, config:, route:)` asks a node for its tip and version without a wallet; the
route says whether the request goes directly or through a SOCKS5 proxy on a loopback address.

`dropNodeConnections()` closes an open wallet's pooled node connections, those its
`nodeTipFor(config:)` keeps included, so the next node call opens a fresh one. Call it when the
network changes or the app returns from the background. It is synchronous, does no I/O and waits
for no call or node switch; calls in flight end on their own connection. A locked wallet fails it
with `Locked`.

`boost(poller:, durationSecs:, intervalSecs:)` runs a poller at most every `intervalSecs` (5 at
least) for `durationSecs` (600 at most) and returns an id; `endBoost(id:)` ends it early. Several
boosts run at the shortest interval. `Poller.relays` is the session's
[delivery loop](#delivery), which follows its boosts by itself. `Poller.node` is the app's node
check and refresh: the boost starts no loop, and the app's loop asks
`pollInterval(poller:, baseSecs:)` before each wait. All three are synchronous.

## Wallet lifecycle

One `EpicWallet` handle is one open wallet. Four static methods produce a handle, and each takes
the runtime, a `WalletConfig` and the wallet's `AppSecretStore`.

| Method | Use |
|---|---|
| `EpicWallet.create` | makes a wallet; with `mnemonic` it restores that phrase |
| `EpicWallet.importWalletSeed` | makes a wallet from the text of an `epic-wallet` `wallet.seed` file and the password that file was written with (4,096 bytes at most) |
| `EpicWallet.open` | opens the wallet in `dataDir` with its password |
| `EpicWallet.openWithPin` | opens a wallet made for a PIN ([PIN wallets](#pin-wallets)) |

### Create and restore

```dart
final wallet = await EpicWallet.create(
  runtime: runtime,
  config: config,
  store: store,
  password: password,
);
wallet.setDelivery(mode: ContactRelayMode.online);
final phrase = await wallet.mnemonic(password: password); // for the backup screen
```

Without `mnemonic`, `create` generates a seed. With `mnemonic` it restores that seed, and the app
then calls `scan` to find the wallet's outputs. `restoreFromHeight` sets the height that restore
scan starts from; it needs `mnemonic`, otherwise the call fails with `InvalidArgument`. Without
it the restore starts at genesis. Pass a height only when the phrase was first used above it:
outputs below the height are not found.

`create` fails with `InvalidArgument`, `WalletAlreadyExists` (the store holds a vault),
`InvalidMnemonic`, `ForeignWallet` (the directory holds another wallet's database), `WalletBusy`
(a wallet on that directory is open) and `SecretStore`.

`validateMnemonic(phrase:)` checks a phrase without a wallet. `walletExists(runtime:, store:)`
tells whether a store holds a vault. `walletFingerprint(mnemonic:, chain:)` and
`wallet.fingerprint()` return a 32-bit identifier of a phrase's wallet, to tell whether the app
already has it. The fingerprint identifies a wallet and does not prove a phrase: another phrase
can have the same value. Keep it out of logs.

### Open

```dart
final wallet = await EpicWallet.open(
  runtime: runtime,
  config: config,
  store: store,
  password: password,
);
wallet.setDelivery(mode: ContactRelayMode.online);
```

`open` fails with `WrongPassword`, `WalletNotFound` (the store holds no vault), `ForeignWallet`,
`WalletBusy`, `DamagedDatabase` and `DamagedKept`. On `DamagedDatabase` LEPIC has just renamed
the database file to `<file>.damaged-<unix seconds>` and kept it; `DamagedKept` means one set
aside earlier is kept and nothing replaced it. Neither makes a new database, and
`WalletError.setAside` names the kept file. Opening again fails again with `DamagedKept`: ask the
user, then call `startOver` (or `startOverWithPin`) and `scan` to the end
([Errors](#wallet-and-password)).

An opened wallet has no [delivery loop](#delivery) until the app calls `setDelivery`. Call
`mailboxSet(shipped:, added:, removed:)` first ([The mailbox list](#the-mailbox-list)).

Every `open` attempt counts as a failure in the store (`lepic.pin-failures`) and may wait; a right
password clears the count ([PIN rules](#pin-rules)). Attempts of one runtime run one at a time.

### Scan, refresh and summary

| Call | Does |
|---|---|
| `scan(startHeight:, deleteUnconfirmed:)` | streams `ScanProgress` until an event with `finished`, which carries the result |
| `cancelScan()` | stops a running scan; the stream ends with `Cancelled` |
| `refresh()` | streams `RefreshProgress`: an event at 0 percent, then one at 100 with the `summary` |
| `summary(refresh:)` | returns the `WalletSummary`; without `refresh` it answers from the store |
| `restoreScanRequired()` | whether the wallet was rebuilt from its seed and no restore scan has completed |
| `transactions()`, `transaction(txId:)` | transaction records |
| `outputs()` | every output of the default account, spent ones included |
| `minimumConfirmations()`, `setMinimumConfirmations(count:)` | the confirmations an output needs to count as spendable; 6 until changed |
| `pushPropagation()`, `setPushPropagation(propagation:)` | how the wallet pushes its transactions to its node, a `Propagation` (`stem` or `fluff`); `stem` on every open, never stored (see [Push propagation](#push-propagation)) |

A scan stores every page of outputs as it goes, so a cancelled or failed scan leaves the wallet
consistent. The next scan with the same arguments resumes after the last stored page.

While `restoreScanRequired()` is true the wallet refuses new outputs: receiving, the change of a
send and invoices fail with `RestoreScanRequired`. A `scan` without `startHeight` starts where the
restore scan starts and ends the restore when it completes. A scan from a higher `startHeight`
leaves the restore pending.

`deleteUnconfirmed: true` also runs the repair of `epic-wallet scan --delete_unconfirmed`. It needs
`startHeight: null`, starts at the beginning of the chain, unlocks outputs locked by transactions
in progress that are unspent on chain, deletes outputs that are not on chain yet and cancels their
transactions, including sends waiting for an answer. A posted send the pool no longer holds is
spent back (`spendingBack`) as `recoverTransaction` does, which costs a fee. A payment already
signed and on its way may then fail.

A scan from the beginning of the chain, with or without `deleteUnconfirmed`, puts a `ScanReport`
in `result.report` of its last event. `onChain` is the value of the default account's unspent and
locked outputs, what a fresh restore would find. `decided` is false when the node was behind or a
payment's lookup failed; `conflicts` may then hold payments a later refresh settles. `conflicts`
lists the payments still open after the chain's decision, in id order, as `ScanConflict`: `txId`,
`status`, `change`, `locked` and an `action` (`ConflictAction`): `listed` (no
`deleteUnconfirmed`), `cancelled` (`cancelled` is a `CancelOutcome`), `confirmed`, `spendingBack`
(`recovery` says where the spend back stands) or `kept` (`kept` is a `ScanKeptReason`, such as
`inPool`, `poolUnread`, `nodeUnread` or `recoveryOpen`). `WalletSummary.skippedPayments` counts the
payments a refresh left as they were because a node lookup for them failed; above zero the refresh
was partial and a later one decides them.

### Lock and delete

`wallet.lock()` stops the listener and any scan, wipes the root key and ends running calls with
`Cancelled`. It ends the delivery loop and the push sessions and forgets the delivery mode. Every
later call on the handle fails with `Locked`. To unlock, open the wallet again on a new handle and
call `setDelivery` on it. A call that failed with `Cancelled` at a lock may still have stored its
effect: after a lock, read the transactions again instead of taking the failure as the outcome. A
send stored as sent goes out again with its resend call, and one finalized is posted again with
`repostTransaction`, which fails with `PaymentExpired` once the chain tip reaches the send's cutoff
(see `paymentExpired` in the error table).

`deleteWallet(runtime:, config:, store:)` deletes the database in `dataDir`, the vault in the
store, the PIN key and the failure count. It takes no password or PIN, so the app asks the user to
confirm first. It fails with `WalletBusy` while a wallet on that directory is open. Only the
recovery phrase brings the wallet back.

`resetPassword(runtime:, config:, store:, mnemonic:, newPassword:)` writes a new vault for a user
who forgot the password and keeps the database, its history and its outputs, so no scan follows.
Call it with the wallet closed. It proves the phrase against the database, not by fingerprint, and
fails with `InvalidMnemonic`, `PhraseMismatch` (the database belongs to another seed),
`ForeignWallet` (another chain), `WalletNotFound`, `WalletBusy` and `DamagedDatabase`. It removes
the PIN key and failure count, so a PIN wallet opens with `newPassword` afterwards.

### Encrypted database

The database is encrypted at rest. `storeAtRest()` returns a `StoreAtRest` with a `state`
(`encrypted`, `migratedNow` or `fellBackToPlain`), a `reason` and `rollbackSetAside`.
`retirePlainStore(olderThanDays:)` deletes the plain copies a migration leaves in `dataDir`,
`wallet.sqlite3.pre-encryption` and older `wallet.sqlite3.after-rollback-<unix>` files, and
returns a `RetiredPlainStore` with `deleted` and `kept`. It deletes nothing while the session runs
on the plain database. `runtime.storeMigrationProgress()` streams `StoreMigrationProgress` (a
`stage` of `copying`, `checking` or `finished`, with `done` and `total`) while a plain database is
copied.

### Other wallet data

| Call | Returns |
|---|---|
| `epicboxAddress()` | `<key>@<domain>[:port]`; fails with `Unsupported` when the configuration names no relay |
| `onionAddress()` | the wallet's `<56 characters>.onion` address |
| `epic1Address()` | the wallet's epic1 address as an `Epic1Link` ([epic1 links](#epic1-links)) |
| `sealAppData(payload:)`, `openAppData(file:)` | encrypt and decrypt an app file as a `WFEH` version 1 file, 32 MiB at most; only this wallet or one restored from the same phrase opens it |
| `nodeTip` and `nodeTipFor(config:)` | the tip and version of a node |

## Secret store, password and PIN

LEPIC keeps no secret on disk in the clear. The app gives each wallet a `SecretStore` over the
platform's secure storage, such as `flutter_secure_storage`:

```dart
abstract interface class SecretStore {
  Future<String?> read(String key);
  Future<void> write(String key, String value);
  Future<void> delete(String key);
}
```

`lepicSecretStore(store)` wraps it into the `AppSecretStore` every wallet call takes. An exception
in the app's store becomes a failed reply, and the LEPIC call fails with
`WalletErrorKind.secretStore`. Use one store per wallet: the keys have fixed names, and `write`
must have stored the value durably when it completes.

| Key | Holds |
|---|---|
| `lepic.vault` | the wallet's seed, encrypted under the password |
| `lepic.vault-next` | a replacement vault while a password change is under way |
| `lepic.pin-key` | the random key a sealed PIN password is bound to |
| `lepic.pin-key-pending` | the new PIN key while a PIN change awaits confirmation |
| `lepic.pin-failures` | the count of failed password or PIN attempts |

### Password wallets

`create`, `open`, `mnemonic(password:)` and `changePassword(currentPassword:, newPassword:)` take
the password as text. The vault is encrypted with Argon2id under a fresh salt. LEPIC sets no
minimum length for a password; the app does. `checkPassword(password:)` returns whether a password
opens the vault, for an action that asks again. A wrong password gives `false`, and the attempt is
counted like an `open`.

`changePassword` writes the new vault as `lepic.vault-next`, reads it back, then replaces
`lepic.vault`. If the app stops part way, the old or the new password opens the wallet and the
next `open` settles it. It fails with `Unsupported` for a PIN wallet.

### PIN wallets

A PIN wallet gives the app a short secret to ask for and keeps the wallet password inside LEPIC.
`createWithPin` generates the password, seals it under the PIN and returns a `PinWallet` with the
open `wallet` and the `sealedPassword` text. The sealed text is bound to the random key LEPIC
writes into the store as `lepic.pin-key`, so it opens only together with that store.

```dart
final created = await EpicWallet.createWithPin(
  runtime: runtime,
  config: config,
  store: store,
  pin: pin,
);
await appStorage.write('sealed', created.sealedPassword); // before anything else
created.wallet.setDelivery(mode: ContactRelayMode.online);
final phrase = await created.wallet.mnemonicWithPin(
  pin: pin,
  sealedPassword: created.sealedPassword,
);
```

The app stores `sealedPassword` before it shows the phrase or receives funds. If the app stops
before it stored the text, the wallet cannot be opened by PIN: delete it with `deleteWallet` and
restore it from the phrase.

| Call | Does |
|---|---|
| `EpicWallet.createWithPin` | as `create`, with a generated and sealed password; also takes `mnemonic` and `restoreFromHeight` |
| `EpicWallet.importWalletSeedWithPin` | as `importWalletSeed`, with a generated and sealed password |
| `EpicWallet.openWithPin(pin:, sealedPassword:)` | opens the wallet; a wrong PIN gives `WrongPassword`, damaged text `InvalidArgument`, a store without the PIN key `SecretStore` |
| `wallet.mnemonicWithPin(pin:, sealedPassword:)` | returns the recovery phrase |
| `wallet.checkPin(pin:, sealedPassword:)` | returns nothing when the PIN is right and throws `WrongPassword` otherwise |
| `wallet.changePin(sealedPassword:, oldPin:, newPin:)` | returns the new sealed text; the change stays pending |
| `wallet.confirmPinChange(sealedPassword:)` | makes the change final once the app stored the new text |

`changePin` keeps the new key as `lepic.pin-key-pending` next to `lepic.pin-key`. Until
`confirmPinChange`, the old PIN with the old text and the new PIN with the new text both open the
wallet. Store the new text first, then confirm. If the app stops before it stored the text, the
old pair still opens.

### PIN rules

`PinSettings` holds the rules of a runtime. Create the runtime with
`LepicRuntime.withPinSettings(logLevel:, pin:)` to change them; `LepicRuntime(logLevel:)` uses
`await PinSettings.default_()`.

| Field | Default | Meaning |
|---|---|---|
| `minLen` | 6 | shortest PIN `createWithPin` and `changePin` accept (`InvalidArgument` otherwise) |
| `freeFailures` | 3 | failed attempts that never wait |
| `firstDelayS` | 30 | wait before an attempt after the free failures |
| `maxDelayS` | 3,600 | the wait doubles after each further failure up to this |

Every attempt to open, check or change by password or PIN is counted in the store as
`lepic.pin-failures` until a right one clears the count. The count lives in the store, so
restarting the app does not reset it.

## Events

`wallet.events()` streams `WalletEvent` records until the wallet is dropped. Each has a `kind`
(`WalletEventKind`) and the fields that kind sets, such as `txId`, `slateId`, `amount`,
`contactId`. Subscribe once, right after opening.

| Kind | Meaning |
|---|---|
| `session` | the session state changed (`session`) |
| `balance` | the balance of an account after a refresh |
| `transaction` | a transaction moved from `from` to `to` |
| `sync_` | scan progress (`height`, `targetHeight`) |
| `transport` | a transport's connection changed (`transportState`, which is `paused` during a [network pause](#background-and-network-changes)) |
| `missed` | the stream fell behind and `missed` events were dropped; refresh to catch up |
| `selfSend` | a split or consolidation was stored and finalized |
| `invoiceFromContact` | an invoice waits to be paid or declined |
| `invoiceFinalized`, `invoicePosted`, `invoiceExpired`, `invoiceDeclined`, `invoiceWithdrawn` | the course of an invoice ([Invoices](#invoices)) |
| `withdrawalFromContact`, `sealedReceived` | a contact's payment arrived and was received |
| `contactPaymentFinalized`, `paymentDeclined`, `paymentCancelled`, `notPosted` | the course of a payment this wallet sent |
| `paymentRefused` | a new payment nobody asked for was refused at an open receipt cap ([Receiving](#receiving)) |
| `receiveSuperseded`, `paymentPosted` | news about a payment this wallet received |
| `pairingReplied`, `pairingConfirmed`, `pairingFailed` | pairing steps ([Contacts and pairing](#contacts-and-pairing)) |
| `contactUpdated`, `contactKeysRestored`, `contactKeysChanged`, `contactRelayMoveRequested`, `contactUnpaired`, `contactPayload`, `contactPayloadsParked` | changes to a contact |
| `homeRelayUnreachable`, `outboxDelivered`, `outboxStuck` | delivery to contact mailboxes |
| `deliveryChanged` | the post of a payment's slate changed ([Transaction details](#transaction-details)) |
| `inPersonAnswer` | an answer to an in-person code was taken |
| `unknownSlate`, `unknownSlateRefused`, `sealedUnopenable` | advisory events |

The doc comment of each kind in `lib/src/rust/api/types.dart` lists the fields it sets.

`unknownSlate` is an answer kept on the mailbox for up to a day for another install of this wallet;
`unknownSlateRefused` is one removed because too many others wait: the sender must send it again.

Advisory events (`unknownSlate`, `unknownSlateRefused`, `sealedUnopenable`) report messages that nothing has verified:
anyone who knows the wallet's address can cause them. Show them as information and never act on
them or show their sender as trusted.

## Sending and receiving

Amounts are `BigInt` base units. A send takes `minimumConfirmations`: pass the value of
`wallet.minimumConfirmations()` so the send spends what the balance calls spendable.

### Choosing inputs and change

`SendOptions` chooses a send's inputs and change. A call given `null` uses `Smallest` with one
change output.

| Field | Meaning |
|---|---|
| `strategy` | `SelectionStrategy.smallest`: the fewest of the smallest outputs that cover amount and fee. `all`: every spendable output, up to 500 |
| `changeOutputs` | 1 to 10 outputs for the change, equal parts with the remainder on the last; each adds to the fee |
| `excludeOutputs` | up to 500 output commitments (66 hex characters) the send must not take; unknown ones are ignored |
| `slateId` | the UUID the payment is made under, best a random one; `null` draws one |
| `maxFee` | the highest fee the payment may charge, in base units; `null` sets no limit |

Draw one `slateId` when the user approves a payment and pass it on every try of that payment. The
wallet makes one payment under an id: a second call fails with `SlateIdTaken`, whose `txId` names
the first payment, and stores nothing. Read the state of that payment and show it. When it was
cancelled, a new approval needs a new `slateId`. When `txId` is null, the id belongs to an incoming
transaction or a declined send: this call paid nothing, and a new approval needs a new `slateId`.
An answer to an invoice or a payment request goes under the id its issuer chose, so `slateId` is
ignored there and a second payment is refused in any case.

Pass the `fee` the user approved as `maxFee`. When the coins changed since the estimate and the
payment needs more, it fails with `FeeAboveMaximum` before anything is stored; `neededFee` holds
the fee to show for a new approval. Every call that takes `SendOptions` honours both fields.

`estimateFee(amount:, minimumConfirmations:, options:)` returns a `FeeEstimate` (`fee`,
`inputCount`, `change`, `locked`, `changeOutputs`, `slateBytes`, `slateLimit`) and locks nothing. A
send at the same chain tip, with the same options and no output changed in between, charges that
fee. With Epicbox on, `slateBytes` predicts the size of the receiver's answer on the relay and
`slateLimit` gives the most the relay takes in one post; both are null without Epicbox. Over the
limit the estimate still answers, so the app can warn, and the send fails with `SlateTooLarge`.
`SentTx` carries the same two fields for the send that went out. `estimateMax` returns
the largest amount a send can pay; use it with `SelectionStrategy.all` to send everything.
`estimateSendToSelf` does the same for [`sendToSelf`](#splitting-and-merging-outputs).

### Methods

| Method | Call | The other wallet's answer |
|---|---|---|
| Epicbox | `sendEpicbox(amount:, minimumConfirmations:, address:, message:, options:)` | the listener or `drainEpicbox` finalizes and posts it |
| HTTP | `sendHttp(..., url:, allowPlainHttp:)` | `sendHttp` waits for it, finalizes and posts |
| Tor | `sendTor(..., onion:)` | `sendTor` waits for it, finalizes and posts |
| Slate text | `createSendSlate` then `finalizeAndPost` | the app carries the slate and the answer |
| Slate file | `sendFile(..., path:)` then `finalizeFile` | the app carries the file and the answer |
| In person | [`inPersonSend`](#qr-codes-and-in-person-transfers) | the app carries the code and the answer |
| Contact | [`contactSend`](#contacts-and-pairing) | through the contact's mailbox |

`address` of `sendEpicbox` is `<key>@<relay>[:port]`. An address that
`validateEpicboxAddress(address:, chain:)` refuses, such as a key without `@<relay>`, fails with
`InvalidArgument` and stores nothing.
`message` goes to the recipient signed with the slate and is cut to its first 256 bytes.

```dart
final sent = await wallet.sendEpicbox(
  amount: BigInt.from(1500000000),
  minimumConfirmations: await wallet.minimumConfirmations(),
  address: 'es1qexample...@relay.example.org',
);
// sent.txId, sent.slateId, sent.fee; sent.format is SlateWire.legacy
```

A send is stored and its inputs are locked before it goes out. When delivery fails, the send stays
stored as sent:

| Failure | Deliver again with |
|---|---|
| `sendEpicbox` fails with `TransportFailed`, or `TransactionDetails.undelivered` is set | `resendEpicbox(txId:)` |
| `sendHttp` or `sendTor` fails with `TransportFailed` | `resendHttp(txId:, url:, allowPlainHttp:)` or `resendTor(txId:, onion:)`, to any address |
| the answer was received but the node refused the transaction or did not answer (`NotPosted`, or `posted` false) | `repostTransaction(txId:)` |
| the send should not go ahead | `cancelTransaction(txId:)` |

`cancelTransaction` returns a `CancelOutcome`: `cancelled` (its inputs are spendable again),
`alreadyCancelled` (nothing changed) or `spentElsewhere` (another wallet on the phrase spent an
input, so the send can never be mined: it is closed as cancelled and that input stays spent). It
fails with `OnChain` or `InPool` when the node holds the finalized transaction, with
`NeedsSpendBack` when the chain may still mine the payment (call `recoverTransaction`), and with
`PoolUnread` when the node did not answer the pool read (nothing changed; try again). The chain
may still mine a send that was pushed to the node (posted, or finalized with a push the node took
or did not answer), a finalized send that `finishedPayment` gave out, and the payment of an
invoice this wallet signed (state sent, its signed answer stored): the issuer may still post it.
An invoice this wallet issued and a payment it has not signed cancel plainly.

`TransactionDetails.needsSpendBack` is true when a cancel would fail with `NeedsSpendBack`: a posted
send, a finalized send whose push the node did not refuse or that `finishedPayment` gave out, the
payment of an invoice this wallet signed, and both entries of a send to the wallet itself. Only
`recoverTransaction` ends it; it costs a fee, so say so before the user taps Cancel. `recoverable`
says whether `recoverTransaction` takes it now: its inputs are all held for it and pay the fee, and no recovery of it is open, or the open
one is `uncertain`, which the call pushes again. For a send to the wallet itself either entry may be
given; the outgoing one is spent back. A send another wallet on the phrase killed has
`cancelledReason` `spentElsewhere`.

With Epicbox 3.1.0 a wallet can also tell the relay to cancel a transaction: the relay
refuses further slates of it and tells the other wallet, which may keep it. `TransactionDetails.relayCancellable` is true when the transaction has a relay
transaction id and is not finalized or posted. `relayCancelTransaction(txId:)` asks the relay and
returns a `RelayCancelOutcome`: `cancelled`, `notFoundOrNotParticipant` (the relay does not say
which), `noRelayId`, or `unsupported` (a relay before 3.1.0). It does not cancel locally: call
`cancelTransaction` after it. A relay that cannot be reached throws; the local cancel can still
go ahead.

A cancellation the relay reports for the other wallet changes nothing here: LEPIC logs it and
raises no event. Only the other wallet's own notice or the chain moves a transaction.

When the receiver of a send declines it unanswered with a notice (a paired contact, or the payee of
an epic1 payment), the send never happened: LEPIC erases it with its change and unlocks its inputs,
and raises `paymentDeclined` once with its `txId` and `slateId`. That `txId` no longer names a
stored transaction, so drop the send from the list. `WalletEvent.declinedNote` is the words the
receiver gave with its decline (a shop's payment check, for example "Order 1042 is 1.0 EPIC"), or
null when it gave none. The event is the only place the note of an erased send arrives, so show it
with the notice of the decline, as the receiver's own text. `receiverDeclinedAtMs` is set only on a
send kept as declined: one stored with its decline, or one a decline could not erase (a send to the
wallet itself, or one an open recovery holds); show such a send as declined by the receiver.
`receiverDeclinedNote` is the words the receiver gave with its decline, or null when it gave none;
show it as the receiver's own text, never as markup or a link. A sender's `posted` or `cancelled`
notice sets `senderReportedPostedAtMs` or `senderReportedCancelledAtMs` and raises its event; the
payment itself stays as it is. App payloads (`contactPostPayload`) use the same path: they raise no
`deliveryChanged` and `contactOutbox` does not list them.

`recoverTransaction(txId:)` gives up a send the network may never mine, once
`TransactionDetails.recoverable` says it can: it pushes a send to this wallet that spends the send's
own inputs, so the coins come back and the send can never be mined. It returns a `RecoverResult`
with an `outcome` and the send's `transaction`: `recovering` (the details carry the `recovery`; the
send is `cancelled` once it is done) or `spentElsewhere` (another wallet spent an input, nothing is
left to recover, and the send was closed as cancelled). It fails with `InPool` or `OnChain` when the
node holds the send, `RecoveryOpen` while an earlier recovery of it is confirming, and
`NotRecoverable` for a send it cannot recover. No refresh pushes a recovery again: for one whose
push went unanswered or that the node no longer holds, call it again and it pushes that same
recovery. It takes no `maxFee`: the fee is set by the number of inputs, 0.004 EPIC for one, 0.003
for two, 0.002 for three and 0.001 for four or more, so tell the user before the call. Inputs worth
less than the fee cannot be recovered. Once a recovery of a payment is stored, even one that failed,
the wallet no longer offers the payment: a resend of it is refused and its outbox posts end.

### Push propagation

`wallet.setPushPropagation(propagation: Propagation.fluff)` sets how the wallet pushes
transactions to its node: `Propagation.stem` sends one through a few peers before it spreads, which
hides where it came from; `Propagation.fluff` sends it to all peers at once. `wallet.pushPropagation()`
reads the value. Both are synchronous. A wallet is on `stem` when it opens and LEPIC stores
nothing, so the app calls `setPushPropagation` after each open, and again when the user changes the
setting. A push under way keeps the value it started with.

The value applies to every push the wallet makes: `finalizeAndPost`, `finalizeFile`,
`sealedFinalize`, `inPersonFinalize`, the finalize of an HTTP or Tor payee's direct answer,
`repostTransaction`, `sendToSelf`, `recoverTransaction`, and the pushes the wallet makes on its own
(the finalize of a payment or answer as it arrives, a spend back). The explicit pushes follow the
wallet's value too, so a host that wants fluff sets it.

### Transaction details

`TransactionDetails.receivedAtEpic1` is `true` for a payment received at the account's epic1
address: a link's payment or an epic1 file opened here. Its `transport` is the same as for any
other receive, so this is the field that tells it apart.

`TransactionDetails.delivery` (`DeliveryView`) is set once the wallet posted the payment's slate to
a route of an epic1 link or to a contact's mailbox, and for a payment received over stock Epicbox
once its reply was given up (`failed`) or a repeated request was answered after that (`sent`). Its `state` is `queued`, `sent`, `uncertain`
(the post went unanswered and may have arrived; an outgoing payment is posted again only by a call)
or `failed` (no route took it, or its time or cutoff ran out); `updatedAtMs` and `error` go with it.
Each change raises one `deliveryChanged` event with `slateId`, `relay` and `deliveryState`.

A send over stock Epicbox that is still unanswered a day after it was made is marked once by a
refresh: `TransactionDetails.unansweredAtMs` gives when, `delivery` reads `uncertain` from that
time with no `error`, and one `deliveryChanged` event with `deliveryState` `uncertain` and the
receiver's address as `relay` is raised. Nothing is posted again. Such a receiver may be offline
or at its open receipt caps and cannot say so: show the send as not answered, and offer
`cancelTransaction` or waiting. A later answer still finalizes it. `unansweredAtMs` is null for
every other transaction and once the send leaves `sent`.

`TransactionDetails.post` (`NodePostView`) holds the wallet's pushes of the finalized transaction
to the node, and is null until the first push: `attempts`, `lastOutcome` (`accepted`, `refused`
or `unreachable`), `lastError`, `lastAttemptAtMs` and `acceptedOnce`. `answer`
(`NodePostAnswer`) classes the node's latest answer: `accepted` (a pool that held the transaction
already counts), `alreadyOnChain`, `spentInputs`, `overCapacity`, `chainUnread`, `refused`,
`unreachable`, or `dropped`: the node took the transaction and no longer holds it. No refresh
pushes a transaction again: offer `repostTransaction` for one that is `Finalized`, or `Posted` and
`dropped`.

For an `Expired` transaction, `expiredReason` says why the wallet ended it:

| `ExpiredReason` | Meaning |
|---|---|
| `rejectedByNode` | only on a record already stored as expired: a send that ended after the node's pool refused its every push; its inputs are spendable again, and it becomes `Confirmed` if another node mines it. A signed send does not end at its cutoff: it keeps its inputs until it is mined, recovered, or cancelled where the wallet allows it |
| `noAnswer` | the answer to a payment or invoice this wallet started never came before its cutoff; no kernel of it can be mined |
| `notMined` | a payment received, an invoice this wallet issued or a payment this wallet signed was answered but not mined before its cutoff; its kernel may still be mined. A payment this wallet signed ends here only in a record an earlier version stored as expired |
| `orphaned` | a block reward whose block a reorganisation replaced after it was confirmed; its output counts in no balance, and it becomes `Confirmed` again if the chain returns to that block |
| `inputsReorged` | a send whose inputs a reorganisation took, still gone 60 blocks after the wallet first saw them gone; its coins went back to the transactions that made them and count as unconfirmed until those are mined again |

For an open transaction, `chainReplaced` says how a reorganisation touched it; it is null for an
ended one and when the wallet saw no replaced block. The wallet waits in each case:

| `ChainReplaced` | Meaning |
|---|---|
| `inputsReplaced` | a send whose inputs a reorganisation took; it can go through once the transaction that made them is mined again, by `repostTransaction` when the node no longer holds it, and ends `Expired` with `inputsReorged` after 60 blocks |
| `reopened` | a transaction that was `Confirmed` until its block was replaced; it confirms again when a block of the new chain includes it, and a receive's amount is pending until then |
| `recent` | an incoming payment still open while the wallet saw a block replaced in the last 60 blocks; it may take a few blocks more |

`post.lastError`, `delivery.error`, `recovery.error` and the `relay` of a `deliveryChanged` event
carry a node's or a relay's text. LEPIC escapes its control characters and the characters that
reorder or hide text, and cuts it to 256 characters.

### HTTP

`sendHttp` posts to `http(s)://host[:port][/path]`. A missing port is 3415 for `http` and 443 for
`https`. Plain `http` to any host but this device needs `allowPlainHttp: true`; set it only after
the user agreed that the slate travels unencrypted, or the call fails with `PlainHttpNotAllowed`.
Over Tor, see [Listeners and Tor](#listeners-and-tor).

`HttpSentTx` has `posted` (false when the node refused the transaction or did not answer) and `format`.

### Receiving

`receiveSlate(slateJson:)` and `receiveFile(path:)` sign an incoming send and return the answer for
the sender in `ReceivedSlate.json`. `receiveFile` also writes it to `<path>.response`. The same
slate again returns the stored answer with `repeated` set and the first call's `txId`; show it as
already answered, not as a second payment. A wallet whose restore scan is pending refuses with
`RestoreScanRequired`.

Payments over Epicbox, HTTP and Tor arrive through the [listeners](#listeners-and-tor) or
`drainEpicbox()`, which connects once, handles every pending message and disconnects. It returns an
`InboxReport` with counts of what was received, finalized, repeated, rejected, held on the relay,
noticed, dropped and buffered.

A new payment nobody asked for is refused while the wallet holds too many open receipts: 10 from
one sender's key or 100 in all by default. Nothing is signed or stored, and the wallet raises
`paymentRefused` with `slateId`, `transport`, `receiptCap` (`perSender` or `total`) and, when the
transport names the sender's key, `sender`. It is advisory and comes once per refused delivery, so
a relay that offers the same payment again raises it again. The count drops as open receipts
confirm or end. An HTTP or Tor sender is told to retry later; a stock Epicbox sender is not told
and its send waits unanswered.

`drainEpicboxListings(listings:)` drains up to 16 name-service listings (`ListingRef`) one after
the other on one relay connection where it can, and returns one result per listing in the
order given, as a `ListingDrain`: its `report`, or its `error` when that listing failed. A listing
that ends quiet hands its connection to the next; after a kept message or a failed connection the
rest continue on a new one. Listings the call's deadline cut off fail with a timeout. The call
itself fails, before any relay is contacted, for more than 16 listings or a bad `serviceKey`.

A listener moves to a fresh socket when its relay sent no challenge for
`listenerChallengeRounds` of its challenge intervals, which it learns from the relay; the log line
is `epicbox listener found no challenges, reconnecting`.

### Finishing a send

`finalizeAndPost(slateJson:)` takes the recipient's answer to a send, or the payer's answer to an
invoice this wallet issued, and posts the transaction. Finalizing the same answer again returns the
stored result and posts nothing. `FinalizedTx.posted` is false in an
[offline session](#offline-sessions), where nothing goes to the node, and when a repeated finalize
finds that the first post failed or that the node dropped the transaction: offer
`repostTransaction`. It takes the transaction until the chain tip reaches
`TransactionDetails.postCutoffHeight`, which is null when no limit applies.

### Splitting and merging outputs

`sendToSelf(request:, minimumConfirmations:)` spends outputs into outputs of the same wallet as a
normal network transaction, never through the Epicbox address. `SelfSendRequest` combines `inputs`
(`SelfInputs.all`, `smallest`, `named`) with `outputs` (`SelfOutputs.count` or `amounts`), 1 to 10
outputs in all. A split into `n` is `all` with `count` `n`; a merge is `all` with `count` 1. It
appears as two transactions over transport `self`. `SelfSentTx` holds both transaction ids.
`slateId` and `maxFee` work as in [`SendOptions`](#choosing-inputs-and-change).

### Inspecting slates

`inspectSlate(json:, chain:)` describes a V2 or V3 slate's text (`SlateInfo`) without a wallet, as
`receiveSlate` and `finalizeAndPost` read it, and does not check signatures. Route a slate by its
`stage`: an S1 to `receiveSlate`, an I1 to `payInvoiceSlate` once the user approved it, an S2 or I2
to `finalizeAndPost`. `finishedPayment`
returns the final slate of a finalized, posted or confirmed transaction as legacy V3 JSON, which
`epic-wallet post -i` reads, to post from another device; a finalized send counts as given out from
then on ([Offline sessions](#offline-sessions)). `encodeUrSlate` and `decodeUrSlate`
convert a slate to and from the parts of an animated QR code
([QR codes](#qr-codes-and-in-person-transfers)).

## Listeners and Tor

A wallet receives only while a listener runs. The app starts the ones it wants after opening the
wallet and keeps their streams subscribed.

| Listener | Start | Receives | Stream |
|---|---|---|---|
| Epicbox | `startListener()` | payments and answers through the configured relay | `ListenerEvent` |
| HTTP | `startHttpListener(exposure:, port:, coinbase:)` | payments at `http://<host>:<port>` | `HttpListenerEvent` |
| Tor | `startTor(torBinary:, libDir:, publishOnion:)` | payments at the wallet's onion | `TorEvent` |

Each wallet runs at most one of each; a second call returns a stream that ends at once. On a locked
wallet the stream ends with `Locked` as its error.

### Epicbox listener

`startListener()` subscribes at the relay named in the `WalletConfig`, answers payments, and
finalizes and posts answers to this wallet's sends. Its last event is `Stopped`. A relay that
cannot be reached gives `Disconnected` events with `reason` and `retryInMs`, and the listener
retries with backoff. Without a relay in the configuration the stream fails with `Unsupported`.
`stopListener()` ends it; `listenerRunning()` tells whether it runs.

| `ListenerEventKind` | Meaning |
|---|---|
| `connected`, `disconnected` | the relay connection |
| `paused` | the network is paused ([Background and network changes](#background-and-network-changes)); no `disconnected` comes with it |
| `received`, `repeated` | a payment was signed and answered, or came again and was answered with the stored reply |
| `finalized` | an answer to one of this wallet's sends was finalized and stored; the node may not have taken it |
| `error`, `stopped` | the listener failed (`stopped` follows) or ended |

### Push sessions

A relay that offers mux/1 can push mail over one shared socket instead of one socket per
mailbox. The [delivery loop](#delivery) reads the contact mailboxes through such sessions, and so
does a listener started with `startListenerVia(via:)`. A relay that does not offer mux/1 keeps the
socket behaviour above, and its session shows `notOffered`.

`startListenerVia(via:)` is `startListener()` reading through a session. It has the same stream,
events and one-listener rule. While Tor is off, the delivery loop joins the listener's
`ListenVia.group`, so both read from one session per relay.

| `ListenVia` field | Meaning |
|---|---|
| `group` | the session's name, 1 to 64 bytes without control characters |
| `waitingEveryS` | seconds between the session's asks whether mail waits, 1 to 86400; `null` never asks |

A bad `ListenVia` fails with `InvalidArgument`.

A mailbox the relay reports as replaced (another connection took it over) stays detached: the
session does not attach it again by itself. It is attached again when the owner's claim no longer
holds it and a later claim names it. A session that never attached ends as `notOffered` when the
relay answers its greeting with an error, or when three greetings in a row get no answer; one that
attached before keeps retrying.

A relay switch moves the sessions to the new relay; the sessions on the old one end. `lock()` ends
all sessions.

`epicboxSessions()` (synchronous) lists the sessions of the relay in use as `EpicboxSessionView`:
`relay` (`domain:port`), `group`, `state` and the counters `socketsOpened`, `attaches`,
`resumes`, `mails`, `duplicates` and `stallReconnects`. It is empty without a relay.
`watchEpicboxSessions()` streams `EpicboxSessionEvent`; it follows a relay switch and ends when
the wallet is dropped, or with `Unsupported` when no relay is configured, also after a relay
switch to a wallet without a relay.

| `EpicboxSessionState` | Meaning |
|---|---|
| `connecting`, `attached` | the session is dialing, or reads mail |
| `reconnecting` | the connection dropped; the session retries with backoff |
| `paused` | the network is paused; the session and its mailboxes stay |
| `notOffered` | the relay does not offer mux/1; nothing was started |
| `stopped` | the session ended |

| `EpicboxSessionEventKind` | Meaning |
|---|---|
| `state` | the session is in `state`: the first event of a session, then one per change |
| `mailQueued` | the relay pushed mail for the delivery loop or the listener; `state` is `null` |
| `noneReachable` | no mailbox of the list can be reached; told once until one comes back; `relay` is empty |
| `mailboxBack` | a socket of `relay` attached after no mailbox could be reached |

### Background and network changes

Three synchronous calls control the relay sockets:

| Call | Use |
|---|---|
| `pauseNetwork()` | when the app goes to the background and nothing waits on the relay |
| `resumeNetwork()` | when the app comes back |
| `reconnectNetwork()` | after a change of network, where the system may have cut a socket without a sign of it |

`pauseNetwork()` closes every relay socket of the wallet and keeps them closed until
`resumeNetwork()`: the mailbox sessions of payments and contacts, and the listener's. The
sessions, their mailboxes and the listener's subscription stay. The listener reports `paused`
(`ListenerEventKind`, `TransportState`, and `EpicboxSessionState` for the sessions) and no
`disconnected`. The [delivery loop](#delivery) does nothing while paused.

`resumeNetwork()` connects every socket at once, with no wait from earlier failures. The listener
reports `connected`, and the delivery loop runs one tick.

`reconnectNetwork()` closes every relay socket and dials it again at once. Mail is not lost: the
mailboxes hold it for the next socket.

Node connections and Tor are not paused, and a send still posts. Pausing when already paused,
resuming when not paused, and `reconnectNetwork()` while paused do nothing. All three do nothing
on a locked wallet, and `lock()` ends a pause.

### HTTP listener

`startHttpListener` serves the foreign API on `port`; `epic-wallet` listens on 3415. Port 0 lets the
system pick one, which `Started` and `httpListenerStatus()` report.

| `HttpExposure` | Reachable from |
|---|---|
| `localOnly` | this device, on `127.0.0.1` |
| `internet` | every network interface, on `0.0.0.0`; anyone who can reach the port can send the wallet payments |

`HttpCoinbase` (`off`, `localOnly`, `remote`) sets who the listener builds block rewards for, so a
mining node pays them to the wallet ([LEPIC HTTP page](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/http.md)).
The first event is `started`, `portInUse` or `bindFailed`. Events carry `txId`, `amount` and
`repeated` for `received`, and a `refusal` (`rejected` for good, `unavailable` for now) for
`refused`. They carry nothing about the sender. `stopHttpListener()` ends it.

### Tor

`startTor` starts the Tor binary at `torBinary` and, with `publishOnion`, publishes the wallet's
onion service behind a listener of its own. The onion is the same on every start. Tor keeps its
files in `tor` inside the data directory. A library built without Tor is described in
[Without Tor](#without-tor). iOS starts nothing: the stream gets `failed` with `missing`, then
`stopped`.

```dart
wallet.expectTor(); // before startListener, so the relay waits for tor
wallet.startTor(torBinary: torPath, libDir: torLibDir, publishOnion: true).listen((e) {
  if (e.kind == TorEventKind.ready) showOnion(e.onion!);
});
```

| `TorEventKind` | Meaning |
|---|---|
| `starting` | connecting to the Tor network; `progress` 0 to 100 |
| `bootstrapped` | connected; sends to onions work; `socksPort` is the proxy on `127.0.0.1` |
| `publishing`, `ready` | the onion is being published; other wallets reach this one at `onion` |
| `failed` | `failure` says why (`TorFailureKind`) |
| `sending` | a send or resend over Tor is reaching the other wallet |
| `received`, `refused` | a payment came in over Tor, as in the HTTP listener |
| `stopped` | tor and its listener ended; the last event |

With `publishOnion` false the stream stops at `bootstrapped`: tor carries the node, relay and
Tor-send connections only. With `HostPolicy.publishPreviousOnion` (the default) the wallet also
publishes `previousOnionAddress()` behind a second listener. `torStatus()` returns the current
`TorStatus` (`off`, `starting`, `bootstrapped`, `publishing`, `ready`).

App lifecycle calls:

| Call | When |
|---|---|
| `refreshTor(networkChanged:)` | the app returns to the foreground; `networkChanged` after the device changed network. Fails with `TorNotRunning` when no tor runs |
| `torNetworkLost()` | the device has no network; tor makes no attempt until the next `refreshTor` |
| `stopTor()` | stops tor, then its listener; sends over Tor in progress fail |

### What goes through Tor

| Setting | Default | Effect |
|---|---|---|
| `setEpicboxOverTor` | on | the relay connection goes through tor, to the relay's onion when one is known |
| `setHttpOverTor` | on | `sendHttp` and `resendHttp` go through tor; a host on this device stays direct |
| `setNodeOverTor` | on | every node request goes through tor |

Each setting applies only while tor runs or is expected (`WalletConfig.torWanted`, `expectTor()`).
While it applies, a connection never falls back to a direct one: it waits for tor, then fails.
`epicboxThroughTor()` says whether the relay connections go through tor now: `setEpicboxOverTor`
is on and tor runs or is expected. Pick the group of `startListenerVia` by it (a group of the
listener's own through tor, the shared one otherwise), as the wallet picks the contacts' group; the
setting alone does not say the route. It is `false` on iOS and in a build without Tor.
`sendTor` always uses tor. `setOnionRoutes(routes:)` replaces the `OnionRoute` list (a host that is
also an onion service presenting the host's TLS certificate) that `WalletConfig.onionRoutes` set;
at most 256. `validateOnionAddress(address:)` checks an onion v3 address.
[LEPIC's Tor page](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/tor.md) describes the
routing.

`sendTor` reaches the other wallet at port 80, emits `sending` on the tor stream and takes up to
about 150 seconds to fail for an onion that is not online. It fails with `OnionAddressInvalid` and
`TorNotRunning` before it stores anything.

## Invoices

An invoice asks for a payment: the issuer makes it, the payer pays it, and the issuer finalizes the
payer's answer and posts the transaction. Slates have the stages I1 (the invoice), I2 (the
payer's answer) and I3 (the finalized transaction).

| Step | Issuer | Payer |
|---|---|---|
| By text | `issueInvoiceSlate(amount:, message:)` returns the I1 | `payInvoiceSlate(slateJson:, amount:, minimumConfirmations:, ...)` returns the I2 |
| By file | `issueInvoiceFile(amount:, path:)` | `payInvoiceFile(path:, amount:, ...)`, which also writes `<path>.response` |
| Finish | `finalizeAndPost(slateJson:)` with the I2 | |
| To a contact | `contactIssueInvoice` | `contactPayInvoice`, `contactDeclineInvoice` |

The payer calls `payInvoiceSlate` only after the user approved the amount, which must equal the
invoiced amount; the fee comes on top. The inputs stay locked until the transaction is mined or
the payer takes them back with `recoverTransaction`, which costs a fee. The call fails with `InvalidSlate`,
`AmountMismatch`, `InvoiceAlreadyPaid`, `PaymentExpired`, `InvoiceNotForThisChain`,
`InvoiceLockedAboveTip`, `NotEnoughFunds` or `NodeUnreachable`, and stores nothing then.

An invoice has a time to live of 1,440 blocks from the node's tip. A LEPIC payer refuses it, and
the issuer refuses to finalize a payment of it, from 10 blocks before that. `cancelTransaction` on
an invoice the wallet issued withdraws it. A payment of an invoice this wallet signed does not
expire at that time: the issuer can still post it, so its inputs stay locked until it is mined or
recovered. The signed answer is not delivered once the wallet's confirmed tip reaches that height.

`sweepInvoices(expirySecs:)` expires what invoices left unpaid and returns an `InvoiceSweep`. Run
it from time to time. Received invoices waiting longer than `expirySecs` are deleted and issued
ones are cancelled, each with an `invoiceExpired` event. `expirySecs` defaults to a day and is at
most two days. `InvoiceSweep.cancellable` lists payments whose time to live passed, from 10 blocks
after it, with the transaction neither on chain nor in the pool. Nothing was changed and their
inputs stay locked; the app offers the user `recoverTransaction` for them, and says it costs a fee.

## Contacts and pairing

A contact is a pairing between this wallet and another LEPIC wallet. The two exchange cards that
name their keys and a mailbox each on an Epicbox relay. Payments, invoices and notices then travel
sealed through those mailboxes, with no payments address needed. The app owns the address book;
LEPIC holds the pairings and attaches each to an address-book entry by an id the app chooses.
[LEPIC's pairing page](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/pairing.md)
describes the protocol.

Every call that may reach a relay takes a `ContactRelayMode`:

| Mode | Effect |
|---|---|
| `online` | the call may use the relay |
| `offline` | nothing is sent; what is queued waits until the [delivery loop](#delivery) runs `online` |

Calls that need the relay fail with `ContactsOffline` in `offline` mode, with nothing sent. Contact,
device, epic1, in-person and pairing calls go through mailboxes; a switch for the classic Epicbox
address does not reach them, so the app keeps them `online` while that switch is off. Calls that queue a message store it and return. The calls
reach the mailboxes of the wallet's [mailbox list](#the-mailbox-list) and the home relays of
contacts.

### Pairing

An invite starts a pairing. The other side answers it, the inviter's
[delivery loop](#delivery) takes the answer, and both sides compare four emoji, the words check.

| Way | Calls |
|---|---|
| Link | the inviter calls `pairingInvite(...)`, which returns an `epiccash://pair/1/...` link; the other side calls `pairingPreview(link:)`, then `pairingAccept(...)` |
| By hand | `pairingAccept(byHand: true, ...)` returns a `replyLink` to paste to the inviter, who calls `pairingEnterLink(text:, ...)`; its confirmation goes back the same way |

`pairingPreview` stores and sends nothing. It returns an `InvitePreview` with the claimed name, the
expiry, the home relay and whether the invite comes from a service. The name is unverified: show it
as what the other side calls itself.

`pairingInvite` takes the `name` the invite carries, an `InviteExpiry` (`oneHour`, `oneDay`,
`sevenDays`), an optional `homeRelay` and a `PairingClass`. Nothing is sent, so an invite can be
made offline. The `kind` argument of `pairingInvite` is required but ignored.

`pairingStandingInvite(name:)` returns the wallet's one standing invite, valid for seven days on the
wallet's own relay, and makes a fresh one when it is missing, answered, within a day of its expiry,
names another relay than the wallet's or carries another name. It sends nothing. The link is
returned on every call and is not stored by the app.

After a pairing, `pairingSas(contactId:, decision:, relayMode:)` records the words check:
`SasDecision.match` marks the contact verified, `mismatch` removes the pairing and tells the other
side when the mode allows, `skip` leaves it paired. Each `SasEntry` has an `emoji` and an English
`name`; show both.

`pairingsPending()` lists the pairings that wait (`PendingPairingView`: invites waiting for a reply
and replies waiting for a confirmation). `pairingCancel(contactId:)` cancels one without telling the
other side. Pairings that do not complete within their time end with a `pairingFailed` event.

### Pairing classes

| `PairingClass` | Carries | Listed by |
|---|---|---|
| `contact` | slates, invoices, notices and payloads | `contacts()` |
| `private` | payloads only, between two wallets of one owner | `privatePairings()` |

A private pairing is made with `pairingClass: PairingClass.private`. Its invite travels by QR code
or paste, never as words, and its keys come from secrets the two wallets exchange, so the recovery
phrase alone does not give access to it. `contactRemove` or `contactUnpair` removes one. A call with
the wrong class fails with `WrongPairingClass`. With `expectAddress`, the reply must prove that
Epicbox address, or the pairing fails with `AddressProofMissing` or `OtherAddress`.

### The address book

| Call | Use |
|---|---|
| `contacts()`, `contact(contactId:)` | the paired contacts, oldest first, as `ContactView` |
| `contactAttach(contactId:, appContact:, appAddress:)` | attaches a pairing to an address-book entry, or detaches it with `null`; the id is at most 256 bytes |
| `pairingsForAppContact(appContact:)` | the pairings of one entry; two while a key check runs |
| `contactSetLabel(contactId:, label:)` | the user's name for the contact, at most 48 bytes; empty clears it |
| `contactSetAllowInvoices`, `contactSetSeal` | the per-contact switches |
| `contactCheck(contactId:)` | asks the contact for its current card |
| `contactRemove(contactId:)` | removes the pairing here without telling the contact |
| `contactUnpair(contactId:, relayMode:)` | removes it and tells the contact, best effort |
| `contactsSetOwnName(name:)` | gives every live pairing this wallet's card again under a new name |

`ContactView` holds no key. Its `status` (`PairingStatus`) is `waiting`, `paired`, `verified`,
`keysChanged` or `ended`. `claimedName` is what the contact calls itself and is unverified, while
`label` is the user's own name. `removedByPeer` is set when the contact removed the pairing and said
so. `lapsed` is set when nothing sealed from the contact opened for 90 days. `peerCaps` holds the
capability bits of the contact's card (bit 0 opens sealed, 1 pays invoices, 2 issues invoices, 3
fixed hint, 4 sends withdrawals), 0 before its card arrives; `contactIssueInvoice` refuses a
contact without bit 1 with `contactRefusesInvoices`, and one whose words were not checked with
`contactNotVerified`. `paymentsAddress` is
set only when an address proof verified. `awaiting` is set while something is under way with the
contact: a message waiting to go out, a payment not yet finished, or an invoice from it waiting
for an answer. An app checking contacts on a timer may check only these.

`contactDomainVerify(contactId:, file:)` checks a domain claim the contact made. The app fetches
`https://<domain>/.well-known/epic-wallet.json` itself, at most 4096 bytes, and passes the body. The
`DomainVerdict` says whether it proves the claim and, if not, why. LEPIC fetches nothing.

### Sending to a contact

| Call | Use |
|---|---|
| `contactSend(contactId:, amount:, minimumConfirmations:, ...)` | builds a send and queues its S1 sealed in the contact's mailbox |
| `contactSealSlate(contactId:, txId:)` | seals the last slate of a transaction as text for a file or paste; sends nothing |
| `contactPostSlate(contactId:, txId:, relayMode:)` | posts the slate of an existing transaction once; true when a mailbox confirmed it |
| `contactOutbox(contactId:)`, `contactOutboxResend` | the queued messages, and a repeat of one |

`contactSend` checks the contact before it locks anything. It queues the S1 and posts it once when
the mode allows. A payment not delivered in that call is not posted again until the user asks:
`contactOutboxResend` posts its outbox entry, and `contactPostSlate` a payment without one. The
[delivery loop](#delivery) takes the contact's answer, finalizes the payment, tries to post it and
raises `contactPaymentFinalized`, also when the node did not take it. A contact that never answers leaves the payment `Sent`:
`cancelTransaction` gives it up. An outgoing payment not delivered raises `outboxStuck` at once,
any other outbox entry after a day of retries; `contactOutboxResend` posts it again.

`contactSealSlate` returns `BEGINEPICSEALED.` text for a `.epicsealed` file. The sealed text is
opened with `sealedOpen` or `epictxOpen`, described in [epic1 links](#epic1-links).

### Invoices between contacts

An invoice between contacts needs a verified contact on both sides. `contactIssueInvoice` issues
an invoice to a contact whose words this wallet checked, and fails with `ContactNotVerified`
otherwise. The contact pays it only if it verified this wallet and allows its invoices; otherwise
it answers with a decline. `contactInvoices()` lists the invoices waiting for the user.
`contactPayInvoice(...)` pays one after the user approved the amount, and fails with
`ContactNotVerified` when the contact is no longer verified with invoices allowed;
`contactDeclineInvoice(slateId:)` declines it. Allowing invoices needs a verified contact:
`contactSetAllowInvoices` fails with `ContactNotVerified` otherwise, and turning it off declines
the contact's unpaid invoices.

### Payloads

`contactPostPayload(contactId:, payload:, relayMode:)` sends bytes, at most 65,535, to a contact or
a private pairing, sealed and signed like a slate. LEPIC does not read them. The other wallet raises
`contactPayload` and keeps the payload until `contactPayloadsAck(ids:)`. `contactPayloads()` lists
the kept payloads: at most 256 from private pairings together and 32 from each contact. A contact
pairing carries payloads once both sides have heard each other; a private one once both matched the
words check.

### Keys, relays and backups

| Call | Use |
|---|---|
| `contactKeyCheck(new_:, old:, relayMode:)` | asks whether a contact that paired again holds its old keys |
| `contactKeysResolve(new_:, decision:)` | `KeysDecision.keepOld` removes the new pairing, `useNew` removes the old one |
| `contactApplyRelayMove(contactId:, relay:)` | follows the relay a contact asked to move to |
| `contactsMoveHome(relay:, drainDays:)` | moves this wallet's home relay and tells every live contact |
| `contactsExport()`, `contactsImport(document:)` | the pairings as a JSON document, without secrets, and the reverse; at most 32 MiB |

Attach a new pairing to an address-book entry that already has one, then call `contactKeyCheck`. The
delivery loop takes the answer: `contactKeysRestored` when the old keys are back and
`contactKeysChanged` when they are not or nothing answers within a day. Until the user decides, the
new pairing seals nothing and takes no invoices. `contactKeyCheck` returns `KeyCheckStart.sent` or
`keysChanged`.

A contact that asks to move relays raises `contactRelayMoveRequested` and sets
`ContactView.requestedRelay`; which relays to follow is the app's choice. `contactsMoveHome` keeps
reading the old mailboxes for `drainDays` (0 to 365).

`contactsExport` leaves out pairings in progress. The keys come from the recovery phrase, so the
document holds no secret. `contactsImport` keeps pairings the wallet already has and skips a pairing
whose keys the seed does not derive.

### Quarantine

A contact message that cannot be handled yet stays in quarantine. `contactQuarantine()` lists the
messages without their envelopes, `contactQuarantineDiscard(id:)` forgets one and
`contactQuarantineRetry(id:, relayMode:)` handles one or all again. LEPIC never retries on its own.

## Delivery

The session posts to and reads the mailboxes of contacts, pairings, in-person codes and epic1
addresses by itself, in a delivery loop. The loop runs once the app sets its mode, after every
open:

```dart
wallet.mailboxSet(shipped: shipped, added: added, removed: removed); // the app's list
wallet.setDelivery(mode: ContactRelayMode.online);
```

`setDelivery(mode:)` is synchronous. `online` starts the loop, or keeps it running. The loop runs a
tick at once, then every `collectEveryS` seconds of the `epicbox` tuning after the last tick ended;
the shipped value is 30. A tick never posts an outgoing payment again. It claims the contact
mailboxes on push sessions, takes what arrived and raises an event for it, ends what expired and
posts the other outbox entries that are due. Mail a relay pushes runs a tick at once, or a second
after the last tick ended. So do a contacts session that attaches, when the loop starts and after
each reconnect, a switch of the Epicbox relay, and a tick that completed a pairing. A tick that
fails is logged, and the next one runs as planned. Two ticks never run at once. `setDelivery` fails
with `Locked` on a locked wallet and with `Unsupported` for `online` when the configuration names no
Epicbox relay.

The app calls `setDelivery` again when what the loop may do changes:

| Change | Call |
|---|---|
| the device has no network, or the app keeps it off the network | `setDelivery(mode: ContactRelayMode.offline)` |
| the network is back | `setDelivery(mode: ContactRelayMode.online)` |

`offline` ends the loop and lets go of the contacts' push sessions. What is queued waits until the
loop runs `online` again, except an outgoing payment, which waits for `contactOutboxResend`,
`contactPostSlate` or `epic1PostNext`.

`deliveryWake(open:)` runs one tick now, after any tick under way, in the mode `setDelivery` set,
or `online` when none was set. Use it with `open: false` for a pull to refresh. Pass `open: true`
when the app opens, unlocks or comes to the front: that tick takes back at once a mailbox another
install of the wallet took over, such as the epic1 one; with `open: false` it stays with the other
install until its hold-off ends. A relay that does not answer raises
`homeRelayUnreachable` and is tried again later; the call does not fail for it. A message is taken
off a relay only once its effect is stored, so a tick cut short loses nothing. In `offline` mode
the call fails with `ContactsOffline` before connecting. In
`online` mode the tick opens the contacts' push sessions. They stay open after the call, with no
loop running, until `setDelivery` with `offline` or a lock ends them; a switch of
the Epicbox relay ends those on the old relay.

`mailboxList()` shows which mailboxes offered mux/1 (`push`), and `epicboxSessions()` the push
sessions the loop opened ([Push sessions](#push-sessions)).

`lock()` ends the loop and its push sessions and forgets the mode. The FFI has no unlock: the app
opens the wallet again on a new handle, which has no loop until it calls `mailboxSet` and
`setDelivery` again.

`boost(poller: Poller.relays, durationSecs:, intervalSecs:)` runs the loop's ticks at most every
`intervalSecs` for `durationSecs`. The loop follows the boost by itself and returns to
`collectEveryS` when it ends. Mail a relay pushes is read as it arrives, with or without a boost.

## QR codes and in-person transfers

Two phones next to each other can make a payment with no relay in the middle for the code itself.
One wallet shows a code, the other scans it and shows an answer back, and the first wallet
finalizes the answer and posts the transaction. The code is a raw `lepic.v1` native slate, so both
wallets run LEPIC. [LEPIC's EPICTX page](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/epictx.md)
describes the format.

| Step | Shows the code | Scans the code |
|---|---|---|
| 1 | `inPersonSend(amount:, minimumConfirmations:, relayMode:)` for a send, or `inPersonInvoice(amount:, relayMode:)` for an invoice, returns an `InPersonCode` | |
| 2 | | `inPersonRead(code:, minimumConfirmations:, relayMode:)` shows what the code asks for; nothing is stored |
| 3 | | after the user approves, `inPersonReceive(code:, ...)` for a send, `inPersonPay(code:, amount:, ...)` for an invoice; both return an `InPersonReply` |
| 4 | | `inPersonPost(slateId:, relayMode:)` posts the answer and returns an `InPersonPosted`, or the app shows `armored` or `envelope` back |
| 5 | `inPersonTake(answer:)` takes a scanned or pasted answer; the delivery loop takes a posted one and raises `inPersonAnswer` | |
| 6 | `inPersonAnswers(slateId:)` lists the answers; `inPersonFinalize(slateId:, answer:)` finalizes the one the user picked | |

`InPersonCode.bytes` is the code to show, as one byte-mode QR code or as the parts
`inPersonQrParts` gives. `ttlBlocks` of `inPersonSend` and `inPersonInvoice` sets how long the code
is good, in blocks past the chain tip. It defaults to 30, and a value of 10 or less fails with
`InvalidArgument`, because the payer stops paying 10 blocks before the cutoff. The cutoff is
`InPersonCode.ttlCutoff`. A send keeps its inputs locked until an answer is finalized, the code
expires or the send is cancelled. A finalized send keeps them past the cutoff until it is mined or
`recoverTransaction` takes them back. A payment of an in-person invoice keeps its inputs locked until
it is mined or `recoverTransaction` takes them back, also past the code's expiry. With `online`, the code names a reply mailbox on the wallet's
relay, which the delivery loop watches until the code expires.

`inPersonRead` returns an `InPersonRead` with the `stage` (`S1` for a send to receive, `I1` for an
invoice to pay), the `amount`, the `fee`, the other party's `message` and the reply `mailbox`. Show
the message as quoted text. A code with a payment proof, without a reply key or a TTL, or whose
mailbox is a loopback or unspecified host fails with `InvalidSlate`.

`InPersonRead.mailbox` is an `InPersonHost` (`host`, `port`, `inRelayList`, `localNetwork`) and is
null when the answer goes back by scan. `inPersonPost` posts to that mailbox from a key made for
that slate, goes through Tor when Epicbox over Tor is on, and is safe to repeat.
`inPersonAnswer(slateId:)` returns the stored answer again to show it once more, and posts and changes
nothing. `inPersonPost` fails with
`InPersonNotFound`, `InPersonNoMailbox` (no mailbox and no direct route), `ContactsOffline` and
`TransportFailed` (the mailbox post failed and the code names no direct route).

`InPersonReply.checkCode` is four digits and belongs to the `envelope` beside it;
`InPersonPosted.checkCode` is the same code. The scanning side shows it only once the other side
has the answer: after the post, or after the other device took the answer from the screen. Shown
earlier, it lets an onlooker make another answer with the same digits. The showing side finalizes
only the answer that carries the same code. `InPersonAnswerView.sameCode` marks answers whose check
codes collide, which the user cannot tell apart by the code; `inPersonFinalize` refuses them with
`InPersonSameCode`.

### Checkout requests

A shop's `lepic serve` issues an in-person invoice for one order, signed for the shop's domain,
as a QR code and as an invoice link `epiccash://invoice/1/<code>`. The payer opens it with no
pairing and approves once; the shop finalizes the first valid answer and posts.

| Call | Does |
|---|---|
| `inPersonLinkParse(text:)` | the `lepic.v1` bytes an invoice link carries, to pass to `inPersonRead` as a scanned code; `InvalidArgument` for text over 8 KiB or not an invoice link, `InvalidSlate` when the payload is not an I1 |
| `inPersonRequestVerify(code:, file:, chain:)` | an `InPersonDomainCheck` for the code's claim against the well-known file the app fetched; nothing is fetched or stored |
| `inPersonInvoiceWith(amount:, message:, ttlBlocks:, options:, relayMode:)` | an invoice issued as `InPersonInvoiceOptions` says: a given `slateId`, `direct` routes, a `claimDomain` to sign for, or the account's `sharedSlot` |

`InPersonRead.claim` is an `InPersonClaim` (`domain`, `key` as 64 hex characters, `issuedAt` in
Unix seconds) or null for a code without one. `InPersonRead.direct` lists the `InPersonRoute`
entries (`method` `http` or `tor`, and `value`) the shop's own host takes answers at.

The app fetches `https://<domain>/.well-known/epic-wallet.json` for the claim's domain (HTTPS, no
redirects, over Tor when relays are reached over Tor only) and passes the body as `file`, or an
empty list when the fetch failed. `InPersonDomainCheck.state` is one of:

| State | Meaning |
|---|---|
| `unsigned` | the code carries no claim |
| `checked` | the file proves the claim; `domain` is the payee to show |
| `refused` | do not pay; `domain` is the claimed name and `reason` says why: `file_too_large`, `file_malformed`, `unsupported_version`, `network_absent`, `domain_mismatch`, `no_key_matches`, `bad_signature` or `key_not_listed` |

`inPersonPost` posts to the slot and to each direct route: `tor` routes always, `http` routes
only when relays are not reached over Tor only. `InPersonPosted.routes` lists an
`InPersonRoutePost` per route, the mailbox first, with the `route`, an `outcome` (`accepted`,
`refused` or `failed`) and a `reason`. A shop refuses with `already_finalized`, `expired`,
`inputs_spent` or `bad_answer`; a failed http route in Tor-only mode reads `tor_expected`. A
refusal cancels nothing and the payment is signed. When a direct route refused and no direct route
accepted, the app offers `recoverTransaction`, says it costs a fee, and offers no new payment until
the recovery is done. The mailbox may have taken the same signed answer, so a refusal does not
prove the payment dead. A direct refusal is final; the shop answers a repeat
of an answer it finalized as accepted.

### Animated QR codes

A code or answer larger than one QR code travels as an animated sequence of parts. Both
directions are available for in-person bytes and for slate text.

| Direction | In-person bytes | Slate text |
|---|---|---|
| Parts to show | `inPersonQrParts(bytes:, maxFragmentLen:, singleCodeMaxLen:)` | `encodeUrSlate(json:, maxFragmentLen:, singleCodeMaxLen:)` |
| Parts scanned | `inPersonQrRead(parts:)` returns `InPersonQrProgress` | `decodeUrSlate(parts:)` returns `UrSlateProgress` |

`maxFragmentLen` bounds the payload of each part, 16 to 1024 bytes; 200 suits most screens at
error correction level L. The optional `singleCodeMaxLen`, 0 to 1024 bytes, is the longest payload
that stays one single-part code; without it, in-person bytes of at most 360 (with their framing)
and slate text that fits one part are a single code. One code or many is the app's display choice:
a code drawn at level H with a logo in its centre needs smaller values, for example
`maxFragmentLen: 107`, which keeps every part within a version 14 symbol (73 modules). The
`qr` package (3.0.2) cannot draw version 15 at level H, so a longer part takes version 16. The
reader takes either. Pass every distinct text scanned so far on each read, in any order and case;
the functions hold no state. Once `complete`, `bytes` (or `json`) holds the payload, which is not
yet checked. Pass in-person bytes to `inPersonRead` or `inPersonTake`, or
`inPersonTakeQr(parts:)` takes the parts directly. Pass slate text to `inspectSlate`.

`encodeUrSlate` writes the slate JSON as `ur:epic-slate` codes
([format](https://github.com/BTLabsUK/lepic/blob/main/docs/compat/ur-epic-slate.md)), uppercase for
the QR alphanumeric mode. The codes carry the deflated text (payload version 1), which every
reader takes; `decodeUrSlate` returns that text. Nothing is encrypted: anyone who sees the screen
can read the slate.
Encoding fails with `UrCodeTooLarge` for text over 64 KiB or more than 256 parts, and
`InvalidArgument` for a fragment length or single-code limit outside the limits. `inPersonQrParts` fails with
`UrCodeTooLarge` for more than 67,648 bytes or 256 parts.

Decoding fails with `NotUrCode` or `ForeignUrCode` for a scan that is not a payment-file code, an
in-person code or answer included (drop that scan and keep the others), `MixedUrCodes` for parts
of two codes (start over with the newest scan),
`InvalidUrCode` for a damaged code or an unknown version, and `UrCodeTooLarge`. `inPersonTakeQr`
fails with `UrCodeIncomplete` while parts are missing.

`inPersonQrParts` and `inPersonQrRead` are top-level functions in
`lib/src/rust/api/in_person.dart`, which `package:lepic/lepic.dart` does not export.

## epic1 links

An epic1 address is a payments address derived from the recovery phrase: it holds a seal key and
a delivery key for the network. The delivery key is the address's mailbox, which a payer posts to
on the mailboxes of its mailbox list. Each account has one epic1 address. A link is a request: that
address with an amount and a message for the payer to fill in. The wallet stores nothing for a
link. Payer and payee both run LEPIC.
[LEPIC's epic1 page](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/epic1.md)
describes the address and the link.

| Side | Call | Use |
|---|---|---|
| Payee | `epic1Address()` | the wallet's epic1 address as an `Epic1Link` |
| Payee | `epic1LinkMake(amount:, message:)` | makes a request link; a null `amount` lets the payer choose |
| Payee | `epic1Answers()` | the answers made for payments taken, and whether each was posted |
| Payee | `epic1Restore(relayMode:)` | after a restore from the phrase, reads the delivery mailbox of each account's address once, on each mailbox of the list, and names those it could not read |
| Payer | `epic1LinkRead(link:)` | shows the payee, amount, message and the host of an `http` or `tor` entry; stores nothing |
| Payer | `epic1Pay(link:, amount:, message:, minimumConfirmations:, mailboxes:, ..., requireProof:)` | pays the link, at its amount and with its message unless the call gives others |
| Payer | `epic1PostNext(slateId:, relayMode:)` | posts a stored payment that was not delivered to its next route, or to the last one again when none is left, once; nothing else posts it again |
| Payer | `epic1Proof(txId:)` | the payment proof of a payment, as the text of a proof file, or null |
| Anyone | `epic1ProofVerify(proof:, onChain:)` | checks a proof file's text, and with `onChain` asks the node for its kernel |
| Both | `mailboxSet`, `mailboxList`, `mailboxAdd`, `mailboxRemove`, `mailboxProbe` | the [mailbox list](#the-mailbox-list) |

`epic1LinkMake` returns an `Epic1Link` with the `link` text (`epic:epic1…`), the `qr` text and the
default account's `address`. `qr` is the text to draw as a QR code: the address and the amount,
without the message. A link with neither an amount nor a route entry is written in upper case there,
which takes fewer QR modules; a reader takes it as the same link. The same amount and message make
the same link, and a link never expires. The [delivery loop](#delivery) reads the delivery mailbox
of each account's address on each mailbox of the list. A payment is taken for any amount and
message: the payer may change both, so credit a payment by what the payer wrote. Making or reading
a link connects to no relay. `epic1LinkMake` fails with `Epic1MessageInvalid` for a message longer
than a link carries or with control characters, and `InvalidArgument` for a zero amount or a relay
list of another network.

The payer reads the link first and shows the user the amount, the payee (`Epic1LinkRead.address`)
and, for a link with an `http` or `tor` entry, its host (`httpHost`). The user confirms, and
`epic1Pay` pays. A null `message` pays the link's message; an empty one, or spaces only, pays none.
`Epic1LinkRead.ignoredMailboxes` counts the `mailbox=` entries of the link, which LEPIC never uses.
A payment to a link with `http` or `tor` entries goes to the first entry. A post that was not sent
or was refused goes to the next entry at once. A post sent and not answered does not go to the next
entry by itself: `epic1PostNext` posts the payment to the next entry when the user asks, or to the
last one again when none is left. A payment to a link without entries goes to the payee's delivery
mailbox on each mailbox of the list, or only on those `mailboxes` names when it names any. When the
list keeps none of the shipped mailboxes and `mailboxes` is empty, `epic1Pay` fails with
`NoSharedMailbox` before anything is stored: nothing says the payee reads the user's mailboxes. Ask
the user for the payee's mailbox and pay again with it in `mailboxes`. `Epic1Paid.attempts` lists
the posts, `posted` the route, from 0, the payment was posted on, and `uncertain` the first route
that may hold the payment though its post failed: show that the payment may still arrive and do not
offer to pay again. When `posted` is null the payment is stored and no route confirmed it: offer
`epic1PostNext`, which posts this same payment again, and never a second `epic1Pay`. An attempt a
mailbox refused has a `refusal`: its `reason` in the mailbox's words, `retryAfterSecs` when it named
a wait, and `retryable`, false when the mailbox will not take the payment later. A wallet locked
during the call can make it fail with `Cancelled` though the payment is stored: read the
transactions again before offering to pay. A second payment to a link is made while the first waits.
The delivery loop reads the payment's answer on the relays the payment went to and on those of the
list, and finalizes it. `epic1LinkRead` fails with `NotAnEpic1Link`, `Epic1WrongNetwork` or
`Epic1CannotPay` for a link that names no relay this wallet can use.

The payee answers each payment on the relay it read the payment from, during a tick of the delivery
loop, or in the reply to an `http` or `tor` post. `epic1Answers` lists the answers with that relay
(`mailbox`) and whether each was `posted`. Both sides write native slates (`format` is always
`Native`).

### Payment proofs

A LEPIC payee signs a payment proof into its answer to every payment to its epic1 address: that
the owner of the address took this amount in this transaction. The payer checks it when it
finalizes and keeps one that holds with the payment. Anyone checks a proof with only the address;
the chain shows whether the transaction was posted. A payee that does not sign proofs, a release
before payment proofs, is paid as before, with no proof.
[LEPIC's receipt page](https://github.com/BTLabsUK/lepic/blob/main/docs/protocols/epic1-receipt.md)
has the format.

- `epic1Proof(txId:)` returns the proof as the text of a JSON file, media type
  `application/vnd.lepic.receipt+json`, to save or share; null when the payment has none (not an
  epic1 payment, not answered yet, or answered without a proof). It fails with `InvalidArgument`
  for a `txId` the wallet does not have.
- `epic1ProofVerify(proof:, onChain:)` checks the text for the wallet's network and stores
  nothing. `PaymentProofCheck` holds the `verdict` and what the proof states: `network`,
  `address`, `amount`, `kernelExcess`, `slateId`, and `height` when `onChain` found the kernel.
  `PaymentProofVerdict` is `valid`, `badSignature`, `malformed`, `wrongNetwork`, or
  `notOnChain` when the signature holds and the node has no such kernel. It fails with
  `InvalidArgument` for text that is not a proof, and with `NodeUnreachable` when `onChain` cannot
  reach the node.
- `epic1Pay(..., requireProof: true)` refuses an answer without a proof that holds: the payment is
  cancelled unfinalized, its inputs are unlocked, and the payee is told it was declined. Only the
  payee's genuine answer cancels it: an answer that would not finalize is dropped and the payment
  keeps waiting. A payee that signs no proofs cannot be paid this way.

### The mailbox list

Native mail goes to every mailbox of one list: the app's shipped mailboxes less those the user
removed, then those the user added, at most 16. The app keeps the list. Its shipped mailboxes are
in its configuration and the user's changes in its settings; the session holds the list in memory
only. Call `mailboxSet(shipped:, added:, removed:)` after each open, the open on a fresh handle
after a lock included, before `setDelivery`, and again when the app's shipped list changes. Until
then, every call that takes a `relayMode` uses the wallet's own Epicbox relay alone, and
`mailboxAdd` and `mailboxRemove` fail with `InvalidArgument`. A new list takes effect at the next
contact or epic1 call; a running push session gets it at the delivery loop's next tick or claim.

Each mailbox is `domain[:port]`, 443 when no port is given, reached over TLS. The list keeps the
host lowercased, without `:443`. `mailboxSet` fails, changing nothing, with `MailboxInvalid` for
a host that is not a domain with an optional port other than 0, `MailboxNotPublic` for an address,
a single label, this device or a private-network name, `MailboxListFull` for more than 16 and
`InvalidArgument` for a list that leaves no mailbox. The error message starts with the host it
refused.

| Call | Use |
|---|---|
| `mailboxList()` | each `MailboxView`: `host`, `origin` (`shipped` or `added`), `push`, `noMux`, `lastSuccessAtMs`, `failures`, `lastError`; `noMux` is true for a reachable mailbox known to lack mux/1: the wallet posts no native mail there, so show it apart from an unreachable one; synchronous, opens no connection |
| `mailboxProbe(host:)` | tests TLS, the greeting and push; `MailboxProbe` has a `MailboxProbeStep` per step (`passed`, `failed`, `notReached`), `failure` with why the failed step failed, and `passed` |
| `mailboxAdd(host:, anyway:)` | tests the mailbox and adds it when the test passed or `anyway` is set |
| `mailboxRemove(host:)` | takes the mailbox off the list |

`mailboxAdd` returns `MailboxAdded`: `added`, the `probe`, and `changes`. `mailboxRemove` returns
`MailboxRemoved`: `removed` and `changes`. `changes` (`MailboxChanges`) holds the user's `added`
and `removed` lists: store them in the app's settings and give them to the next `mailboxSet`.
When the test fails, show it and offer to add the mailbox anyway; `added` is false until the user
chooses that. A removed shipped mailbox added again comes back as shipped. `mailboxAdd` fails with
`MailboxListFull` when the list holds 16, and `mailboxRemove` with `LastMailbox` for the last
one. Both fail with `MailboxInvalid` or `MailboxNotPublic` for the host, `anyway` or not. Health
never takes a mailbox off the list.

`epic1Restore` reads every mailbox of the list and returns `Epic1Restored`: `taken` and
`notRead`, each mailbox it could not read (`Epic1NotRead`: `host` and `reason`, `noPush`,
`notAnswering` or `slotsLeftOut`). It fails with `TransportFailed` only when no mailbox could be
read.

`watchEpicboxSessions` tells `noneReachable` once when no mailbox of the list can be reached, and
`mailboxBack` when one attaches again.

### Sealed text

Sealed text is a slate encrypted to one wallet's keys, armored as `BEGINEPICTX.` for a native slate
or `BEGINEPICSEALED.` for any other. It travels in a file or a paste. A contact's mailbox carries
the same text ([Contacts and pairing](#contacts-and-pairing)).

| Call | Use |
|---|---|
| `sealedOpen(text:)` | opens the text with this wallet's keys and returns a `SealedSlateView`; nothing is stored, except that a newer card of the contact in it refreshes the contact |
| `epictxOpen(text:)` | shows the slate as JSON in an `EpictxView`; nothing is stored and no contact is refreshed |
| `sealedReceive(text:, message:)` | receives the sealed S1 and returns a `SealedAnswer` |
| `sealedPay(text:, amount:, ...)` | pays the sealed I1 after the user approved the invoiced amount |
| `sealedFinalize(text:)` | finalizes and posts the sealed S2 or I2 |

`SealedAnswer.answer` is armored sealed text when `sealed` is true and plain slate JSON when the
sender cannot open sealed text. The app returns it the way the slate came. `SealedSlateView.stage`
says which call applies. Its `messages`, `reference` and `purpose` come from the other side: show
them as quoted text and do not use a reference to credit a payment. `sealedOpen` fails with
`InvalidPairingText` for text that is not sealed or is for the other network,
`SealedForAnotherWallet`, `SealedUnopenable` and `InvalidSlate`; `epictxOpen` also fails with
`SavedTransaction` for a record another Epic wallet keeps in its `saved_txs` directory.

`sealedFileExtension(text:)` returns the extension, without the dot, to save armored text under:
`epictx` for `BEGINEPICTX.` text and `epicsealed` for any other. It is a top-level function in
`lib/src/rust/api/contact.dart`, which `package:lepic/lepic.dart` does not export.

## Sign in with Epic Cash

A website signs a user in by showing an `epic-signin:` link, as a link on the same device or as a
QR code. The wallet signs a short message with a key it derives for that site, and the site
checks the signature: the public key is the user's account id at the site. Each site gets its own
key, so sites cannot link a wallet's accounts. Sign-ins use the default account. ADR 0074 in
LEPIC has the format.

| Call | Returns |
|---|---|
| `signInCheck(link:)` | a `SignInRequest`; signs nothing |
| `signInApprove(link:)` | a `SignInDone` |

`SignInRequest` carries `origin` (such as `https://example.com`), `host` (the origin without its
scheme, the name to show), `keyOrigin`, `related`, `accountId` (66 hex characters),
`expiresAtMs`, `returnMode` and `localDev`. Show `host` and ask the user to check it, since a QR
code can come from any page. When `related` is true, the site names a primary origin whose site
list, `https://<primary>/.well-known/epic-signin`, lists it, and the key is the primary's: show
both names. `localDev` marks an `http://localhost` or `http://127.0.0.1` test site, accepted on
the test network only.

`signInApprove` checks the link again, signs and sends the answer. With `returnMode` `post` it
posts the answer to the site and `SignInDone.redirectUrl` is null; with `redirect` it returns
the URL to open in the browser, which carries the answer. No PIN is asked: a sign-in moves no
funds. The wallet keeps no record of sign-ins; the app keeps its own list of sites.

Requests to sites go the way sends to other wallets go: through the wallet's Tor while it runs,
and refused with `offline` when the wallet is offline.

## Offline sessions

`WalletConfig.offline` opens a wallet for a cold device that never reaches a node or a relay. The
value is read when the wallet is created, restored or opened; changing it means opening the wallet
again. `setServers` and `nodeTipFor` fail with `InvalidArgument` for another value.

Every call that needs the node or the Epicbox relay fails at once with `Offline`, before any name
lookup or connection. That includes `scan`, a refresh and `kernelOnChain`. Sends and resends over
HTTP or Tor fail the same way, before any coins are locked.

Sending, receiving and finalizing by slate text or file, and their invoice stages, work. They use
the highest chain tip the last refresh confirmed, and fail with `Offline` when there is none, so
refresh the wallet online once before going offline. Finalizing stores the transaction as
`finalized` without posting it, and `FinalizedTx.posted` is false. `finishedPayment(txId:)` returns
the final slate as legacy V3 JSON, which `epic-wallet post -i` reads. Save it as a file, or show it
with `encodeUrSlate`, for a device that posts it. The call records that the payment was given out
before it returns it, and fails when it cannot: from then on `needsSpendBack` is true for the send
and only `recoverTransaction` ends it. That takes a node: in an offline session `cancelTransaction`
and `recoverTransaction` fail with `Offline`, so the user recovers the payment with the wallet
opened online. Call `finishedPayment` when the user opens the code or saves, shares or copies the
payment, not to draw the screen that offers them.

`ContactRelayMode.offline` is a separate setting of the contact calls. It leaves the wallet able to
reach the node and stops only the contact calls from reaching a relay
([Contacts and pairing](#contacts-and-pairing)).


## Secrets that cross the boundary

The user types passwords, PINs and recovery phrases in Dart, and Dart strings cannot be wiped, so
each crossing is listed here. Nothing else crosses
([LEPIC ADR 0014](https://github.com/BTLabsUK/lepic/blob/main/docs/adr/0014-secrets-at-the-flutter-boundary.md)).

| Direction | What | Through |
|---|---|---|
| Into Rust | the wallet password and the PIN | `create`, `open`, `createWithPin`, `openWithPin`, `changePassword`, `changePin` |
| Into Rust | a recovery phrase | `create` and `createWithPin` when restoring, `validateMnemonic`, `walletFingerprint`, `resetPassword` |
| Into Rust | the password of an `epic-wallet` `wallet.seed` file | `importWalletSeed` |
| Into Rust | the node API secret | `WalletConfig.nodeApiSecret` |
| Out of Rust | the recovery phrase | `mnemonic(password:)`, `mnemonicWithPin(...)`, after the credential is checked |
| Out of Rust, into the app's `SecretStore` only | the vault, the PIN key, the PIN attempt count | the keys in [Secret store, password and PIN](#secret-store-password-and-pin) |
| Both ways | an invite link (`epiccash://pair/1/...`) | `pairingInvite`, `pairingPreview`, `pairingAccept` |

A new wallet is created without a phrase; the app asks for it with `mnemonic` for the backup screen.
Seed bytes, private keys, blinding factors, nonces and vault keys never leave Rust. For a PIN
wallet, LEPIC generates the wallet password, seals it under the PIN together with the PIN key and
passes the sealed text to the app. The app holds only the sealed text.

The sealed text alone, or with the vault, does not reveal the PIN. With the store's contents a PIN
can be guessed offline at the cost of one Argon2id run per guess, so the store stays on the device
and out of backups.

Whoever holds an invite link or its pairing words can pair as the contact until the invite is used
or expires. The app does not store or log them. Reply, confirmation and card links are not secrets.

Every call that receives a `WalletConfig` moves the node API secret into a buffer that is wiped when
dropped. Secrets passed as arguments are held in zeroizing values. The app should not write any of
the values above to logs or analytics.

## Errors

Every fallible call throws a `WalletError`. Its fields:

| Field | Holds |
|---|---|
| `kind` | a `WalletErrorKind`, the failure the app acts on |
| `code` | the kind's stable number, for an app that stores or sends the error |
| `message` | English text for logs and bug reports; it never holds a secret |
| `txId` | the stored transaction a failed call left behind with its inputs locked, if any; for `SlateIdTaken`, the payment made earlier under the id |
| `neededFee` | for `FeeAboveMaximum`, the fee the payment needs, in base units; `null` otherwise |
| `setAside` | for `DamagedDatabase` and `DamagedKept`, the path of the damaged database file LEPIC kept; `null` otherwise |
| `retryAfterSecs` | the seconds a mailbox or peer asked the wallet to wait before it posts again, when a refusal named a wait (a rate limit or a full slot); `null` otherwise |
| `mailbox` | the mailbox, `host[:port]`, that refused a post, or that an epic1 link of LEPIC 0.5 or earlier names, when the error says which; `null` otherwise |

`toString` prints `WalletError(<kind name>, <code>): <message>`. Branch on `kind`, not on the
message.

```dart
try {
  await wallet.repostTransaction(txId: txId);
} on WalletError catch (error) {
  switch (error.kind) {
    case WalletErrorKind.onChain:
    case WalletErrorKind.inPool:
      break; // the node holds the transaction; refresh later
    case WalletErrorKind.nodeUnreachable:
      showRetry();
    default:
      log('${error.kind.name} (${error.code}): ${error.message}');
  }
}
```

When `txId` is set, the call stored a transaction and a later step failed. Read its state first.
To go on, deliver the stored payment again with its resend call (see the table under
[Methods](#methods)), or `repostTransaction` when it is finalized;
do not call the send again, which makes a second payment. To give it up, call `recoverTransaction`
when `needsSpendBack` is true (it costs a fee), else `cancelTransaction`. Until then its inputs stay
locked. After `InputsSpentElsewhere`, `InputsSpentByOwnTransaction` and `PeerInputsSpent` it has
normally already ended. `SlateIdTaken`
is the exception: `txId` is the payment made before. Read its state and show that payment, and do not
cancel it or pay again under this id. When it was cancelled, a new approval needs a new `slateId`.

Each call's doc comment lists the kinds it throws. The numbers are part of the API. Numbers 28,
32 to 36, 38, 39, 65, 83, 86, 94, 97 to 101, 105, 107 and 114 are unused. `WalletErrorKind.code()` is an
`async` call that returns the number; a caught `WalletError` already carries it in `code`.

### Wallet and password

| Code | Kind | Meaning |
|---|---|---|
| 1 | `invalidMnemonic` | the recovery phrase is not valid |
| 2 | `wrongPassword` | the password or PIN does not open the vault |
| 3 | `walletAlreadyExists` | the data directory holds a wallet |
| 4 | `walletNotFound` | the data directory holds no wallet |
| 11 | `walletBusy` | the wallet is open in this runtime, another runtime or another process, or is being deleted |
| 15 | `locked` | the handle is locked; open the wallet again |
| 16 | `foreignWallet` | the directory holds the database of another wallet or network |
| 17 | `secretStore` | the app's `SecretStore` failed or returned damaged data |
| 22 | `restoreScanRequired` | a restored wallet needs one full `scan` before it creates outputs |
| 25 | `foreignAppData` | the app data file belongs to a wallet with another seed |
| 26 | `damagedAppData` | the app data file belongs to this wallet but was changed or cut short |
| 37 | `damagedDatabase` | LEPIC renamed the database file to `<file>.damaged-<unix seconds>` and kept it; `setAside` names it. Nothing new was made: ask the user, then call `startOver` (or `startOverWithPin`) and `scan` to the end |
| 74 | `phraseMismatch` | the phrase given to `resetPassword` belongs to another wallet |
| 90 | `wrongKey` | the database does not open with the key the phrase gives; nothing changed |
| 113 | `walletTooNew` | a newer LEPIC or app version wrote the database; update the app and keep the data |
| 124 | `damagedKept` | no database, and a damaged one set aside earlier is kept; `setAside` names it. Opening again never helps: `startOver` (or `startOverWithPin`) once the user asks |

After `startOver`, the transaction history, labels, messages, contacts and open payments are
not in the new database; they stay in the set-aside file. After `walletTooNew`, do not delete or restore the wallet.

### General

| Code | Kind | Meaning |
|---|---|---|
| 8 | `invalidArgument` | an argument is out of range or malformed |
| 13 | `io` | the wallet's store or a file operation failed |
| 14 | `other` | a failure with no kind of its own; read `message` |
| 19 | `cancelled` | the operation was cancelled, for example a scan stopped with `cancelScan` |
| 20 | `unsupported` | not available in this build or configuration |
| 21 | `panic` | a defect inside LEPIC; the operation was abandoned and the wallet stays usable |
| 78 | `offline` | the wallet is open offline (`WalletConfig.offline`), or no confirmed tip exists to work from |

`chainBusy` (10) is part of the enum and is never returned.

### Network and transports

| Code | Kind | Meaning |
|---|---|---|
| 5 | `nodeUnreachable` | the Epic node did not answer |
| 9 | `transportFailed` | the Epicbox relay was unreachable or refused, or a slate file could not be read or written |
| 40 | `httpUrlInvalid` | the address is not an `http(s)://host[:port][/path]` URL, or names a `.onion` host |
| 41 | `plainHttpNotAllowed` | plain `http` to another computer without `allow_plain_http`; ask the user or use `https` |
| 42 | `onionAddressInvalid` | the address is not an onion v3 address |
| 43 | `torNotRunning` | Tor is not running or not connected; `startTor`, then wait for the `bootstrapped` event |
| 44 | `onionUnreachable` | the other wallet is not online with Tor on; the send is stored as sent |
| 81 | `otherAddress` | the pairing proves another payments address than the one given |

`torNotRunning` stores nothing when the send failed before anything went out. A send whose Tor
stopped during delivery is stored as sent. `onionUnreachable` leaves the send stored with its inputs
locked, and `txId` is set.

### Sending and transactions

| Code | Kind | Meaning |
|---|---|---|
| 6 | `notEnoughFunds` | the spendable balance is below the amount and fee |
| 7 | `invalidSlate` | the slate is malformed or not valid for this call |
| 12 | `paymentExpired` | the slate's time to live passed. A call that makes or answers a payment stored nothing new. From `repostTransaction`, or from finalizing again, the payment is already signed and may still be mined: do not offer to pay again. Its inputs stay locked until it is mined or `recoverTransaction` takes them back |
| 18 | `notPosted` | the transaction is finalized and stored, but the node did not accept it or did not answer, and then may hold it; `repostTransaction` |
| 23 | `changedDuringCancel` | another operation changed the transaction during the cancel; nothing was cancelled |
| 24 | `onChain` | the node holds the kernel; the transaction cannot be cancelled or recovered |
| 27 | `inPool` | the node's pool holds the transaction; refresh later |
| 127 | `needsSpendBack` | the send was posted and the pool no longer holds it, it was finalized and its push was taken or went unanswered or `finishedPayment` gave it out, or it pays an invoice this wallet signed, so the chain may still mine it; `recoverTransaction` spends its inputs back |
| 128 | `poolUnread` | the node did not answer the read of its pool; nothing changed, try again |
| 136 | `feeAboveMaximum` | the payment needs a higher fee than `maxFee` allows; nothing was stored. `neededFee` holds the fee |
| 137 | `slateIdTaken` | a payment was made under this `slateId` already; nothing new was stored. `txId` names it, and is `null` when the id belongs to an incoming transaction or a declined send. For `inPersonInvoiceWith` with a given `slateId`, `txId` is the issued invoice, and is `null` when the id belongs to an outgoing payment |
| 138 | `inPersonSameCode` | another answer to the in-person code has the same check code, so the code does not tell which one the other screen shows; nothing was finalized. Cancel and start again |
| 31 | `notDelivered` | the invoice or payment is stored but the relay did not take it. Cancel an issued invoice. Deliver a signed payment again, or take it back with `recoverTransaction`, which costs a fee. Do not pay again |
| 45 | `changeTooSmall` | the change cannot split into the requested number of outputs |
| 46 | `tooHeavy` | the transaction would exceed the input or output limit; send less or consolidate |
| 47 | `nothingToConsolidate` | `sendToSelf` found fewer than two spendable outputs |
| 76 | `inputsSpentElsewhere` | another wallet on the same phrase spent the inputs; the send was cancelled |
| 79 | `inputsSpentByOwnTransaction` | another transaction of this wallet whose kernel the chain holds spent the inputs |
| 80 | `peerInputsSpent` | the other party spent the inputs it added; the transaction can never be mined |
| 89 | `foreignProofAddress` | a payment proof was asked for a key this wallet does not sign, or for a listing address |
| 102 | `savedTransaction` | the text is a record another Epic wallet keeps in its `saved_txs` directory |
| 115 | `cancelledOnRelay` | the relay refused a send or an answer because the other party cancelled the transaction there; nothing changes in this wallet: the transaction keeps its inputs locked until it is cancelled here (a signed answer to an invoice needs `recoverTransaction`), or expires if it is not signed |

### Invoice errors

| Code | Kind | Meaning |
|---|---|---|
| 29 | `invoiceNotFound` | no invoice with that slate id waits to be paid or declined |
| 30 | `amountMismatch` | the invoice asks for another amount than the one the user typed |
| 48 | `invoiceAlreadyPaid` | this wallet holds the payment or finalized it |
| 49 | `invoiceLockedAboveTip` | the invoice's lock height is above the chain tip |
| 50 | `invoiceChanged` | the payer's answer changed a field of the invoice this wallet issued |
| 75 | `invoiceNotForThisChain` | the invoice is for another network, or its heights are out of range |

### QR code and in-person errors

| Code | Kind | Meaning |
|---|---|---|
| 51 | `notUrCode` | the scan is not a slate code; drop it and keep the earlier parts |
| 52 | `foreignUrCode` | the scan is a uniform resource of another type |
| 53 | `mixedUrCodes` | the parts belong to two slate codes; start over |
| 54 | `invalidUrCode` | a slate code is damaged or of a newer version than LEPIC reads |
| 55 | `urCodeTooLarge` | the slate is too large for QR codes, or the parts exceed one code; use a file |
| 93 | `inPersonNotFound` | no in-person code or answer for the slate, or no answer with that number |
| 95 | `inPersonNoMailbox` | the code names no reply mailbox; show the answer instead |
| 96 | `urCodeIncomplete` | the scanned parts do not make a whole code; keep scanning and pass every part |

### Contact and pairing errors

| Code | Kind | Meaning |
|---|---|---|
| 56 | `contactsOffline` | the user chose Offline; the contact call reached no relay |
| 58 | `invalidPairingText` | the link, card, reply or sealed text is damaged, is not one, or is for the other network |
| 59 | `invalidContactName` | the name cannot go in a contact card |
| 60 | `inviteExpired` | the invite expired |
| 61 | `alreadyPaired` | the invite, reply or card belongs to a contact already paired, or to this wallet |
| 62 | `contactNotFound` | no paired contact has that id, or it is not in the state the call needs |
| 63 | `pairingNotFound` | no pairing in progress has that id |
| 64 | `contactNotVerified` | the contact's words were not checked; invoices need a verified contact |
| 66 | `sealingOff` | sealing is off for the contact, or its wallet cannot open sealed text |
| 67 | `noSlateToSend` | the transaction has no slate to send, or the outbox has no entry with that id |
| 68 | `sealedForAnotherWallet` | the sealed text is for another wallet or install, or signed by someone else |
| 69 | `sealedUnopenable` | the sealed text does not open |
| 70 | `keyCheckRefused` | a key check is allowed once per pairing and within a day of the new pairing |
| 71 | `pairingWordsNotFound` | no invite for these words: wrong, expired or used |
| 72 | `invalidPairingWords` | a word is not in the table, or there are not five |
| 73 | `contactRefusesInvoices` | the contact's wallet does not pay invoices |
| 77 | `wrongPairingClass` | the invite, contact or call is of the other pairing class |
| 82 | `addressProofMissing` | an address was given and the pairing proves none |
| 84 | `pairingInProgress` | a pairing with that wallet is in progress here or waits for it; show it |
| 85 | `pairingCrossed` | this wallet's own pairing wins under the lower-key rule; keep waiting |
| 87 | `pairingEnded` | the pairing ended; nothing goes through it |
| 88 | `pairingWaiting` | the contact's wallet has not been heard yet; no sealed send or invoice |
| 91 | `pairingKindDiffers` | the card names another contact kind than the invite did |
| 92 | `relayMoveNotRequested` | the relay is not the one the contact asked to move to |

### epic1 errors

| Code | Kind | Meaning |
|---|---|---|
| 103 | `epic1CannotPay` | the link names no transport this wallet can use |
| 104 | `epic1NoMoreRelays` | the payment went to every transport of the link |
| 106 | `epic1NotFound` | no epic1 payment or answer for the slate, or the address was never handed out by this wallet |
| 108 | `epic1RelayInvalid` | a link entry is not an `http` host or onion with an optional port, its host is on this device, or there are more than three |
| 109 | `epic1MessageInvalid` | the message is longer than a link carries or holds control characters |
| 110 | `epic1Finalized` | the epic1 payment was finalized already |
| 111 | `epic1WrongNetwork` | the link or its slate is for another network |
| 112 | `notAnEpic1Link` | the text is not an epic1 link |
| 119 | `noSharedMailbox` | the payer's mailbox list keeps none of the shipped mailboxes and the call names none; nothing was stored |
| 120 | `mailboxInvalid` | the mailbox is not a host name with an optional port other than 0 |
| 121 | `mailboxNotPublic` | the mailbox is an address, a single label, this device or a private-network name |
| 122 | `mailboxListFull` | the mailbox list holds 16 |
| 123 | `lastMailbox` | the last mailbox of the list cannot be removed |
| 125 | `earlierEpic1Address` | the text is an epic1 address or link of LEPIC 0.5 or earlier, which this version cannot read; nothing was stored. `mailbox` names the link's mailbox when it has one. Ask for the payee's Epicbox address or an epic1 address or link from an updated wallet |
| 126 | `inputsReorged` | a reorganisation took inputs of the send; it stays open and `repostTransaction` posts it once they are back on chain; the wallet does not post it by itself. Not another wallet's spend |

### Sign-in errors

| Code | Kind | Meaning |
|---|---|---|
| 129 | `signInBadLink` | the text is not a valid `epic-signin:` link: a missing or repeated field, an origin that is not `https`, a callback on another origin, a bad nonce or expiry |
| 130 | `signInExpired` | the link expired, or its expiry is more than ten minutes ahead |
| 131 | `signInWrongNetwork` | the link is for another network |
| 132 | `signInNotRelated` | the primary origin's site list does not name the origin that asks |
| 133 | `signInRelatedUnavailable` | the primary origin's site list could not be fetched or read |
| 134 | `signInSiteRefused` | the site answered the signed answer with an error status |
| 135 | `signInSiteUnreachable` | the site could not be reached to deliver the answer |

## Testing

`package:lepic/testing.dart` gives an app's tests an in-process chain and Epicbox relay, so wallets
can create, fund, send and receive with no network. The helpers work only against a native library
built with LEPIC's `mock` feature. A release library has none of them, and
`package:lepic/lepic.dart` does not export them. Import `testing.dart` from tests only.

| Type | Stands for |
|---|---|
| `MockChain(height:)` | an Epic node with an empty chain whose tip is at `height` |
| `MockRelay(chain:)` | an Epicbox relay for the addresses of that chain |
| `MockStockPeer(relay:, seed:)` | a stock `epic-wallet` peer on the relay |

`MockChain.runtime(logLevel:)` returns a `LepicRuntime` whose wallets all talk to the chain,
whatever node their `WalletConfig` names. Its vaults use the cheapest Argon2 setting, so tests stay
fast. `runtimeWithRelay(logLevel:, relay:)` also sends every Epicbox connection to the relay.

```dart
import 'package:lepic/lepic.dart';
import 'package:lepic/testing.dart';

final chain = MockChain(height: BigInt.one);
final runtime = chain.runtime(logLevel: LogLevel.info);

// Create a wallet on `runtime` from `testPhrase`, a phrase made for tests, then fund it:
chain.fund(
  mnemonic: testPhrase,
  chain: Chain.floonet,
  amount: BigInt.from(100000000),
  child: 0,
);
```

`fund` mines a plain output for key `m/0/0/<child>` of the wallet with that recovery phrase into
the tip block. Pass a phrase of a test wallet only.

| Call | Effect |
|---|---|
| `MockChain.setHeight`, `height` | moves the tip, reads it |
| `minePushed` | mines every posted transaction into the tip block |
| `poolPushed` | lists every posted transaction in the node's pool, until the next call |
| `pushedCount` | how many transactions wallets have posted |
| `mine(count:)` | mines `count` blocks above the tip; each takes what the pool holds |
| `refuseNextPush(refusal:)`, `refusePushes(refusal:)` | the next post, or every post until called with null, gets a `MockPushRefusal` in place of the node's answer |
| `spendOutput(commitment:)` | marks a chain output spent, as another wallet on the same phrase would |
| `expectInvalidPushes` | lets the node refuse an invalid push (a spent input) without the mock panicking when it is dropped; `spendOutput` calls it |
| `setKernelLookupsFailing(failing:)` | while on, every kernel lookup fails, so a refresh leaves payments for the next one and `skippedPayments` is above zero |
| `setNodeBehind(blocks:)`, `setNodePools(on_:)` | the node reports a tip `blocks` behind; whether the node keeps a pool |
| `loseNextPostReply` | the next post reaches the pool, but the wallet gets a connection error |
| `setNodeUnreachable`, `setNodeStalled` | node requests fail, or wait without an answer; `stalledNodeCalls` counts the waiting ones |
| `setNodeReadyForTxs` | what the node answers to `ready_for_txs`; `null` answers as a node that does not know the method |
| `panicOnNextNodeCall` | the next node request panics inside the engine operation |
| `MockRelay.setRefusing`, `pending(address:)` | new connections fail; messages for an address that no wallet acknowledged |
| `MockStockPeer.send`, `returnMessages`, `address` | the peer posts text to an address; sends back every message waiting for it, unchanged; its address |

### Running the package's tests

`tool/lepic.sh test` builds the scripted-node library from the pinned LEPIC into `test_native/`,
which the build hook bundles through the `native_dir` user define in `pubspec.yaml`, then runs
`flutter test`. Arguments pass through to `flutter test`:

```sh
tool/lepic.sh sync                               # once: LEPIC at the pin in third_party/lepic
tool/lepic.sh test                               # all host tests
tool/lepic.sh test test/wallet_test.dart         # one file
```

The command refuses to run when the LEPIC checkout is not at the commit in `lepic.rev` or has local
changes. `LEPIC_DIR` names another checkout. `test/hook_test.dart` runs the build hook on
stand-in files and needs no native library.

Other checks:

```sh
tool/lepic.sh check              # both bridge halves match what the pinned LEPIC generates
flutter analyze
tool/lepic.sh emulator-test      # the device test on an attached Android device or emulator
```

`emulator-test` builds the scripted-node library for the device's ABI (arm64-v8a, armeabi-v7a or
x86_64), then runs `integration_test` in `emulator_test/`, an app without a UI. With several
devices attached, pass the serial: `tool/lepic.sh emulator-test <serial>`.

### Against a local chain

`test/interop_test.dart` runs the binding against a reference node, an Epicbox relay and an
`epic-wallet` funder that run in Docker. LEPIC's `interop/acceptance` starts them
([requirements](https://github.com/BTLabsUK/lepic/blob/main/interop/README.md#requirements)).
The test funds a wallet from the funder over Epicbox and sends the coins back by slate file. It is
skipped unless `LEPIC_INTEROP=1`.

```sh
# In the LEPIC checkout the package uses: start the stack and keep it until Ctrl-C.
interop/acceptance/run.sh --stack-only

# In another terminal, in the lepic-flutter root:
LEPIC_INTEROP=1 tool/lepic.sh test test/interop_test.dart
```

The test reads the node URL, the API secret file, the relay and the slate exchange directory from
`interop/acceptance/chain.sh env` in that checkout, so the stack must run before the test starts.
The chain is a test chain on which `epic-wallet` derives mainnet Epicbox addresses, so the test
creates its wallet with `Chain.mainnet`.
