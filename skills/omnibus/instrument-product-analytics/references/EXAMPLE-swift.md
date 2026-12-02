# PostHog swift Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/swift

---

## README.md

# PostHog Swift (iOS and macOS) example

This is a [SwiftUI](https://developer.apple.com/xcode/swiftui/) example demonstrating PostHog integration with product analytics, screen tracking, error tracking, and user identification. The app targets both iOS and macOS using `NavigationSplitView`.

## Features

- **Product analytics**: Track user events and behaviors
- **Screen tracking**: Track SwiftUI screens with `.postHogScreenView(...)`
- **Error tracking**: Capture uncaught crashes automatically and report handled errors via `captureException`
- **User identification**: Associate events with a persisted UUID on login and session restore
- **Multi-platform**: Runs on iOS, iPadOS, macOS, and visionOS

## Getting started

### 1. Add the PostHog dependency

The Xcode project already includes the PostHog iOS SDK via Swift Package Manager. When you open the project, Xcode resolves the package automatically.

To add it manually to a new project: File > Add Package Dependencies > enter `https://github.com/PostHog/posthog-ios`.

### 2. Set your PostHog project token

Open `BurritoConsiderationClient/BurritoConsiderationClientApp.swift` and set `posthogProjectToken` to your `"phc_..."` project token from your [PostHog project settings](https://app.posthog.com/project/settings).

The PostHog project token is a **public client-side key** designed to ship in the app binary, so setting it directly in code is safe and is the recommended approach for iOS distribution. Until configured, `posthogProjectToken` stays `nil` so unconfigured builds log a debug error and skip `PostHogSDK.shared.setup` rather than initializing with a placeholder string.

> **Don't rely on Xcode scheme environment variables as the only source.** Scheme environment variables are injected only when launching from Xcode (debug and simulator), and they are **absent** in Archive and Release builds (TestFlight, App Store). Treat `ProcessInfo.processInfo.environment["POSTHOG_PROJECT_TOKEN"]` only as an optional local override over a value that ships in the binary, and never force-unwrap or `fatalError` when unset.

### 3. Build and run

Open `BurritoConsiderationClient.xcodeproj` in Xcode and run on an iOS Simulator or macOS.

## Project structure

```
BurritoConsiderationClient/
├── BurritoConsiderationClientApp.swift  # App entry point with conditional PostHog setup
├── ContentView.swift                    # NavigationSplitView with sidebar routing
├── UserState.swift                      # @Observable user state with UUID persistence and identify
├── LoginView.swift                      # Login form
├── DashboardView.swift                  # Welcome screen with .postHogScreenView("Dashboard")
├── BurritoView.swift                    # Burrito consideration with event capture
├── ProfileView.swift                    # Profile with journey progress and captureException
└── Assets.xcassets/                     # Asset catalog
```

## Key integration points

### PostHog initialization (BurritoConsiderationClientApp.swift)

```swift
import OSLog
import PostHog
import SwiftUI

// Set your "phc_..." project token here so it ships in the app binary per iOS best practice.
// Leave this nil until configured rather than passing a placeholder string to PostHogConfig.
private let posthogProjectToken: String? = nil
private let posthogHost = "https://us.i.posthog.com"

if let token = configuredToken, !token.isEmpty {
    let config = PostHogConfig(projectToken: token, host: host)
    config.captureApplicationLifecycleEvents = true
    config.errorTrackingConfig.autoCapture = true
    #if DEBUG
    config.debug = true
    #endif
    PostHogSDK.shared.setup(config)
} else {
    #if DEBUG
    Logger(subsystem: Bundle.main.bundleIdentifier ?? "BurritoConsiderationClient", category: "PostHog")
        .error("posthogProjectToken variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once posthogProjectToken is configured")
    #endif
}
```

### User identification (UserState.swift)

Identify with a stable `UUID` both on login and when restoring a persisted session from `UserDefaults`, keeping `username` in `userProperties`:

```swift
PostHogSDK.shared.identify(record.id, userProperties: [
    "username": record.username,
])

PostHogSDK.shared.capture("user_logged_in", properties: [
    "login_method": "username",
    "is_new_user": isNewUser,
])
```

### Screen view tracking (DashboardView.swift, BurritoView.swift, ProfileView.swift)

```swift
.postHogScreenView("Dashboard")
```

### Event tracking (BurritoView.swift)

```swift
PostHogSDK.shared.capture("burrito_considered", properties: [
    "total_considerations": count,
])
```

### Error tracking (ProfileView.swift)

```swift
PostHogSDK.shared.captureException(error)
```

### User logout (UserState.swift)

```swift
guard isLoggedIn else { return }
PostHogSDK.shared.capture("user_logged_out")
PostHogSDK.shared.reset()
```

## Learn more

- [PostHog iOS SDK Documentation](https://posthog.com/docs/libraries/ios)
- [PostHog Documentation](https://posthog.com/docs)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)

---

## BurritoConsiderationClient.xcodeproj/project.xcworkspace/contents.xcworkspacedata

```xcworkspacedata
<?xml version="1.0" encoding="UTF-8"?>
<Workspace
   version = "1.0">
   <FileRef
      location = "self:">
   </FileRef>
</Workspace>

```

---

## BurritoConsiderationClient.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved

```resolved
{
  "originHash" : "a2fc303e4b16c93c972ef2ddc4042cf91a9400e5d1639bc9740a80c0336cdd4e",
  "pins" : [
    {
      "identity" : "posthog-ios",
      "kind" : "remoteSourceControl",
      "location" : "https://github.com/PostHog/posthog-ios",
      "state" : {
        "revision" : "4a6940a043a452db3ff397874ab654a10e63a7c0",
        "version" : "4.0.2"
      }
    }
  ],
  "version" : 3
}

```

---

## BurritoConsiderationClient.xcodeproj/xcshareddata/xcschemes/BurritoConsiderationClient.xcscheme

```xcscheme
<?xml version="1.0" encoding="UTF-8"?>
<Scheme
   LastUpgradeVersion = "2630"
   version = "1.7">
   <BuildAction
      parallelizeBuildables = "YES"
      buildImplicitDependencies = "YES"
      buildArchitectures = "Automatic">
      <BuildActionEntries>
         <BuildActionEntry
            buildForTesting = "YES"
            buildForRunning = "YES"
            buildForProfiling = "YES"
            buildForArchiving = "YES"
            buildForAnalyzing = "YES">
            <BuildableReference
               BuildableIdentifier = "primary"
               BlueprintIdentifier = "1F6BD9732F3520A100189B0B"
               BuildableName = "BurritoConsiderationClient.app"
               BlueprintName = "BurritoConsiderationClient"
               ReferencedContainer = "container:BurritoConsiderationClient.xcodeproj">
            </BuildableReference>
         </BuildActionEntry>
      </BuildActionEntries>
   </BuildAction>
   <TestAction
      buildConfiguration = "Debug"
      selectedDebuggerIdentifier = "Xcode.DebuggerFoundation.Debugger.LLDB"
      selectedLauncherIdentifier = "Xcode.DebuggerFoundation.Launcher.LLDB"
      shouldUseLaunchSchemeArgsEnv = "YES"
      shouldAutocreateTestPlan = "YES">
   </TestAction>
   <LaunchAction
      buildConfiguration = "Debug"
      selectedDebuggerIdentifier = "Xcode.DebuggerFoundation.Debugger.LLDB"
      selectedLauncherIdentifier = "Xcode.DebuggerFoundation.Launcher.LLDB"
      launchStyle = "0"
      useCustomWorkingDirectory = "NO"
      ignoresPersistentStateOnLaunch = "NO"
      debugDocumentVersioning = "YES"
      debugServiceExtension = "internal"
      allowLocationSimulation = "YES">
      <BuildableProductRunnable
         runnableDebuggingMode = "0">
         <BuildableReference
            BuildableIdentifier = "primary"
            BlueprintIdentifier = "1F6BD9732F3520A100189B0B"
            BuildableName = "BurritoConsiderationClient.app"
            BlueprintName = "BurritoConsiderationClient"
            ReferencedContainer = "container:BurritoConsiderationClient.xcodeproj">
         </BuildableReference>
      </BuildableProductRunnable>
   </LaunchAction>
   <ProfileAction
      buildConfiguration = "Release"
      shouldUseLaunchSchemeArgsEnv = "YES"
      savedToolIdentifier = ""
      useCustomWorkingDirectory = "NO"
      debugDocumentVersioning = "YES">
      <BuildableProductRunnable
         runnableDebuggingMode = "0">
         <BuildableReference
            BuildableIdentifier = "primary"
            BlueprintIdentifier = "1F6BD9732F3520A100189B0B"
            BuildableName = "BurritoConsiderationClient.app"
            BlueprintName = "BurritoConsiderationClient"
            ReferencedContainer = "container:BurritoConsiderationClient.xcodeproj">
         </BuildableReference>
      </BuildableProductRunnable>
   </ProfileAction>
   <AnalyzeAction
      buildConfiguration = "Debug">
   </AnalyzeAction>
   <ArchiveAction
      buildConfiguration = "Release"
      revealArchiveInOrganizer = "YES">
   </ArchiveAction>
</Scheme>

```

---

## BurritoConsiderationClient/BurritoConsiderationClientApp.swift

```swift
//
//  BurritoConsiderationClientApp.swift
//  BurritoConsiderationClient
//
//  Created by Danilo Campos on 2/5/26.
//

import OSLog
import PostHog
import SwiftUI

// Set your "phc_..." project token here so it ships in the app binary per iOS best practice.
// Leave this nil until configured rather than passing a placeholder string to PostHogConfig.
private let posthogProjectToken: String? = nil
private let posthogHost = "https://us.i.posthog.com"

@main
struct BurritoConsiderationClientApp: App {
    @State private var userState: UserState

    init() {
        Self.configurePostHog()
        _userState = State(initialValue: UserState())
    }

    private static func configurePostHog() {
        let envToken = ProcessInfo.processInfo.environment["POSTHOG_PROJECT_TOKEN"]?
            .trimmingCharacters(in: .whitespacesAndNewlines)
        let configuredToken = (envToken?.isEmpty == false ? envToken : nil)
            ?? posthogProjectToken?.trimmingCharacters(in: .whitespacesAndNewlines)

        let envHost = ProcessInfo.processInfo.environment["POSTHOG_HOST"]?
            .trimmingCharacters(in: .whitespacesAndNewlines)
        let host = (envHost?.isEmpty == false ? envHost : nil) ?? posthogHost

        if let token = configuredToken, !token.isEmpty {
            let config = PostHogConfig(projectToken: token, host: host)
            config.captureApplicationLifecycleEvents = true
            config.errorTrackingConfig.autoCapture = true
            #if DEBUG
            config.debug = true
            #endif
            PostHogSDK.shared.setup(config)
        } else {
            #if DEBUG
            Logger(subsystem: Bundle.main.bundleIdentifier ?? "BurritoConsiderationClient", category: "PostHog")
                .error("posthogProjectToken variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once posthogProjectToken is configured")
            #endif
        }
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(userState)
        }
    }
}

```

---

## BurritoConsiderationClient/BurritoView.swift

```swift
//
//  BurritoView.swift
//  BurritoConsiderationClient
//

import SwiftUI
import PostHog

struct BurritoView: View {
    @Environment(UserState.self) private var userState
    @State private var showConfirmation = false

    var body: some View {
        VStack(spacing: 24) {
            Text("Take a moment to truly consider the potential of burritos.")
                .foregroundStyle(.secondary)
                .multilineTextAlignment(.center)

            Text("🌯")
                .font(.system(size: 80))

            Button("I Have Considered the Burrito Potential") {
                // Skip capture when no user is signed in rather than falling back to "unknown".
                guard userState.isLoggedIn else {
                    return
                }

                let count = userState.incrementBurritoConsiderations()

                // Keep PII like username out of event properties since identify sets person properties.
                PostHogSDK.shared.capture("burrito_considered", properties: [
                    "total_considerations": count,
                ])

                showConfirmation = true
                Task {
                    try? await Task.sleep(for: .seconds(2))
                    showConfirmation = false
                }
            }
            .buttonStyle(.borderedProminent)
            .controlSize(.large)

            if showConfirmation {
                Text("Thank you for your consideration! Count: \(userState.burritoConsiderations)")
                    .foregroundStyle(.green)
                    .transition(.opacity)
            }

            Text("Total considerations: \(userState.burritoConsiderations)")
                .font(.title2)
                .padding(.top)
        }
        .padding()
        .animation(.default, value: showConfirmation)
        .navigationTitle("Burrito Consideration Zone")
        .postHogScreenView("Burrito")
    }
}

```

---

## BurritoConsiderationClient/ContentView.swift

```swift
//
//  ContentView.swift
//  BurritoConsiderationClient
//
//  Created by Danilo Campos on 2/5/26.
//

import SwiftUI

enum Screen: CaseIterable, Identifiable {
    case dashboard, burrito, profile

    var id: Self { self }

    var title: String {
        switch self {
        case .dashboard: "Home"
        case .burrito: "Burrito"
        case .profile: "Profile"
        }
    }

    var icon: String {
        switch self {
        case .dashboard: "house"
        case .burrito: "fork.knife"
        case .profile: "person.circle"
        }
    }
}

struct ContentView: View {
    @Environment(UserState.self) private var userState
    @State private var selectedScreen: Screen? = .dashboard

    var body: some View {
        if userState.isLoggedIn {
            NavigationSplitView {
                List(Screen.allCases, selection: $selectedScreen) { screen in
                    Label(screen.title, systemImage: screen.icon)
                }
                .navigationTitle("Menu")
            } detail: {
                if let selectedScreen {
                    switch selectedScreen {
                    case .dashboard:
                        DashboardView()
                    case .burrito:
                        BurritoView()
                    case .profile:
                        ProfileView()
                    }
                } else {
                    Text("Select an item from the sidebar")
                        .foregroundStyle(.secondary)
                }
            }
        } else {
            NavigationStack {
                LoginView()
            }
        }
    }
}

```

---

## BurritoConsiderationClient/DashboardView.swift

```swift
//
//  DashboardView.swift
//  BurritoConsiderationClient
//

import SwiftUI
import PostHog

struct DashboardView: View {
    @Environment(UserState.self) private var userState

    var body: some View {
        VStack(spacing: 20) {
            if let username = userState.username {
                Text("Welcome back, \(username)!")
                    .font(.largeTitle)
                    .padding(.top, 40)
            }

            Text("You are logged in. Feel free to explore:")
                .foregroundStyle(.secondary)

            VStack(alignment: .leading, spacing: 12) {
                Label("Consider the potential of burritos", systemImage: "fork.knife")
                Label("View your profile and statistics", systemImage: "person.circle")
            }
            .padding()

            Spacer()
        }
        .padding()
        .navigationTitle("Home")
        .postHogScreenView("Dashboard")
    }
}

```

---

## BurritoConsiderationClient/LoginView.swift

```swift
//
//  LoginView.swift
//  BurritoConsiderationClient
//

import SwiftUI

struct LoginView: View {
    @Environment(UserState.self) private var userState
    @State private var username = ""
    @State private var password = ""
    @State private var showError = false

    private var hasBlankInput: Bool {
        username.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
            || password.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
    }

    var body: some View {
        Form {
            Section("Login") {
                TextField("Username", text: $username)
                    #if os(iOS)
                    .textInputAutocapitalization(.never)
                    #endif
                    .autocorrectionDisabled()

                SecureField("Password", text: $password)
            }

            Section {
                Button("Log In") {
                    if !userState.login(username: username, password: password) {
                        showError = true
                    }
                }
                .disabled(hasBlankInput)
            }
        }
        .formStyle(.grouped)
        .navigationTitle("Burrito Consideration")
        .alert("Login Failed", isPresented: $showError) {
            Button("OK", role: .cancel) { }
        } message: {
            Text("Please enter a valid username and password.")
        }
    }
}

```

---

## BurritoConsiderationClient/ProfileView.swift

```swift
//
//  ProfileView.swift
//  BurritoConsiderationClient
//

import SwiftUI
import PostHog

struct ProfileView: View {
    @Environment(UserState.self) private var userState

    private var journeyMessage: String {
        switch userState.burritoConsiderations {
        case 0:
            "You haven't considered any burritos yet. Visit the Burrito Consideration page to start!"
        case 1:
            "You've considered the burrito potential once. Keep going!"
        case 2...4:
            "You're getting the hang of burrito consideration!"
        case 5...9:
            "You're becoming a burrito consideration expert!"
        default:
            "You are a true burrito consideration master!"
        }
    }

    var body: some View {
        Form {
            Section("Your Information") {
                if let username = userState.username {
                    LabeledContent("Username", value: username)
                }
                LabeledContent("Burrito Considerations", value: "\(userState.burritoConsiderations)")
            }

            Section("Your Burrito Journey") {
                Text(journeyMessage)
            }

            Section("Diagnostics") {
                Button("Trigger Test Error") {
                    let error = NSError(
                        domain: "com.posthog.BurritoConsiderationClient",
                        code: 42,
                        userInfo: [NSLocalizedDescriptionKey: "Test error triggered by user"]
                    )

                    // Report exceptions with captureException and never attach PII like username.
                    PostHogSDK.shared.captureException(error)
                }
            }

            Section {
                Button("Log Out", role: .destructive) {
                    userState.logout()
                }
            }
        }
        .formStyle(.grouped)
        .navigationTitle("Profile")
        .postHogScreenView("Profile")
    }
}

```

---

## BurritoConsiderationClient/UserState.swift

```swift
//
//  UserState.swift
//  BurritoConsiderationClient
//

import Foundation
import PostHog

private struct StoredUser: Codable {
    let id: String
    var username: String
    var burritoConsiderations: Int
}

@Observable
class UserState {
    private static let usersStorageKey = "posthog_example_users"
    private static let currentUsernameKey = "posthog_example_current_username"

    var userId: String?
    var username: String?
    var burritoConsiderations: Int = 0

    var isLoggedIn: Bool {
        userId != nil && username != nil
    }

    init() {
        restoreSession()
    }

    private func restoreSession() {
        guard let savedUsername = UserDefaults.standard.string(forKey: Self.currentUsernameKey)?
            .trimmingCharacters(in: .whitespacesAndNewlines),
              !savedUsername.isEmpty
        else {
            return
        }

        let users = Self.loadStoredUsers()
        guard let stored = users[savedUsername.lowercased()] else {
            return
        }

        userId = stored.id
        username = stored.username
        burritoConsiderations = stored.burritoConsiderations

        // Re-identify restored sessions with the persisted UUID so events after relaunch match login.
        PostHogSDK.shared.identify(stored.id, userProperties: [
            "username": stored.username,
        ])
    }

    func login(username: String, password: String) -> Bool {
        let trimmedUsername = username.trimmingCharacters(in: .whitespacesAndNewlines)
        let trimmedPassword = password.trimmingCharacters(in: .whitespacesAndNewlines)

        // Reject blank credentials before persisting state or calling identify and capture,
        // rather than falling back to a shared placeholder identity.
        guard !trimmedUsername.isEmpty, !trimmedPassword.isEmpty else {
            return false
        }

        var users = Self.loadStoredUsers()
        let key = trimmedUsername.lowercased()
        let isNewUser = users[key] == nil
        var record = users[key] ?? StoredUser(
            id: UUID().uuidString,
            username: trimmedUsername,
            burritoConsiderations: 0
        )
        record.username = trimmedUsername
        users[key] = record
        Self.saveStoredUsers(users)
        UserDefaults.standard.set(trimmedUsername, forKey: Self.currentUsernameKey)

        self.userId = record.id
        self.username = record.username
        self.burritoConsiderations = record.burritoConsiderations

        // Identify with a stable UUID and pass username in person properties, never as distinctId.
        PostHogSDK.shared.identify(record.id, userProperties: [
            "username": record.username,
        ])

        // Keep PII like username out of capture event properties.
        PostHogSDK.shared.capture("user_logged_in", properties: [
            "login_method": "username",
            "is_new_user": isNewUser,
        ])

        return true
    }

    func incrementBurritoConsiderations() -> Int {
        guard let currentUsername = username else {
            return burritoConsiderations
        }

        burritoConsiderations += 1
        var users = Self.loadStoredUsers()
        let key = currentUsername.lowercased()
        if var record = users[key] {
            record.burritoConsiderations = burritoConsiderations
            users[key] = record
            Self.saveStoredUsers(users)
        }
        return burritoConsiderations
    }

    func logout() {
        guard isLoggedIn else {
            return
        }

        // Capture logout event before reset on an authenticated session.
        PostHogSDK.shared.capture("user_logged_out")
        PostHogSDK.shared.reset()

        UserDefaults.standard.removeObject(forKey: Self.currentUsernameKey)
        userId = nil
        username = nil
        burritoConsiderations = 0
    }

    private static func loadStoredUsers() -> [String: StoredUser] {
        guard let data = UserDefaults.standard.data(forKey: usersStorageKey),
              let decoded = try? JSONDecoder().decode([String: StoredUser].self, from: data)
        else {
            return [:]
        }
        return decoded
    }

    private static func saveStoredUsers(_ users: [String: StoredUser]) {
        guard let data = try? JSONEncoder().encode(users) else {
            return
        }
        UserDefaults.standard.set(data, forKey: usersStorageKey)
    }
}

```

---

