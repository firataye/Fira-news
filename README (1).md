# Netsa Tech Android App

Native Android app in Kotlin and Jetpack Compose. It reads posts and ad settings from Firebase Realtime Database. One code base can be used for different apps.

## 1. Features
- Full-screen splash image with a loading ring (0.7 to 8 seconds); saved news show at once on later starts
- Top slider: the 5 newest posts as full-width images; swipe sideways, or they change every 4 seconds
- Other posts: half image, half text (category, date, title, short description), all the same size
- Slider and about 3 more news fit on the first screen (without native ads)
- Article page ends with 5 more news (same category first)
- Bottom menu: Home, Online Jobs, Tech, Social (full width, hidden on article pages)
- Slim top header on all pages
- Search by title, text or post code
- Article page, full-screen image preview, link button with your own label
- Menu: Refresh, About, Terms, Privacy, Contact
- Push notifications (Firebase Cloud Messaging); tapping one opens its post
- AdMob: app open, banner (above the bottom menu), interstitial, compact native (image left, text right)

## 2. Files
| File | Purpose |
|---|---|
| `NetsaTech-Kotlin.zip` | All app code |
| `app-config.properties` | Settings for each app (outside the zip) |
| `.github/workflows/build-apk.yml` | Builds the APK |
| `icon.png` (required, or `s.png`) | Square app icon |
| `splash.png` (required, or `s1.png`) | Tall start image |
| `s2.png` (optional) | Logo shown in notifications and, as a white shape, in the status bar. Use a transparent background |
| `index.html` | Admin page for sending notifications (not part of the app) |

Inside the zip:

| File | Purpose |
|---|---|
| `MainActivity.kt` | Screens and design |
| `Data.kt` | Database and ad settings |
| `Ads.kt` | AdMob ads |
| `Push.kt` | Notifications |
| `app/build.gradle.kts` | Reads the settings file, libraries |
| `AndroidManifest.xml` | Permissions and app entry |

## 3. Build and install
1. Upload the zip and `app-config.properties` to the main page of the repository.
2. Check that the workflow file exists.
3. Open **Actions → Build APK** and wait for the green check.
4. Download **NetsaTech-APK** under **Artifacts** and unzip it.
5. Uninstall the old test app, then install the new APK.

The workflow unzips the zip over the repository files. To change code, edit inside the zip and upload it again, or upload the unzipped files and delete the zip.

## 4. Settings file
| Line | Meaning |
|---|---|
| `APP_NAME` | Name on the phone and in the header |
| `APP_ID` | Package name. Never change it after publishing |
| `VERSION_CODE` | Whole number, raise for every Play update |
| `VERSION_NAME` | Version users see |
| `MAIN_COLOR` | Category label, buttons |
| `DARK_COLOR` | Titles, card background without image |
| `BACKGROUND_COLOR` | Screen background |
| `HEADER_COLOR` | Top header. Empty = `MAIN_COLOR` |
| `MENU_COLOR` | Bottom menu. Empty = `MAIN_COLOR` |
| `STATUS_BAR_COLOR` | Phone bar at the top. Empty = `DARK_COLOR` |
| `NAV_BAR_COLOR` | Phone bar at the bottom. Empty = `DARK_COLOR` |
| `DATABASE_URL` | Firebase database address |
| `DATABASE_NODE` | Folder for this app, for example `app17` |
| `TEST_ADS` | `true` test ads, `false` live ads |
| `ADMOB_APP_ID` | AdMob app ID (has `~`) |
| `FIREBASE_PROJECT_ID`, `FIREBASE_SENDER_ID`, `FIREBASE_API_KEY` | Firebase project, for notifications |
| `FIREBASE_APP_ID` | Must match `APP_ID`; the list is in the settings file. `google-services.json` is not needed |

The test APK uses the same `APP_ID` as the final app.

## 5. Posts (admin page)
Path: `DATABASE_NODE/shikelaNews` and `DATABASE_NODE/newNews`.

