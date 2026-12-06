---
name: mobile-app-tech-stack-detector
description: Find what an Android or iOS app file is built with. From direct download links to .apk, .aab, .xapk / .apks or .ipa files, returns the framework or game engine (Flutter, React Native, Expo, Unity with IL2CPP or Mono, Godot, .NET MAUI, Capacitor and more, 26 in all), the third-party SDKs inside (134 known, such as Firebase, AdMob, AppsFlyer, Sentry) with the evidence for each, plus app id, version, minimum and target OS, Android permissions and ABIs, and the iOS privacy manifest, URL schemes and usage descriptions. Use for checking a client's app before a quote or takeover, SDK and permission reviews of builds the user may audit, release checks of the user's own builds, or comparing apps the user is entitled to analyse. Runs Mobile App Tech Stack Detector, the pay-per-use Apify Actor datatoolsforall/mobile-app-tech-stack-detector, on the user's own Apify account (USD 0.01 per file analysed).
license: MIT
compatibility: Needs this plugin's MCP server (mcp.apify.com with Apify OAuth sign-in), or the standard Apify MCP server with call-actor, or the Apify CLI after apify login. Needs an Apify account.
metadata:
  author: Data Tools For All
  actor: datatoolsforall/mobile-app-tech-stack-detector
  disclosure: The author built this Actor and earns from paid runs.
---

# Mobile App Tech Stack Detector (APK, AAB, XAPK, IPA)

Reads the ZIP structure of each app file over HTTP Range requests and only the entries it needs: the file list, the manifest or `Info.plist`, the iOS privacy manifest and load commands and, with the deep scan, the class names. It matches them against a signature table (26 frameworks, 6 platform toolkits, 134 SDKs) and returns one row per file, with the evidence for every finding. It does not decrypt, execute, install or modify anything.

## When to use

- "What is this APK built with, Flutter or React Native?"
- "Which analytics and ads SDKs are in this IPA, and what is the evidence for each?"
- Agencies checking a client's existing app before a quote or a takeover.
- Security and privacy reviews of builds the user is asked to audit: SDKs, Android permissions, URL schemes, iOS usage descriptions and privacy-manifest declarations.
- Release checks of the user's own builds: a debug SDK left in, the right ad network present, which ABIs ship.

## When not to use

- The user has only an app name or a Google Play / App Store link: this tool needs a direct link to the file itself and does not search or download from the stores. A store or download page gives a free `NOT_A_ZIP` row.
- Files the user does not own and is not entitled to analyse.
- The user needs code behaviour, network traffic or what data an SDK really sends: this tool reports what is packaged, not what runs.
- Proving an SDK is absent: "not found" means no signature matched, not "not used". Obfuscated Android apps and App Store encrypted iOS executables hide some SDKs.
- A file the user can already open locally with Android Studio's APK Analyzer or a ZIP tool, when one quick look is all they need.

## Tools

1. This plugin's MCP server exposes the Actor as its own tool, named `datatoolsforall--mobile-app-tech-stack-detector` (your client may add a prefix, for example `mcp__plugin_datatoolsforall_dtfa__...` in Claude Code). Loading it also loads `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run`.
2. If only the standard Apify MCP server is connected, use `call-actor` with `actor: "datatoolsforall/mobile-app-tech-stack-detector"`, the same `input`, and `callOptions: { "maxTotalChargeUsd": <cap> }`.

The Actor tool waits up to `waitSecs` seconds (default 30, maximum 45) and then returns the run status and a `nextStep`. Most runs finish within that wait. If not, call `get-actor-run` with its `runId` and `waitSecs: 45` until the status is SUCCEEDED, FAILED, ABORTED or TIMED-OUT, and never start a second run for the same request. Read rows with `get-dataset-items`.

## Cost and guardrails (billed to the user's Apify account)

- USD 0.01 per file analysed (`app-analyzed`). Every error row is free. Plus a start fee of USD 0.00005 per run.
- Cost = number of URLs in `fileUrls` x 0.01 at most. Duplicate URLs are analysed once.
- There is no separate result cap: the URL list is the cap. Pass only the files the user asked about.
- If the estimate is above about USD 1 (more than 100 files), tell the user and wait for a yes.
- With `call-actor` or the API, set `maxTotalChargeUsd` (at least USD 0.02). A file is started only while that cap covers it; files not started are not charged.
- One run per request. Do not re-run a successful run to "double check".

## Input fields

Required: `fileUrls`.

| Field | Type | Default | Notes |
|---|---|---|---|
| `fileUrls` | array of URL strings (1 to 1,000) | none | Direct links to `.apk`, `.aab`, `.xapk` / `.apks` or `.ipa` files: a GitHub release asset, a signed S3, Google Cloud Storage or Azure link, or a file on the user's server. The link must download the file, not open a web page. The type is recognised from the contents, not the name. |
| `deepScan` | boolean | true | Reads class names (Android `classes*.dex`, iOS Objective-C and Swift names in the main executable) to find more SDKs. On the author's 14 test files: 54 SDK entries with it, 38 without. Off downloads less. |
| `maxDownloadMbPerFile` | integer 1 to 4,096 | 200 | Upper limit downloaded per file. With Range support, parts past it are skipped and listed in `warnings`. Without Range support, a larger file gives a free `TOO_LARGE` row. |
| `requestTimeoutSecs` | integer 5 to 300 | 60 | Wait for a server to answer, and the longest pause during a download. Failed requests retry up to 3 times. |
| `maxConcurrency` | integer 1 to 8 | 2 | Files read in parallel. At most 2 requests go to one host at a time. |

