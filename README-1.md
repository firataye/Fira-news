# Netsa Tech Android App

A native Android app written in Kotlin with Jetpack Compose. It shows posts from Firebase. It has no HTML screens and no WebView.

## 1. What the app can do

| Feature | How it works |
|---|---|
| Post list | Reads `shikelaNews` and `newNews`, newest first |
| Images | Loads each post image from its link |
| Search | Searches title, text and post code inside the open tab |
| Tabs | Home, Jobs, Tech, Social, More |
| Post screen | Title, image, full text, and an "Open link" button |
| Refresh | Loads the posts again |
| About and Terms | Stored inside the app, work offline |
| Privacy | Loaded from Firebase |

## 2. Project files

```
NetsaTech-Kotlin.zip
├── settings.gradle.kts        project name and download sources
├── build.gradle.kts           Android and Kotlin tool versions
├── gradle.properties          build settings
└── app/
    ├── build.gradle.kts       app ID, version, libraries
    └── src/main/
        ├── AndroidManifest.xml    app name, icon, permissions
        ├── java/com/netsatech/app/
        │   ├── MainActivity.kt    all screens and design
        │   └── Data.kt            Firebase loading
        ├── assets/
        │   ├── about.txt
        │   └── terms.txt
        └── res/drawable-nodpi/
            └── logo.png           app icon

.github/workflows/build-apk.yml    builds the APK (in the repository, not in the zip)
```

## 3. Build the APK

1. Upload `NetsaTech-Kotlin.zip` to the main page of your GitHub repository.
2. Make sure `.github/workflows/build-apk.yml` exists.
3. Open **Actions → Build APK**. A build starts after every commit. You can also press **Run workflow**.
4. When the check is green, open the run and download **NetsaTech-APK**.
5. Unzip it and install the APK on your phone. Allow installing from unknown apps if Android asks.

## 4. How to update the app

**Important:** the workflow unzips `NetsaTech-Kotlin.zip` over the repository files. While the zip is in the repository, changes you make to the same files outside the zip are replaced during the build.

Choose one way:

- **Zip way:** unzip on your device, edit, zip again with the same name and the same folder layout, and upload.
- **Normal way (better):** upload the unzipped files and folders to GitHub, then delete the zip. After that you can edit any file directly on GitHub.

In the zip, `settings.gradle.kts` must be at the top level, not inside another folder.

**Uninstall first:** each GitHub build signs the test APK with a new temporary key. Android may refuse to install it over the old one. Uninstall the old test app, then install the new one.

## 5. Common changes

| You want to change | File | What to edit |
|---|---|---|
| App name under the icon | `AndroidManifest.xml` | `android:label` |
| Title at the top | `MainActivity.kt` | `Text("Netsa Tech")` |
| Main color | `MainActivity.kt` | `0xFF0F2C59` |
| Background color | `MainActivity.kt` | `0xFFF8FAFC` |
| Tab names | `MainActivity.kt` | `tabs` list (also used to filter posts) |
| App icon | `logo.png` | Replace with a square PNG, same name |
| About or Terms text | `about.txt`, `terms.txt` | Edit the text |
| Firebase address | `Data.kt` | `BASE` |
| Version | `app/build.gradle.kts` | Raise `versionCode` by 1 and change `versionName` |

## 6. Post data in Firebase

Posts are under `app17/shikelaNews` and `app17/newNews`.

| Purpose | Field names the app accepts |
|---|---|
| Title | `title` or `newsTitle` |
| Text | `content` or `message` |
| Category | `category` |
| Image | `imageUrl` or `image` |
| Button link | `link` or `redirectUrl` (starts with `http`) |
| Post code | `newsCode` or `code` |
| Time for sorting | `timestamp`, `updatedAt`, `createdAtTimestamp` or `createdAt` (number) |

Example:

```json
{
  "title": "New online job",
  "content": "Full details here.",
  "category": "Online Jobs",
  "imageUrl": "https://example.com/photo.jpg",
  "link": "https://example.com/apply",
  "newsCode": "JOB001",
  "timestamp": 1798416000000
}
```

A tab shows a post when the category contains the tab word: `Job`, `Tech` or `Social`.

## 7. Known limits

- The **Tech** tab also shows posts with "Netsa Tech" in the category, including posts with no category.
- A `date` text field is not used for sorting.
- Videos do not play.
- Posts are not saved for offline reading.
- Text formatting inside posts is not converted.

## 8. Next update ideas

1. Fix the Tech tab filter.
2. Add a splash screen and a better design that matches your brand colors.
3. Add a Contact screen (email, Telegram and other social links).
4. Add YouTube video support.
5. Save posts for offline reading and add bookmarks.
6. Add dark mode.
7. Add Amharic language support.
8. Add push notifications (needs your OneSignal app setup).
9. Add AdMob ads (needs your AdMob app ID and ad unit IDs).
10. Make a signed release `.aab` for Google Play.

## 9. Google Play release checklist

- Use your original upload key. Keep it and its passwords private, stored in GitHub **Secrets**, never in the code.
- Keep the app ID `com.netsatech.app`. The test build adds `.kotlin` to it; a release build does not.
- Set `versionCode` higher than the version already on Google Play.
- Add a release build and signing step to the workflow (not set up yet).
- Update the Data safety form and privacy policy if you add ads or notifications.
- Test on a real phone first.

## 10. Security

- Check your Firebase Realtime Database rules. Visitors should be able to read public posts only. Only you should be able to write.
- If your repository is public, everyone can see your code and database address.

## 11. Fix problems

| Problem | What to do |
|---|---|
| Actions shows no workflow | Check the path `.github/workflows/build-apk.yml` |
| Red ✗ build | Open the failed step and copy the first error lines |
| "App not installed" | Uninstall the old test app |
| "Could not load" | Check internet and Firebase read rules |
| "No posts yet" | Check that posts exist under `app17` |
| Image missing | Use a direct `https` image link |
