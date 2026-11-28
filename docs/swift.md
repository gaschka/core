# The engine in Swift

The iOS app uses nimbra-core as a Swift package, built from `crates/nimbra-ffi` with [UniFFI](https://mozilla.github.io/uniffi-rs). This page is how to depend on it, set it up, and which calls it has. [Building for iOS](../README.md#building-for-ios) has how the package is built.

## Depending on it

The iOS app ([ios](https://github.com/nimbra-mail/ios)) depends on the Swift package by this repo's URL, in
`project.yml`; SwiftPM takes the release's XCFramework by URL and checksum, without building Rust:

```yaml
packages:
  NimbraCore:
    url: https://github.com/nimbra-mail/core
    exactVersion: <version>
```

## Setting it up

In Swift:

```swift
import NimbraCore

let engine = try Engine(
    config: EngineConfig(googleClientId: googleId, googleClientSecret: nil, microsoftClientId: microsoftId),
    dataDir: applicationSupport.path,   // the app's own folders: there is no default
    cacheDir: caches.path,
    secrets: KeychainSecretStore()      // the app's Keychain, after first unlock, this device only
)
```

Every `Engine` method blocks (network, disk or Keychain): call it from a background task, never the main actor.
The generated types are `Sendable`. Sign-in runs in `ASWebAuthenticationSession`: `beginGoogleSignIn` (or
`beginMicrosoftSignIn`) gives the authorize URL (PKCE) for the app's custom-scheme redirect, and
`finishGoogleSignIn` takes the address the session came back to. An iOS Google client has no secret, and client
ids are passed in, never built in.

## The calls

The Swift API, by area (each `Engine` method says in its doc whether it goes to the network):

| Area | Calls |
| --- | --- |
| Setup | `Engine(config:dataDir:cacheDir:secrets:)`, `flush`, `useDnsResolver` (MX and TXT lookups through the system on iOS), `coreVersion` |
| Accounts | `accounts`, `setDefaultAccount`, `moveAccount`, `accountPhoto`, `keptAccountPhoto`, `begin`/`finishGoogleSignIn`, `begin`/`finishMicrosoftSignIn`, `cancelSignIn`, `knownServers`, `discoverServers`, `addImapAccount`, `updateImapPassword`, `removeAccount`, `isEmailAddress` |
| Mailboxes | `mailboxes`, `cachedThreads`, `refreshMailbox`, `loadMore`, `cachedAllInboxes`, `allInboxes`, `cachedEveryMailbox`, `everyMailbox`, `search`, `labels`, `counts`, `cachedCounts` |
| Reading | `readThread`, `cachedThread`, `brandLogo`, `downloadAttachment`, `fetchRemoteImage`, `parseMailto`, `unsubscribeAction` |
| Actions | `apply` (queued when offline), `undoAction`, `moveToInbox`, `moveToLabel`, `relabel`, label CRUD, `deleteThread`, `blockSender`, `unblockSender`, `blockedSenders` |
| Snooze | `snooze`, `snoozed`, `unsnooze`, `wakeDue`, `snoozeTimes`, `parseTime`, `dayTime` |
| Writing | `startAnswer`, `messageHtml`, `splitDraftHtml`, `textToHtml`, `saveDraft`, `saveToDrafts`, `draftForThread`, `deleteDraft`, `queueSend` then `OutgoingSend.deliver`/`undo`, `unsent`, `catchUp`, `scheduleSend`, `scheduledSends`, `cancelScheduled`, `sendDue`, `sendLaterTimes`, `suggestContacts`, `learnContacts` |
| Signatures | `signatures`, `addSignature`, `updateSignature`, `deleteSignature`, `setDefaultSignature` |
| Preferences | `preferences`, `setPreferences` (the shared `Settings`), `clearKeptMail` |
| Staying current | `checkForChanges` (what to notify about), `watch` (`ChangeWatch`), `checkIntervalSeconds`, `pendingWork` (the next deadline for a timer or background task), `badgeCount`, `markReadAfterMs` |