Minimal input: `{"fileUrls": ["https://example.com/app.apk"]}` (at most USD 0.01).

## Output fields (one dataset row per file)

`url`, `fileName`, `platform` (`android` or `ios`), `packaging` (`apk`, `split-apk`, `aab`, `xapk`, `apks`, `apk-set` or `ipa`), `fileSizeBytes`, `bytesFetched`, `bytesFetchedPercent`, `rangeRequestsUsed`, `downloadMode` (`range` or `full`), `appId`, `appName`, `versionName`, `versionCode`, `buildNumber`, `minOs`, `targetOs`, `minSdkVersion`, `targetSdkVersion`, `compileSdkVersion`, `minimumOsVersion`, `sdkVersion`, `framework`, `frameworkVariant`, `frameworkKind`, `frameworkEvidence`, `otherFrameworks` (`[{name, kind, variant, evidence}]`), `nativeToolkits` (`[{name, evidence}]`), `sdks` (`[{id, name, vendor, category, evidence}]`), `sdkCount`, `sdkCategories`, `classScan` (`complete`, `incomplete`, `skipped` or `not possible`), `warnings`, `analyzedAt`, `error`, `errorCode`.

Android only: `permissions`, `nativeAbis`, `isSplitApk`, `splitName`, `requiresSplits`, `containedApks`, `bundleModules`, `debuggable`, `customUrlSchemes`. iOS only: `embeddedFrameworks`, `appExtensions`, `privacyManifest`, `urlSchemes`, `queriedUrlSchemes`, `usageDescriptions` (`[{key, text}]`), `allowsArbitraryLoads`, `linkedSystemFrameworks`, `binaryEncrypted`.

Every row has all keys; values that do not apply are `null` or an empty list. The run's key-value store has a `SUMMARY` record (read it with `get-key-value-store-record`, key `SUMMARY`) with each file's outcome, bytes fetched, file size, Range requests and duration, plus run totals.

How to present results: app name and id, platform, version, `framework` (with `frameworkVariant`), then the SDKs grouped by `category`, with the `evidence` when the user asks why. Say when `classScan` is not `complete`: the SDK list may then be shorter than what ships. For `binaryEncrypted: true`, say statically linked SDKs can be missed. For a single split APK, say it holds only part of the app (a warning says so) and suggest the XAPK / APKS or the base APK.

## Errors and what to do

All error rows are free. `errorCode` values: `NOT_FOUND`, `BLOCKED`, `HTTP_ERROR`, `DNS_NOT_FOUND`, `TIMEOUT`, `FETCH_FAILED`, `RANGE_IGNORED`, `TOO_LARGE`, `FETCH_LIMIT`, `NOT_A_ZIP`, `TRUNCATED`, `CORRUPT_ARCHIVE`, `UNSUPPORTED_FILE`, `UNSUPPORTED_COMPRESSION`, `ENCRYPTED_ENTRY`, `INTERNAL_ERROR`.

- `NOT_FOUND` (404 / 410), `BLOCKED` (401 / 403, often an expired signed link): ask the user for a fresh, working link.
- `NOT_A_ZIP`: the link opened a web page, not the file. Ask for the direct download link.
- `UNSUPPORTED_FILE`: a ZIP archive, but not an app package.
- `TOO_LARGE`, `FETCH_LIMIT`: the file or a needed part is over `maxDownloadMbPerFile`. Offer one retry with a higher limit; without Range support the whole file is downloaded.
- `TIMEOUT`, `FETCH_FAILED`, `DNS_NOT_FOUND`, `HTTP_ERROR`, `RANGE_IGNORED`: the host failed or the link is wrong. Check the link with the user; one later retry is reasonable.
- `TRUNCATED`, `CORRUPT_ARCHIVE`, `UNSUPPORTED_COMPRESSION`, `ENCRYPTED_ENTRY`: the file is damaged or cannot be decoded. Report it; do not retry in a loop.
- `INTERNAL_ERROR`: a bug in the Actor. Report it and point the user to the Actor's Issues tab on Apify.

If every file fails, the run is marked as failed.

## Example prompts

- "Which framework and SDKs does this APK use? https://github.com/localsend/localsend/releases/download/v1.19.0/LocalSend-1.19.0-android-arm64v8.apk" -> `{"fileUrls": ["https://github.com/localsend/localsend/releases/download/v1.19.0/LocalSend-1.19.0-android-arm64v8.apk"]}` (at most USD 0.01).
- "Compare the tech stack of our Android and iOS release builds." -> `{"fileUrls": ["<signed link to the .aab>", "<signed link to the .ipa>"]}` (at most USD 0.02).
- "Quick check of the permissions and ABIs in these 40 nightly APKs, no SDK list needed." -> `{"fileUrls": [...40 links...], "deepScan": false}` (at most USD 0.40).

Out of scope: "What SDKs does the Instagram app use?" with no file link. This tool does not fetch apps from the stores; ask the user for a file they are entitled to analyse.
