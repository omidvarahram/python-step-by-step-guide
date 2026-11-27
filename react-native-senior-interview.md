# Senior React Native Engineer — Interview Guide

**Focus:** Native architecture, production delivery, secure WebView integration and regulated banking environments.

## 1. React Native internal architecture

**Question:** Explain what happens under the hood when React Native runs on iOS or Android. Is it compiled into native code? Does it use a browser engine? How does a React component become a native UI element?

**Expected answer:**
- Metro transforms and bundles JavaScript/TypeScript; Hermes typically executes precompiled bytecode in release builds.
- Standard React Native components render native platform views, not HTML in a browser.
- Fabric is the modern rendering system; JSI enables JavaScript/C++ interoperability; TurboModules expose native capabilities.
- Explain the legacy Bridge versus the New Architecture and distinguish native binary compilation from JavaScript execution.

**Follow-up:** What happens internally when a user presses a button and updates component state?

## 2. Native application foundation without Expo

**Question:** How would you establish native iOS and Android foundations from scratch, integrate React Native and load the JavaScript application without Expo?

**Expected answer:**
- React Native Community CLI or integration into an existing native application.
- Xcode, CocoaPods, Swift/Objective-C; Android Studio, Gradle, Kotlin/Java.
- Native lifecycle, entry points, React Native host/runtime and root view initialisation.
- Metro configuration, JavaScript entry point and AppRegistry registration.
- Debug loading from Metro versus bundled release assets.
- Native dependency autolinking, build configurations and environment management.

**Follow-up:** How would you integrate React Native into an existing native banking app with native authentication and navigation?

## 3. Production builds and deployment

**Question:** Walk through the process from Git repository to production release on Apple App Store and Google Play, including CI/CD.

**Expected answer:**
- JavaScript bundling and Hermes bytecode generation.
- Android release signing, keystores and AABs; iOS certificates, provisioning profiles, signing and entitlements.
- Xcode archiving, App Store Connect, TestFlight and Google Play testing tracks.
- Environment-specific configurations, application versions and build numbers.
- R8/ProGuard, native symbols, crash reporting and source maps.
- Secure CI/CD credentials, phased/staged rollouts and release approvals.

**Follow-up:** How would you investigate a crash that occurs only in production release builds?

## 4. App Store and Google Play compliance

**Question:** What technical, security, privacy and non-functional requirements must be satisfied before publishing a React Native application?

**Expected answer:**
- Application identifiers, signing, icons (including the 1024 × 1024 iOS marketing icon), screenshots, descriptions, metadata and age ratings.
- Privacy policy, data collection declarations, Apple privacy manifests and required-reason APIs where applicable.
- Permission usage descriptions, App Tracking Transparency where applicable, encryption/export compliance declarations.
- Account deletion requirements where applicable and reviewer access to authenticated functionality.
- Supported SDK/target API requirements, accessibility, stability and platform guidelines.

**Follow-up:** Why might Apple reject an application that works perfectly from a functional perspective?

**Interviewer note:** Store requirements change; assess practical knowledge and ability to verify current requirements rather than memorisation of every dimension or deadline.

## 5. Secure WebView integration

**Question:** Our React Native host runs multiple web-based MiniApps inside WebViews. How would you design secure bidirectional communication between the host and web applications?

**Expected answer:**
- react-native-webview, window.ReactNativeWebView.postMessage(), onMessage and native-to-web communication.
- Structured, versioned protocol; schema validation; correlation IDs for request-response communication.
- Restrict navigation to trusted origins; do not trust self-reported origins or message payloads.
- Authorise privileged operations independently; use least privilege and replay protection where appropriate.
- Avoid arbitrary JavaScript execution and credential exposure; manage WebView lifecycle and session cleanup.

**Follow-up:** If a malicious website is loaded, how would you prevent it from invoking sensitive native capabilities?

**Interviewer note:** onMessage alone does not establish trust.

## 6. JavaScript runtime and browser APIs

**Question:** What happens when migrating a React web application that relies on window, document, localStorage, cookies and browser events into React Native? How would you provide equivalent functionality?

| Browser API | React Native approach |
|---|---|
| window.innerWidth | useWindowDimensions / Dimensions |
| document / DOM | Native components, refs and layout APIs |
| localStorage | AsyncStorage or another persistence library |
| Sensitive storage | Keychain / Android Keystore-backed storage |
| window.location | Linking and navigation libraries |
| Browser focus events | AppState and navigation lifecycle |
| navigator.onLine | NetInfo |
| window.postMessage | Explicit messaging/event mechanisms, depending on context |
| Browser cookies | Explicit cookie/session management |

Some browser-like globals exist, but React Native does not provide a conventional browser DOM.

**Follow-up:** How would you design a shared TypeScript SDK for web and React Native without direct browser API dependencies? Look for dependency injection, platform adapters and interfaces.

## 7. Native modules and bridges

**Question:** A required platform-specific security capability is not supported by an existing library. How would you implement it natively and expose it to JavaScript?

**Expected answer:**
- Swift/Objective-C on iOS and Kotlin/Java on Android.
- Native module registration, TurboModules, Codegen and typed interfaces.
- JSI versus legacy Bridge; synchronous versus asynchronous operations.
- Native-to-JavaScript events, thread safety, lifecycle, error handling and cross-platform testing.

**Follow-up:** When would you implement functionality natively instead of entirely in TypeScript?

## 8. Mobile banking application security

**Question:** How would you secure a React Native banking application, its authentication, local data and backend communications?

