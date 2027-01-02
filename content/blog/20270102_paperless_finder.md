---
title: "More apps to come - today: Paperless Finder, your documents right in the Finder"
date: 2027-01-02
draft: false
tags: [
   "apps",
   "paperless",
   "macos"
]
---

In my [last post](/blog/20261227_apps_svenwal_de_paperless_finder/) I told you that I have built a growing collection of small apps and tools, all listed on [apps.svenwal.de](https://apps.svenwal.de). I promised to introduce them here one by one - so let's start properly with the one I already teased there.

## What is Paperless Finder?

[Paperless Finder](https://svenwal.github.io/paperless-finder/) is a macOS app which puts your [Paperless-ngx](https://docs.paperless-ngx.com) library into the Finder sidebar. Your documents behave like files in any other folder - and they are also there in every Open and Save dialog.

![Animation: browsing documents and dropping a PDF into Inbox](/img/blog/paperless-finder.svg)

## What it does

- **Browse** your documents by correspondent, tag, document type or year
- **Open** them in any app - files are only downloaded when you need them
- **Upload** new documents by simply dropping them into the *Inbox* folder
- **Stay safe:** uploading is the only thing it writes - it never renames, changes or deletes documents on your server

It talks directly to the API of your own Paperless server - no middleman and no sync service in between. Your server address and API token are stored in the macOS Keychain.

## Setting it up

All it needs is the address of your server and an API token (you find it in Paperless under *My Profile*):

<img src="/img/blog/paperless-finder/setup.png" alt="First start: enter server address and API token" width="450">

After connecting, the app checks the permissions of your token and tells you if something is missing:

<img src="/img/blog/paperless-finder/connected.png" alt="Settings window, connected, with all permissions granted" width="450">

From then on you will find *Paperless* under *Locations* in your Finder sidebar.

## Get it

You need macOS 13 Ventura or later and a Paperless-ngx server reachable via HTTPS. Paperless Finder is free, open source (MIT license) and keeps itself up to date.

- [Download the latest release](https://github.com/svenwal/paperless-finder/releases/latest)
- [Documentation](https://svenwal.github.io/paperless-finder/)
- [Source code on GitHub](https://github.com/svenwal/paperless-finder)

It is an independent project and not affiliated with Paperless-ngx.

More apps will follow soon - stay tuned!
