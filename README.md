# Adam Never Lack

I build tweaks and tools for jailbroken iPhones, from animated icons to a dock you can swipe through.

[Storefront](https://dldkdkd.github.io/LivingIcons/) · [Haraka](https://dldkdkd.github.io/LivingIcons/haraka/) · [Free packages](#public-packages) · [Setup](#setup) · [FAQ and support](https://dldkdkd.github.io/LivingIcons/#support)

## <img src="assets/haraka.svg" width="36" height="36" alt=""> Haraka (حركة)

**Life in every icon.**

Haraka is my upcoming paid tweak for animated Home Screen icons. **It’s not for sale yet.** This repository hosts the website, public Gallery and existing packages, not Haraka’s source or a paid download.

<img src="assets/motion-study.svg" width="440" alt="Illustration of Music, Messages and Weather icons following a rising curve">

### How Mix picks an icon

[Try the interactive Mix demo](https://dldkdkd.github.io/LivingIcons/haraka/#mix). Put **Grove** first and **Dusk** second. Mix takes the first theme with a matching icon for each app.

| App | First match | Why |
| --- | --- | --- |
| Music | Grove | Both themes cover it, so the first wins. |
| Weather | Grove | Only Grove covers it. |
| Photos | Dusk | Grove has no Photos icon. |

Reverse the order and only Music changes. Choose **Animate icons** to play the examples. These are original illustrations made for the website, not included themes, built-in GIFs or screenshots.

### From a single GIF to a theme

- **21 built-in GIFs** give you a starting set without a theme download.
- **Gallery** is where you browse themes. The [public catalog (JSON)](https://dldkdkd.github.io/LivingIcons/gallery/index.json) lists artwork, credits and downloads.
- **Studio** is where you put together a theme of your own, matching artwork to apps.

## Public packages

These are the packages in [Adam’s Repo](https://dldkdkd.github.io/LivingIcons/#more-packages). The links open their individual package pages.

- **[LivingIcons 1.0.1](https://dldkdkd.github.io/LivingIcons/depictions/livingicons/)** — the free legacy tweak. Assign GIFs or APNGs per app, preview themes and adjust playback in Settings.
- **[LivingIcons Dumper 1.0.0](https://dldkdkd.github.io/LivingIcons/depictions/dumper/)** — export icons and bundle identifiers for theme making. Visit the Home Screen pages you need after installation, then remove the utility when finished.
- **[LivingRespring 0.1.1](https://dldkdkd.github.io/LivingIcons/depictions/livingrespring/)** — use a GIF for the respring animation.
- **[DockPages 0.4.0-alpha](https://dldkdkd.github.io/LivingIcons/depictions/dockpages/)** — swipe between pages of docked apps. This is an alpha build.
- **[Atria English Patch 3.0.0](https://dldkdkd.github.io/LivingIcons/depictions/atriaenglish/)** — English translation for the RootHide build of Atria on Relaxin.

## Setup

For **LivingIcons 1.0.1** and the other public packages, [add Adam’s Repo to Sileo](sileo://source/https://dldkdkd.github.io/LivingIcons/) or paste this source URL into Sileo manually:

```text
https://dldkdkd.github.io/LivingIcons/
```

Check the individual package requirements before installing. For the free legacy tweak, install **LivingIcons**, respring, then open **Settings → LivingIcons**. Choose an app to assign artwork or select a theme. Donations in LivingIcons are optional.

Legacy previews (animated GIFs): [Settings](assets/screenshots/IMG_4477_1785942728293.gif) · [Apps](assets/screenshots/IMG_4480_1785944193246.gif) · [Themes](assets/screenshots/IMG_4481_1785945216147.gif)

### Making a LivingIcons theme

Name artwork files after the apps’ bundle identifiers. For example:

```text
My Theme/
├── com.apple.MobileSMS.gif
├── com.apple.Preferences.gif
├── com.apple.Music.gif
└── com.apple.weather.gif
```

Import the folder from **Settings → LivingIcons → My Themes**. LivingIcons also accepts APNG, PNG, JPG and JPEG artwork.

### Reporting a problem

[Search GitHub Issues](https://github.com/dldkdkd/LivingIcons/issues) or sign in and choose **New issue**. Include the package and version, device model, iOS version, jailbreak and injection versions, active theme and steps to reproduce. **Reports are public.** Remove personal information and device identifiers from screenshots or crash logs before posting.