**Expected answer:**
- Keychain/Keystore-backed storage; avoid sensitive data in AsyncStorage.
- OAuth 2.0/OIDC with PKCE, secure token lifecycle and refresh, secure logout and session invalidation.
- TLS and certificate pinning where justified, including rotation/recovery strategies.
- Biometrics, device attestation and application integrity; root/jailbreak detection as supplementary controls.
- Sensitive logging protection, dependency vulnerability scanning and no embedded secrets in JavaScript bundles or environment variables.

**Follow-up:** If an attacker extracts the production JavaScript bundle, what can they obtain and how would you minimise the impact?

## 9. Performance, threading and memory

**Question:** A production app experiences slow navigation, dropped frames, increasing memory consumption and crashes. How would you investigate and resolve these issues?

**Expected answer:**
- JavaScript versus native UI threads, Fabric scheduling and JavaScript thread blocking.
- Unnecessary React re-renders, list virtualisation, image caching/decoding.
- Native memory versus JavaScript heap; WebView memory; subscription cleanup.
- Hermes profiling, React Native DevTools, Xcode Instruments and Android Studio Profiler.
- Measure using production-like builds.

**Follow-up:** If the JavaScript thread is blocked, can native scrolling and animations continue? Under what circumstances?

## 10. Application lifecycle and enterprise architecture

**Question:** How would you architect a large-scale React Native application used by multiple teams, supporting native screens, WebView MiniApps, shared UI, authentication and multiple environments?

**Expected answer:**
- Modular architecture, shared UI library, platform-independent TypeScript SDK and native capability abstractions.
- Centralised authentication/session management and secure event bus.
- Native/JS lifecycle, foreground/background state, deep linking and universal links.
- Runtime configuration, feature flags, dependency versioning and backward compatibility.
- Unit, integration and E2E testing; observability, crash reporting, independent package publishing and CI/CD.
- Compatibility between native binaries and JavaScript updates.

**Follow-up:** How would you handle a JavaScript update that requires a native module absent from the installed binary?

## 11. Expo versus bare React Native in regulated banking

**Question:** Would you recommend Expo or bare React Native for a production banking application with strict security, compliance and operational requirements? Explain the risks, limitations, trade-offs and mitigations.

| Area | Risks and considerations |
|---|---|
| Native control | Granular control of native configuration, lifecycle and builds |
| Security integration | Proprietary banking SDKs, pinning, attestation, fraud detection and biometrics |
| Dependencies | Expo release cycles and React Native compatibility |
| Build infrastructure | EAS cloud services may require vendor security assessment |
| Signing credentials | Governance of certificates, profiles and keystores |
| OTA updates | Signing, approvals, auditability, compatibility and rollback |
| Data sovereignty | Processing/storage of source, artefacts, credentials and metadata |
| Supply chain | Vulnerability management and SBOM requirements |
| Native customisation | Custom modules, config plugins and generated native projects |
| Compliance | Internal policies and applicable APRA CPS 234/CPS 230 obligations |
| Operational independence | Ability to build, deploy and troubleshoot without external providers |

**Follow-ups:**
- What is the difference between Expo Go, development builds, Prebuild and EAS?
- Can Expo libraries be used without Expo cloud infrastructure?
- Can a proprietary native banking SDK be integrated?
- How would you prevent unauthorised OTA updates?
- Can builds and signing occur entirely within bank-controlled CI/CD?
- How would you handle an urgent native security patch incompatible with the current Expo SDK?

**Strong candidate:** Expo is not inherently insecure; Expo Go is not representative of production builds; cloud services are optional. Bare React Native provides direct native project ownership but adds maintenance responsibilities. Decisions should be based on threat modelling, governance and operational independence.

**Red flags:** Claims Expo cannot generate native production apps, requires cloud builds, or that bare React Native is automatically secure; ignores OTA governance or selects Expo solely for convenience.

## Evaluation scorecard

Score each area from 0–5. Weighted points = score / 5 × weight.

| Area | Weight | Score (0–5) | Weighted points |
|---|---:|---:|---:|
| Internal architecture | 15% | | |
| Native foundation | 15% | | |
| Production deployment | 10% | | |
| Store compliance | 5% | | |
| Secure WebView | 15% | | |
| JavaScript runtime | 5% | | |
| Native modules | 10% | | |
| Application security | 10% | | |
| Performance | 3% | | |
| Enterprise architecture | 2% | | |
| Expo trade-offs | 10% | | |
| **Total** | **100%** | | |

| Score | Competency |
|---:|---|
| 0 | No knowledge |
| 1 | Recognises terminology |
| 2 | Theoretical understanding |
| 3 | Practical implementation experience |
| 4 | Production experience and trade-off awareness |
| 5 | Deep expertise, troubleshooting and architectural judgement |

Suggested thresholds: 85–100 strong senior; 70–84 senior candidate; 55–69 borderline/mid-level; below 55 below senior threshold. These are proposed criteria, not validated industry benchmarks.

Mandatory competency gates: questions 1, 2, 5 and 8; question 11 is also important for banking roles.

## General red flags

- Believes React Native renders standard UI in a WebView or compiles all JavaScript directly into Swift/Kotlin.
- Cannot explain release bundle loading, native build tools, signing or provisioning.
- Stores sensitive tokens in AsyncStorage without considering security.
- Trusts every WebView message.
- Assumes a full browser environment exists in React Native.
- Cannot distinguish JavaScript performance issues from native performance issues.
- Cannot explain concrete production incidents or trade-offs from personal experience.

