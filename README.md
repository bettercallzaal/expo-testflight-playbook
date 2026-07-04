# Expo to TestFlight in One Day

A field-tested playbook for getting an Expo (React Native) app from working-in-simulator to installable-by-teammates on TestFlight - written after shipping a real app through 7 builds in a single day (2026-07-03). Every gotcha here cost us a build so it does not have to cost you one.

Timeline that is actually achievable: Apple enrollment payment in the morning, teammates installing from TestFlight the same evening.

## Phase 0 - Accounts (the only genuinely slow part)

1. **Apple Developer Program** - enroll at developer.apple.com/enroll from a desktop browser (the iPhone Developer app is NOT required for US individual enrollment).
   - Choose **Individual** ($99/yr): activates same-day in most cases. Organization accounts need a legal entity plus a D-U-N-S number (1-2 weeks) - convert later via Apple support if you need the company name as seller.
   - Your Apple ID must have two-factor authentication enabled or enrollment refuses.
2. **Expo account** (free tier is enough - it covered 5 cloud builds in one day for us) then `npx eas-cli login`.
   - Login opens a browser flow and needs a real TTY. It will fail inside non-interactive shells and some IDE-embedded terminals.

## Phase 1 - Project wiring

```jsonc
// app.json (expo section) - the fields that matter
{
  "ios": {
    "bundleIdentifier": "com.yourorg.yourapp",
    "infoPlist": {
      // Without this, EVERY TestFlight build waits on a manual export-compliance
      // question in App Store Connect. false = standard HTTPS only.
      "ITSAppUsesNonExemptEncryption": false
    }
  }
}
```

```jsonc
// eas.json
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "production": {
      "autoIncrement": true,
      // CRITICAL: EAS uploads your project respecting .gitignore. Your
      // gitignored .env.local NEVER reaches the cloud builder, so any
      // EXPO_PUBLIC_* config silently disappears from release builds.
      // Bake public-safe values here (they ship in the client bundle anyway).
      "env": {
        "EXPO_PUBLIC_API_URL": "https://api.example.com"
      }
    }
  },
  "submit": {
    "production": {
      "ios": {
        // Numeric Apple ID from App Store Connect -> App Information.
        // With this set, submits are fully non-interactive after the first one.
        "ascAppId": "0000000000"
      }
    }
  }
}
```

Link the project: `npx eas-cli init`. The slug in app.json must match the EAS project - if you pre-created a project in the Expo dashboard under a different name, it is easier to `eas init --non-interactive --force` (creates a matching project) than to rename your app.

Run `npx expo-doctor` until it is clean and `npx expo install --fix` to align dependency versions with your SDK - version drift is a classic source of cloud-build-only failures.

## Phase 2 - First build (interactive, once ever)

```bash
npx eas-cli build -p ios --profile production
```

Run this in a real terminal. It will:
1. Ask for your Apple ID + password + 2FA code (password goes to Apple, stored in your local keychain, not on Expo servers)
2. Offer to generate the distribution certificate - yes
3. Offer to generate the provisioning profile - yes
4. Offer to set up push notifications key - yes if you will ever push
5. Register the bundle id and upload to the cloud builder

All credentials land on Expo's servers. **Every subsequent build is:**

```bash
npx eas-cli build -p ios --profile production --non-interactive --no-wait
```

Compile time: 12-20 min on the free tier.

## Phase 3 - First submit (interactive, once ever)

```bash
npx eas-cli submit -p ios --latest
```

The first run creates the App Store Connect app record and an EAS-managed ASC API key. After that (with `ascAppId` in eas.json):

```bash
npx eas-cli submit -p ios --id <build-id> --non-interactive --wait
```

Apple processes the binary for 5-60 minutes, then it appears in TestFlight. The full automated loop - code change to installable on a phone - is 35-45 minutes.

## Phase 4 - Testers

- **Internal testing (your team): instant, no review.** Catch: internal testers must be members of your App Store Connect team. Users and Access -> invite with the **Developer** role -> they accept -> add them to a TestFlight Internal Testing group. Invites land in minutes.
- **External testing (wide beta):** up to 10,000 by email, but the first build needs Beta App Review (~24-48h). Save it for when you actually need strangers.
- TestFlight on the tester's phone must be signed into the SAME Apple ID the invite went to.

## The four native-vs-web bugs that each cost us a build

Our web E2E suite was fully green while every one of these was broken on device. **Ship to a phone early.**

### 1. React Native fetch cannot read file:// URIs

`fetch(fileUri).then(r => r.blob())` works on web (pickers return blob: URLs) and fails instantly on device. For uploads from a document picker:

```ts
import { Platform } from 'react-native'
import * as FileSystem from 'expo-file-system/legacy'

if (Platform.OS === 'web') {
  const blob = await fetch(fileUri).then((r) => r.blob())
  await fetch(uploadUrl, { method: 'PUT', headers: { 'Content-Type': mime }, body: blob })
} else {
  await FileSystem.uploadAsync(uploadUrl, fileUri, {
    httpMethod: 'PUT',
    headers: { 'Content-Type': mime },
    uploadType: FileSystem.FileSystemUploadType.BINARY_CONTENT,
  })
}
```

### 2. Press handlers that work on web and are dead on iOS

Mixing React Native's `Pressable` around styled-system components (Tamagui in our case) produced taps that fired on web and did nothing on device. Rule: use ONE press mechanism app-wide - whatever your working buttons already use - and route every tappable surface through it.

### 3. Auth deep links rejected ("requested path is invalid")

Web-configured Supabase (or any OAuth/magic-link provider) has no idea about your app scheme. Allowlist it: Supabase -> Authentication -> URL Configuration -> Redirect URLs -> add `yourscheme://**`. Old emails keep the rejected URL - always request a fresh link after changing config.

### 4. CORS only bites the web build

Native fetch has no CORS. Your backend can work perfectly from the app and be completely unreachable from the web preview. If a web build shares the backend, add CORS headers to the API AND a CORS policy to your S3/R2 bucket for presigned uploads.

## Debugging tip that paid for itself

Put the raw error text in the failure UI during beta:

```ts
return `Something went wrong. [${raw.slice(0, 140)}]`
```

Every tester screenshot becomes a diagnosable bug report instead of "it broke".

## Release checklist (copy this)

- [ ] Apple Developer active, 2FA on
- [ ] `eas-cli login` in a real terminal
- [ ] bundle id + `ITSAppUsesNonExemptEncryption: false` in app.json
- [ ] public env baked into eas.json production profile
- [ ] `expo-doctor` clean, `expo install --fix` run
- [ ] first build interactive (cert + profile + push key)
- [ ] first submit interactive (ASC record + API key), then `ascAppId` into eas.json
- [ ] internal testers via Users and Access (Developer role)
- [ ] tested ON DEVICE: file uploads, every tappable surface, auth deep links
- [ ] error UI prints the underlying failure reason

## License

MIT
