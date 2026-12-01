# Asset Store listing kit

Everything needed to list **Hibira Realtime** on the Unity Asset Store as a
free package. Folders ending in `~` are skipped by Unity, so none of this ends
up in a project that installs the package.

- `build.py`: builds `Hibira-Realtime-<version>.unitypackage` without Unity
  (CI runs it on every tag, see below).
- `export.sh`: copies the package into a Unity project's `Assets/Hibira/Realtime`
  folder in the classic Asset Store layout (Runtime, Samples, Documentation).
- `images/`: key images and screenshots at the sizes the Publisher Portal asks for.
- The listing text below, ready to paste.

## Submitting

The Asset Store only accepts uploads made from Unity **2022.3 or newer**. The
package itself still supports 2021.3, so list that as the lowest version.

1. Make a new, empty Unity 2022.3 project (on Apple silicon, install Rosetta
   first: `softwareupdate --install-rosetta`; the 2022.3 Package Manager is an
   Intel binary).
2. Run `AssetStore~/export.sh /path/to/that/project` from this repository.
3. Open the project and check the Console shows no compile errors.
4. Install **Asset Store Publishing Tools**: "Add to My Assets" on its Asset
   Store page, then Package Manager → My Assets → Download → Import. It is not
   in the Unity Registry. (The git URL from Unity's GitHub repo also works, but
   its icons are in Git LFS, so without `git lfs` the Validator window breaks.)
5. Open **Tools → Asset Store → Uploader**, sign in, pick the draft package,
   choose `Assets/Hibira`, run the validator, and upload.