| Purpose | Field |
|---|---|
| Title | `title` or `newsTitle` |
| Text | `content` or `message` |
| Category | `category` |
| Image | `imageUrl` or `image` |
| Link | `link` or `redirectUrl` |
| Button label | `actionButtonLabel` or `buttonLabel` |
| Post code | `newsCode` or `code` |
| Time | `timestamp`, `updatedAt`, `createdAtTimestamp` or `createdAt` |

The bottom menu uses the category: Online Jobs needs "job" or "online", Tech needs "tech", Social needs "social". The app name is ignored when matching.

## 6. Ads (admin page)
Path: `DATABASE_NODE/adManager`. After UPDATE, close and reopen the app.

| Setting | Effect |
|---|---|
| Ad Status | All ads on or off |
| Interstitial Ad Interval | 3 = every 3rd post opened |
| Native Ad Index | 2 = native ad after every 2 posts, and one at the list end |
| Banner Home / Post Details | Bottom banner |
| Interstitial Post Details | Full-screen ad on opening posts |
| Native Post List / Post Details | List ads; middle and end of article |
| App Open Start / Resume | Full-screen ad at start / return |

To see the slider and 3 more news on the first screen, set Native Ad Index to 4 or more.

With `TEST_ADS=true`, Google test IDs are always used. With `false`, the four ad unit IDs come from the admin page (an empty ID hides that ad), and `ADMOB_APP_ID` comes from the settings file. Rewarded ads are not supported.

## 7. New app checklist
- [ ] `APP_NAME`, `APP_ID`, versions, colors
- [ ] `DATABASE_NODE`, posts, `adManager`, `privacyPolicy/content`
- [ ] `icon.png`, `splash.png`
- [ ] About, Terms, Privacy and Contact in the admin pages
- [ ] AdMob IDs

## 8. Before Google Play
- Not set up yet: signed release `.aab` build. The current workflow makes a test APK only.
- Not set up yet: consent message for users in Europe (UMP).
- Use your original upload key and keep it private.
- Update the Data safety form (the app has ads).

## 9. Security
- The current admin page checks the PIN in the browser. Use Firebase Authentication and database rules so only you can write.
- Never tap your own live ads.

## 10. Not included yet
Automatic notification for each new post, video player, full offline reading, dark mode.

## 11. Problems
| Problem | Fix |
|---|---|
| Red ✗ build | Open the failed step and send a screenshot |
| "fill in ADMOB_APP_ID" | Fill the line or set `TEST_ADS=true` |
| App not installed | Uninstall the old test app |
| No posts | Check `DATABASE_NODE` and read rules |
| No ads | Check internet, Ad Status and switches |

## 12. Top menu pages (admin pages)
| Menu | Database path | Admin page |
|---|---|---|
| About | `app17/about` | `adminabout.html` |
| Terms | `app17/terms` | `adminterm.html` |
| Privacy | `app17/privacyPolicy/content` | `editprivacy.html` |
| Contact | `app17/social_links` | `contacts.html` |

In `adminabout.html` and `adminterm.html`, choose app17 before saving.

## 13. Push notifications
The app listens to a topic with the same name as `DATABASE_NODE` (for example `app17`), and to `all-apps` ("Send to all my apps").

For a wide picture, use an `https` image link, about 1024 × 512 (2:1) and under 1 MB. Keep important words away from the top and bottom edges. The pop-up style depends on the phone. On Samsung choose **Settings → Notifications → Notification pop-up style → Detailed**.

`s2.png` is the colored logo in the notification. The tiny status bar icon is the same logo as a white shape, because Android draws no colors there.

1. Firebase Console, project `besuad` → **Project settings → Service accounts → Generate new private key**.
2. Open `index.html` in Chrome.
3. Choose the key file (or paste its text), choose a post or write a message, and press **Send**.

Tick "Remember the key on this phone" to choose the file only once ("Forget saved key" removes it). Without the tick the key is not saved. Keep the key file private: never upload it to GitHub or a website, and never put it inside `index.html`. Anyone with it can control parts of your Firebase project. Use it only on your own device.

## Release bundle (Google Play)
1. Add these GitHub Secrets: `KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
2. Raise `VERSION_CODE` in `app-config.properties`.
3. Set `TEST_ADS=false` for real ads.
4. Run **Actions → Build APK** and download **NetsaTech-AAB**.
