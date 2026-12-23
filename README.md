[![rnv-offline-banner](./assets/offline-banner.png)](https://www.thewidlarzgroup.com/offline-video-sdk?utm_source=github&utm_medium=sample-offline-app-readme&utm_id=banner)


This is a demo React Native app showcasing an integration with the **[Offline Video SDK](https://www.thewidlarzgroup.com/offline-video-sdk?utm_source=github&utm_medium=sample-offline-app-readme&utm_id=hero-offline)**. It allows users to download video streams (e.g. HLS) and play them offline - even in airplane mode ✈️
No need to manually manage caching, DRM, or playback logic - the SDK handles it all for you.

## Features

* Video list with downloadable content
* Download icon on each item triggers local download
* Automatic playback from local storage if the asset is available
* Fallback to online streaming when the video hasn’t been downloaded yet
* Real-time download progress indicator

This starter kit uses the SDK’s core capabilities – a lightweight and clean base for further development 🔧

<div align="center">
  <video src="https://github.com/user-attachments/assets/dc4e064d-dc57-4671-aa46-c2cbb46e5510" />
</div>

## Get Access to the SDK

The Offline Video SDK is available on request. [Contact us](https://sdk.thewidlarzgroup.com/contact) or write to sdk@thewidlarzgroup.com, and we'll send you the package.

### Get Started Now
To launch the app locally:

```bash
bun install
cd ios && pod install && cd ..
bun start
```

Make sure you’ve replaced the API key before launching the app


## What else can the SDK do?

This sample focuses on core functionality – but the SDK offers much more:

* 🔐 DRM support (Widevine, FairPlay)
* ⏯️ Pause, resume, and cancel downloads
* 🎚️ Select video quality, audio tracks, and subtitles
* 📦 Manage multiple assets and download statuses
* 🎥 Seamless integration with `react-native-video`

Check the full documentation here:
👉 [https://docs.thewidlarzgroup.com/offline-video-sdk](https://docs.thewidlarzgroup.com/offline-video-sdk?utm_source=github&utm_medium=sample-offline-app-readme&utm_id=docs-section)

### Build Your Own Experience
This app is a solid starting point for building out a more advanced offline video experience -from basic downloads to full-featured media management.
Want to go further → Start building your own experience today. [Get the SDK](https://sdk.thewidlarzgroup.com/contact?utm_source=github&utm_medium=sample-offline-app-readme&utm_id=start-building)

---

This Starter Kit is a [source available](https://en.wikipedia.org/wiki/Source-available_software) product. Please refer to [license](./LICENSE.md) for details on licensing and [contact TWG](https://www.thewidlarzgroup.com/?utm_source=github&utm_medium=sample-offline-app-readme&utm_id=contact-link#Contact) for pricing
