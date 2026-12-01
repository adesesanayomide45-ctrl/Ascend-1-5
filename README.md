# Ascend (MIDEON)

Social app: feed, stories, friends, messages, notifications, pages, videos, ranks.

## Files (all in the repo root)
App.js, index.js, app.config.js, adsService.js, adsService.web.js, webShims.js, firebaseConfig.js,
app.json, eas.json, package.json, icon.png, favicon.png,
adaptive-foreground.png, adaptive-background.png, adaptive-monochrome.png

## Build
- Test build (APK you can install): profile "preview" or "apk"
- Google Play build (AAB, cannot be installed directly): profile "production"

## Before you release (open App.js and search for these names)
- CLOUDINARY_CLOUD_NAME and CLOUDINARY_UPLOAD_PRESET: your free Cloudinary values (photos, videos, stories)
- USE_TEST_ADS: change true to false once Google Play and AdMob approve the app
- BANNER_AD_UNIT_ID: paste your AdMob Banner ad unit ID
- PRIVACY_POLICY_URL: your privacy policy web address
- UPDATE_URL_FALLBACK: your Google Play link (for the update prompt)
- APP_VERSION: keep equal to "version" in app.json

## Phone notifications (friend requests and messages)
1. In Firebase, open Project settings > Your apps > Android and download google-services.json.
   Its package name must be com.adesesanayomide.ascend15.
2. Put google-services.json in the repo root (next to App.js). app.config.js picks it up automatically.
3. In Firebase, Project settings > Service accounts > Generate new private key (keep it private).
4. In a terminal: eas credentials > Android > Google Service Account Key for FCM V1 > upload that key.
5. Build again, install, log in. Notifications are sent when someone sends a friend request or a message.

## Navigation
Bottom bar: Home, Friends, Messages, Video, Notifications, Menu. The Android Back button closes chats,
goes back one screen, and only leaves the app from Home. Pull down to refresh on feed, friends,
messages, notifications and profile.

## Pages and accounts
People can create up to 5 Pages (Menu > Pages > Create a Page). Open Menu > Switch Account to act as your
personal account or as any Page you manage: posting, notifications, followers and the Page Inbox follow the
account you picked. Only Page posts show a Follow button.

## Chats
You can send photos and videos in chats. Other people's profiles use the same layout as yours
(cover photo, picture, followers and following).

## Comments and uploads
Tap the comment button on a post to open the comments sheet: read comments, reply to a comment (replies
show under it), and the author is notified. Every photo or video upload shows a progress bar.

## Profile
Your profile has a cover photo, Posts / About / Friends / Photos / Video tabs, and separate Friends,
Followers and Following lists. On other people's profiles you can Follow, Add friend, Message or Remove friend.

## Posts and chat
Owners can edit or delete their posts (and posts from Pages they manage) with the ••• button.
Chats show the time of each message, Sent / Seen under your last message, an unread dot in the list,
and you can send photos. Firestore rules for all of this are in firestore.rules (paste them in Firebase).

## Messages
Messages to people who are not friends arrive as Message Requests (Messages > Message Requests, and
Notifications > Message Requests). Accepting a request opens the chat but does NOT make you friends.

## Saved accounts (switching)
When a person logs out, the app asks if they want to save the account on the phone.
Saved accounts show on the login screen and in Menu > the arrow next to your name > Switch account.
Passwords are kept encrypted in the phone's secure storage (expo-secure-store), never in Firebase.

## Firebase
Firestore rules must allow the collections the app uses (including "stories").
Update-prompt settings live in Firestore: collection "config", document "app",
text fields latestVersion, updateUrl, message.
