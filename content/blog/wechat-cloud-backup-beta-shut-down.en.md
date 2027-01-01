---
title: 'WeChat Cloud Backup Beta Shut Down Soon After Launch'
linkTitle: 'WeChat Cloud Backup Beta Shut'
date: 2027-01-01
lastmod: 2027-01-01
description: >-
  WeChat Cloud Backup Beta Shut Down Soon After Launch
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['WeChat', 'Cloud Backup', 'Mobile Storage']
search_keywords: ['WeChat Cloud Backup Beta Shut Down Soon After Launch']
image: '/images/wechat-cloud-backup-beta-shut-down/651aa4fd693296a9.webp'
---

![Cover](/images/wechat-cloud-backup-beta-shut-down/651aa4fd693296a9.webp)

![Brick Worker dynamic signature](/images/wechat-cloud-backup-beta-shut-down/81b6c2d33c7e49eb.gif)

# WeChat's cloud backup beta barely appeared before it was shut down — don't go deleting things on your low-capacity phone

The "cloud backup" feature that could have lifted the burden of chat history off your 128GB phone had its backend channel cut off just after it surfaced in WeChat.

## What turned WeChat into the phone's junk drawer? {#section-1}

![Caption: A single WeChat once took up 221GB, nearly filling a 256GB phone](/images/wechat-cloud-backup-beta-shut-down/8b7603bd54f85972.webp)

Open the storage management page on an iPhone, and WeChat almost always sits near the top. An ifanr editor noted in their testing records that their own WeChat had been occupying close to 30GB of space for years. For many heavy users, that number is several times higher.

Some users even shared screenshots showing a single WeChat installation taking up 221GB, nearly filling a 256GB phone completely. In late 2025, WeChat officially disclosed a set of data: among users whose WeChat usage exceeded 40GB, **chat records accounted for an average of 70% of the total**.

Think about it — WeChat's responsibilities today have long since gone beyond those of an instant messaging app. At work, colleagues dump tens of MB of PPTs and PDFs into group chats; when out having fun, friends send 4K videos straight from their phones into the group; photos and videos shared by family members all stay in the chat window.

The jobs of email, cloud drives, and photo albums all end up piled onto this one app.

But WeChat has long adopted a local-storage-first management mechanism, with records mainly stored on the user's own device. **The software doesn't charge for storage, but the burden of storage and backup falls entirely on the user.**

When buying a new phone, many people have to pay a few hundred yuan extra for a larger-capacity version just to accommodate tens of GB of chat records. And when it's actually time to switch phones, they still need to set aside a big chunk of time, waiting for the migration or backup to move data over bit by bit.

Often, users are reluctant to delete those tens of GB of records not necessarily because every photo or video is that important, but simply because no one knows which day in the future they might suddenly want to look back at a specific message.

## The just-appeared "cloud backup" — how does it plan to lighten the load on your phone? {#section-2}

![Caption: Cloud backup supports selecting by contact, group chat, and time range](/images/wechat-cloud-backup-beta-shut-down/5ea647644a73bb95.webp)

What appeared in the settings page of the iOS version of WeChat 8.0.81 this time was a standalone "Cloud Backup" entry. Judging from the interface design, WeChat has extended the storage medium from the user's local device further into the cloud, sparing users from having to constantly manage local files themselves.

Once enabled, users don't have to upload all conversations in one go. The system supports backing up all chat records, and also allows **specifying contacts, group chats, and time ranges**, with support for automatic daily backups when connected to the internet.

![Source: ifanr | Screenshot of the WeChat chat record cloud backup feature interface](/images/wechat-cloud-backup-beta-shut-down/a18d2ed78daa097c.jpg)

To ensure data security, when using cloud backup for the first time, users must save a dedicated password. This password can either be kept by the user themselves or saved directly into Apple's built-in iCloud Keychain.

In the future, when enabling cloud backup on another device, the system will require this password to be entered in order to unlock and restore the cloud data.

In addition to backup and restore, WeChat also created a companion feature called "Optimize WeChat Storage." When the phone's remaining space is insufficient, WeChat will automatically replace images, videos, and files in chat records with smaller versions, keeping the space-hogging originals in the cloud.

This logic is very similar to iCloud Photos' "Optimize iPhone Storage." Even if hundreds of GB of photos and videos are stored in the cloud, there's no need to stuff them all into a 128GB iPhone.

Videos and photos sent by friends years ago can still remain in the chat history without the original large files constantly occupying phone memory — when you really want to view them, you can just re-download them from the cloud.

## The Entry Point Was Pried Open — So Why Still Can't You Use It? {#section-3}