6. In the [Publisher Portal](https://publisher.unity.com/packages), fill in the
   draft with the text and images below, set the price to Free, and submit.
   The publisher profile needs a Website or the submit is refused. Use
   https://hibira.io: its landing page has no Buy Now or Add to Cart buttons
   and no links to other marketplaces (Asset Store Content Transparency 1.7.2);
   keep it that way.
7. Keep the listing about the Pusher protocol, with Hibira as one hosted
   option. A listing that requires a Hibira account counts as an online
   service that needs registration, which the Asset Store accepts only from a
   registered Verified Solution (https://create.unity.com/contact-vs); it
   declined 0.3.1 for that on 2026-12-01. The package itself must keep having
   no feature limits, license checks or DRM.

Every upload needs `Third-Party Notices.txt` in the package (build.py adds it)
and the third-party line in the description below.

## Later releases

`.github/workflows/asset-store.yml` runs `AssetStore~/build.py` on every `v*`
tag and attaches `Hibira-Realtime-<version>.unitypackage` to the GitHub
release. The script writes the package directly (a `.unitypackage` is a gzipped
tar), so CI needs no Unity Editor, license or secrets. Compile checks against
Unity's assemblies already run in `ci.yml`.

GUIDs stay the same from release to release: files under `Runtime` keep their
checked-in `.meta`, and the rest get a GUID derived from their path, so an
update replaces files in a project instead of duplicating them. `export.sh`
uses the same script, so both routes give the same GUIDs.

For each release:

1. In any Unity 2022.3 project with Asset Store Publishing Tools, open
   **Tools → Asset Store → Uploader**, pick the package, choose
   **From .unitypackage**, select the file from the GitHub release, validate
   and upload.
2. Submit in the Publisher Portal. Unity reviews every version by hand.

Uploading itself stays manual: Asset Store Publishing Tools has no public API
for it, only the Editor window.

The Asset Store also offers "hybrid" (UPM-format) uploads, but that support is
still marked experimental, so this kit uses the classic `Assets/` layout.

## Images

| File | Use | Size |
| --- | --- | --- |
| `images/icon-160x160.png` | Icon | 160×160, no text |
| `images/card-420x280.png` | Card | 420×280 |
| `images/cover-1950x1300.jpg` | Cover | 1950×1300 |
| `images/social-1200x630.jpg` | Social media | 1200×630, no text |
| `images/screenshot-0-cover.jpg` | Screenshot 1 | 1920×1080 |
| `images/screenshot-1-connect.png` | Screenshot 2 | 1920×1080 |
| `images/screenshot-2-rooms.png` | Screenshot 3 | 1920×1080 |

None of them use the Unity logo. A screenshot of the Lobby sample running in
Play mode would make a good fourth screenshot once one is taken in the Editor.

## Listing text

**Package name:** Hibira Realtime

**Category:** Tools / Network

**Price:** Free

**Supported Unity versions:** 2021.3 and later

**Publisher website:** https://hibira.io

**Keywords:** multiplayer, realtime, websocket, lobby, matchmaking, presence, chat, webgl, pusher, networking

**Summary (short description):**
Pusher-protocol realtime client for Unity: channels, presence, game rooms and matchmaking, WebGL included. Works with self-hosted or hosted servers.

**Description:**

Hibira Realtime is a plain C# client for the Pusher Channels protocol. It connects your game to any Pusher-compatible WebSocket server: one you host yourself, such as Laravel Reverb or Soketi, or a hosted service such as Hibira. Set the server's host, port and app key, and the package does the rest.

It adds live multiplayer features without a game server of your own: turn-based, casual and party games, lobbies, chat, live scores, and anything else where a message only needs to arrive in well under a second. It is not meant for fast action games that need tick sync.

**Features**
• Public, private and presence channels, with who's online, joins and leaves
• Client events between players, with the sender's user ID on presence channels
• Game rooms: seats, a host, ready flags, room settings, kick, start, and chat with typing indicators
• Matchmaking queue: matches players by rating and criteria, times out, and moves the match into a new room
• Works in WebGL builds through a small .jslib, and in the Editor, on desktop, Android and iOS
• Events arrive on Unity's main thread, so handlers can touch GameObjects
• Reconnects with backoff and subscribes again
• Unity, Godot and browser players can share the same room
• A Lobby sample to start from
• No dependencies on other packages

**Getting started**
1. Point the client at your Pusher-compatible server: set Host, Port and the app key in the Hibira Connection component, or in HibiraOptions in code. Client events must be enabled on the server for rooms and matchmaking.
2. Subscribe to a channel and bind to events. The included documentation covers private and presence channels, rooms and matchmaking.
3. For private and presence channels, your backend signs subscriptions with the app secret, which never goes into the game build.

Every feature works the same on any compatible server. There are no feature limits, license checks or DRM in the package.

Documentation and source: https://github.com/hibira-io/unity

**Technical details:**
• Unity 2021.3 or later
• Platforms: Windows, macOS, Linux, Android, iOS, WebGL
• Plain C#, one assembly (Hibira.Realtime); no native plugins apart from a WebGL .jslib
• Source code included
• Documentation: Documentation/README.md in the package, and online at https://github.com/hibira-io/unity
• License: the Asset Store EULA applies to this copy. The same source is also published under the MIT License on GitHub.

Third-party software: this package includes no third-party components. It uses its own JSON code and the WebSocket support built into .NET and the browser; see Third-Party Notices.txt in the package for details.

If the package is already installed from git through the Package Manager, remove that copy before importing this one.

---

## 中文摘要

這裡是把 Hibira Realtime 上架 Unity Asset Store（免費）所需的全部材料：`export.sh` 把套件複製成 Asset Store 要求的 `Assets/Hibira/Realtime` 結構；`images/` 有 icon、card、cover、social 圖與三張截圖，尺寸都符合 Publisher Portal 的要求；上方是可直接貼上的英文上架文案。上傳需要 Unity 2022.3 以上（套件本身仍支援 2021.3）。之後每次打 `v*` tag，CI 會用 `build.py` 直接產生 `.unitypackage` 並附到 GitHub Release，不需要 Unity 授權；只要在 Uploader 選 From .unitypackage 上傳，再到 Publisher Portal 送審。首次流程：開一個 Unity 2022.3 空專案，執行 `export.sh`，在 Editor 用 Asset Store Publishing Tools 上傳 `Assets/Hibira`，再到 Publisher Portal 填文案、上傳圖片並送審。上傳與送審需要在 Unity Editor 與 Publisher Portal 登入，只能由帳號擁有者操作。套件內含 `Third-Party Notices.txt`（說明沒有第三方元件），描述末尾要保留對應的第三方授權說明；Asset Store 版不附 MIT LICENSE（改由 Asset Store EULA 涵蓋）。上架文案要寫成通用的 Pusher 協定 client（可接 Reverb、Soketi 等），Hibira 只是託管選項之一；若寫成「必須註冊 Hibira 帳號」，會被當成需要登記 Verified Solution 的線上服務而退件（2026-12-01）。套件本身不得有功能限制或 DRM。Publisher 網站用 https://hibira.io，首頁不能有購買按鈕或其他市集的連結。
