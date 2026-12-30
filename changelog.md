## 5.0.3

- Generalize lossless OS-version UA spoofing (`preserveAppUATokens`) to all third-party non-browser apps (preserving `MicroMessenger`, `QQ`, `BiliApp`, `Weibo`, `DingTalk`, etc.), while keeping full Safari UA spoofing for standalone browsers.
- Scope default Lv3 `blockRemoteContent` strictly to zero-click surfaces (iMessage, Mail clients, QuickLook, Passbook, and app extensions) in both `AntiDarkSwordUI` and Settings UI (`RootListController`), preventing blank web pages when enabling Lv3 on browsers, chat, social, and AI apps.

## 5.0.2

- WeChat (`com.tencent.xin`) lossless UA spoofing: replaces only the iOS version token while preserving `MicroMessenger/...` and `applicationNameForUserAgent`, fixing WeChat H5 OAuth login (`scope不能为空 / 10010`) under Lv1/Lv2/Lv3.
- WeChat Lv3 preset excludes `blockRemoteContent` so full WebKit Lockdown Mode + Disable JIT/WebGL/WebRTC/AutoPlay/FileAccess stays active without breaking in-app web pages.

## 5.0.1

- The Info section in Settings has new GitHub and Donate icons and a Reddit link to EolnMsuk4334’s profile. All five row labels share the same alignment.

## 5.0.0

- The only change is the version number, bumped to 5.0.0 for testing updates.

## 4.9.8

- Release packages now have names that identify their target. A native RootHide package joins the legacy rootful, modern rootful, rootless, and TrollFools downloads.
- Switching from Level 1 or 2 to Level 3 now starts with the Corellium Honeypot and all four System Daemon switches off.
- In Settings, tap **Updates** to check for the latest stable GitHub release. If a newer version is available, you can open its release page.