![Caption: The entry point briefly surfaced, but ordinary users still can't complete a backup normally](/images/wechat-cloud-backup-beta-shut-down/ceedbd31469fa67d.webp)

Don't rush to upgrade your client and hunt for this toggle. ifanr has learned that the feature exposed this time came from an internal test that WeChat had not yet opened to the public — someone enabled it early through reverse-engineering and unpacking (cracking open the installation package to force hidden switches on).

When it came time to actually test it hands-on, the results were pretty lean. According to ifanr's own testing, as of December 31, although this settings page could still be opened, a backup could no longer be completed normally.

![Source: ifanr | Screenshot of the failed WeChat cloud backup test interface](/images/wechat-cloud-backup-beta-shut-down/ae3e0b463a2bc25b.jpg)

By now, even if you keep using "technical means" to force the WeChat cloud backup entry point open, it's already completely impossible to experience this feature.

**The feature's entry point briefly surfacing doesn't mean ordinary people can actually use it right now.**

Before it's officially opened, don't force internal-test features on through unofficial means, and above all, don't rashly wipe the local chat history on your phone when you have no other reliable backup.

Even though we couldn't complete a full cloud backup flow, these leaked feature designs still reveal WeChat's new thinking on "slimming down" your phone. But the testing process also surfaced a small detail worth noting: the experience interface once popped up a notice reading **"Backed-up content will be cleared after 30 days"**, and it's still unclear what exactly triggers this mechanism.

If this is just a temporary relay rule for switching phones or migrating, then clearing after 30 days is understandable; but if users were hoping to rely on it for long-term storage of their history, then until the trigger conditions are spelled out, no one dares hand over a decade or more of chat memories to an unfinished feature.

## Before the Cloud Lands, How Do You Protect Your 128GB? {#section-4}

![Caption: Files over 50MB account for just 2% of file count but 70% of the volume](/images/wechat-cloud-backup-beta-shut-down/4078af09caa720b3.webp)

Before cloud backup officially launches, rather than waiting around, you might as well do a round of cleanup using WeChat's existing storage management features. Instead of directly deleting entire chat histories, it's safer to first see clearly who exactly is eating up your space.

The approach with the least impact on daily use is to prioritize clearing the cache.

Temporary data generated by mini programs, official accounts, and Channels can usually be cleared with peace of mind — when you really need them again, WeChat will just re-download them.

There are also two rather special types of files in the cache: the original images and original videos you've sent, and the original images and original videos you've received. WeChat lets you check and clear them as needed; after deleting the original files, the chat history will still keep the standard-quality versions. If there's anything worth keeping in there, remember to save it separately before you act.

For the chat histories that take up the most space, WeChat offers two management views: sort by file size, or sort by chat size. The former is suited to quickly rooting out the largest videos and files and clearing out the ones you no longer need one by one; the latter is suited to directly pinpointing the contacts or group chats that are especially "storage-hungry" and cleaning them up in one go.

WeChat has officially disclosed that **files over 50MB account for just 2% of the file count but take up 70% of the volume**. Rather than exhausting yourself digging through text messages from years ago, you're often better off deleting a few outdated work files and useless large videos first — that usually frees up a good chunk of space immediately.

You can also take up a little less space when sending and receiving office documents. Now, when you receive files like PDFs or Word documents, you can preview the content online first, confirm you really need to keep it, and then decide whether to download it — saving files you only glanced at once from squatting on your phone long-term.

As for those old records you rarely look through but can't bear to delete, **since July 2025 WeChat has supported backing up directly to a USB drive or external hard disk**, and it even supports automatic backups. Store the cold data on a computer or external drive first, confirm the backup is complete and can be restored properly, and then go back and clean up the corresponding content on your phone.

At the end of the day, cloud storage itself carries ongoing storage and bandwidth costs, so even when WeChat's cloud backup does officially launch, offering paid expansion services wouldn't be surprising. For users, having one more choice among paid cloud storage, your own hard drive, and local storage is certainly a good thing — but the prerequisite is to keep one bottom line in view: if the service shuts down, or your account and devices change, can you fully retrieve your past decade or more of chat history?

## Brick Worker's Take {#section-5}

![Physical portable hard drives remain the cheapest fallback](/images/wechat-cloud-backup-beta-shut-down/db53e71ea145edd8.webp)

WeChat's storage anxiety is really about **software pushing storage costs onto hardware**. A messaging app has taken over the jobs of cloud drives and photo albums on behalf of its users, yet it keeps making the phone's local flash memory shoulder the bulk. The premium for a higher-capacity phone was already paid up front at the time of purchase.

The "Cloud Backup" feature that surfaced in the beta is an attempt to relieve the pressure on 128GB models, but the **vague "cleared after 30 days" notice**, combined with the reality that cloud storage and bandwidth inherently cost money, leaves it a long way short of being a long-term safe. Until the retention rules, pricing, and data retrieval mechanisms are spelled out, **physical portable hard drives remain the cheapest fallback**.

Don't bet over a decade's worth of data on an entry point whose rules haven't been written down yet.

> Source: [ifanr](https://www.ifanr.com/1705951)

> This article is based on publicly available materials, compiled with AI assistance, and reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen who writes code and builds small tools by day, and takes the time to lay out the numbers that the hype around hot news leaves unexplained.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/wechat-cloud-backup-beta-shut-down/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, "Wow," and share**, or leave your thoughts in the comments.
