# Table of Contents

1. [Requirements](#requirements)
2. [Manual Installation](#manual-installation)
3. [Download Prebuilt](#download-prebuilt)

---

# Requirements

> System demands will be increased as later versions roll out, check back for changes.

1. 2-core processor. (_Single core process may work but will experience hiccups_)
2. 256MB of RAM.
3. Android 7 or higher.

# Manual Installation

> This section will walk you through how to download & compile the code.<br>

1. Clone this repo: <br>

   * Development branch: `git clone --depth 1 https://github.com/knighthat/InteractiveDeck-Android`
   * Release (latest): `git clone --depth 1 https://github.com/knighthat/InteractiveDeck-Android/tree/latest`

2. Go to source directory: `cd InteractiveDeck-Android`<br>
3. Compile source with: `gradlew.bat assembleRelease`

   > This will compile the source code to unsigned version.<br>
   > To properly sign the APK, follow the instruction on [Sign your app](https://developer.android.com/studio/publish/app-signing).<br>

4. Compiled APK file will be located at **_app/build/outputs/apk/release/InteractiveDeck.apk_**

# Download Prebuilt

> Project is still in **beta** version, it is marked **_release_** because it meets certain requirements, not because it
> is stable.

Latest release can be found [**HERE**](https://github.com/knighthat/InteractiveDeck-Android/releases/latest).<br>

If you prefer truly latest version (bleeding edge/experimental features). <br>
Please follow [Manual Installation](#manual-installation) steps to compile code from [development](../tree/development)
branch.
