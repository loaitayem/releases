# App Releases

Official release binaries for all apps by [@loaitayem](https://github.com/loaitayem).

---

## Apps

| App | Platform | Status | Download |
|-----|----------|--------|----------|
| [SEC Filing Watch](https://secfilingwatch.com) | Android (APK) | Available | [Latest release](https://github.com/loaitayem/releases/releases/latest) |
| [SEC Filing Watch](https://secfilingwatch.com) | iOS (TestFlight) | Coming soon | — |
| Unseen | Android (APK) | Coming soon | — |
| Unseen | iOS (TestFlight) | Coming soon | — |

---

## Android — Sideloading an APK

1. On your Android phone, open the download link for the app below.
2. Tap the downloaded `.apk` file from your notifications or Downloads folder.
3. If prompted, enable **Install from unknown sources** for your browser in Settings.
4. Tap **Install**.

APKs are signed release builds served directly from this repo. Google Play Store listings are planned for the future.

---

## iOS — Installing via TestFlight

Apple does not allow sideloading outside the App Store except through **TestFlight** (Apple's official beta distribution programme, free for users):

1. Install **TestFlight** from the App Store on your iPhone — it's free.
2. Tap the **TestFlight beta link** for the app you want (listed in each release).
3. Tap **Accept** → **Install**. Done — no Mac, no cable needed.

App Store listings are planned for the future. TestFlight is the interim distribution method.

---

## Release naming convention

```
sec-filing-watch-v1.0.0.apk      # versioned Android build
sec-filing-watch-latest.apk      # symlink to latest (always current)
unseen-v1.0.0.apk
unseen-latest.apk
```

The permanent **latest download URL** pattern (always resolves to the newest release asset):

```
https://github.com/loaitayem/releases/releases/latest/download/{app}-latest.apk
```

---

## Adding a new release (for maintainers)

```bash
# Tag the release
git -C <app-repo> tag v1.2.3
git -C <app-repo> push origin v1.2.3

# Upload the APK to this repo's GitHub Releases
gh release create v{app}-{version} \
  --repo loaitayem/releases \
  --title "{App} v{version}" \
  --notes "Release notes here" \
  {app}-v{version}.apk#{app}-v{version}.apk \
  {app}-latest.apk#{app}-latest.apk      # overwrite latest asset
```

> **Note:** To keep the `latest/download/` URL working, always upload both the versioned file
> and overwrite `{app}-latest.apk` in every release. GitHub resolves
> `releases/latest/download/X` to the most recent release that contains asset `X`.
