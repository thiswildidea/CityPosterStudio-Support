---
title: Privacy Policy
---

# Privacy Policy — City Poster Studio

**Effective 5 December 2026.**

## The short version

This application collects nothing. It has no analytics, no telemetry, and no
crash reporting service. Nothing about you or your use of the application is
sent to the developer or to any third party — not on first run, not on
failure, not ever.

The application talks to two kinds of server: a public map-tile service, to
draw the map you asked for, and a public CDN, to load the map library used
by the range-adjustment preview. Everything it produces — the posters you
export — stays on your computer.

Buying a subscription is handled by the Microsoft Store. The developer never
sees your payment details, and the application has no accounts and no
passwords of its own.

## What the application stores, and where

All of it lives in the application's own folder on your computer, under
`%LOCALAPPDATA%\Packages\`, except the posters you export, which go to the
folder you choose. None of it is uploaded anywhere.

| What | Where | What it holds |
| --- | --- | --- |
| App settings | application settings storage | Your language, theme, background, paper preference, title and subtitle text, layer and colour choices, startup and tray preferences |
| Map tile cache | the application's local folder | Public map tiles already downloaded for previews; bounded in size and never uploaded |
| `crash.log` | the application's local folder | Written only if the application fails unexpectedly; records the error type, never your data |
| Subscription state | the application's local folder | Whether the Microsoft Store subscription is active; no payment details |
| Exported posters | the folder you chose | The PNG / PDF / SVG files you exported, written only when you export |

There are no accounts, no sign-ins, and no passwords anywhere in the
application. It never asks for one and never stores one.

### About the logs

`crash.log` records exception types and stack traces — for example "XAML
System.NullReferenceException". It does not record anything you typed or any
map data. It is never transmitted. You can delete it at any time.

## What the application sends, and to whom

Only these read-only requests:

- **`tiles.openfreemap.org`** — public vector map tiles (OpenFreeMap, serving
  OpenStreetMap data), fetched when you preview a poster or adjust its
  range. A request carries a tile coordinate and nothing else: no identifier
  of yours, no device information, no usage information.
- **`unpkg.com`** — a public CDN that serves the MapLibre GL JS library used
  by the range-adjustment preview. The request is for that library file only.

When you are not previewing or adjusting a map, the application does not
fetch tiles. There is no other network destination. There is no developer
server.

## What the developer can see

Nothing. There is no account, no registration, and no server to collect
anything. If you write to the support address below, the developer sees only
what you choose to put in that email.

## Children

The application is a map-art tool and is not directed at children. It
collects no information from anyone, including children.

## Changes

If this policy changes, the revised version will be published at this address
with a new effective date.

## Contact

Questions about this policy, or about anything the application does with your
data: **gaqo@outlook.com**

When reporting a problem, please do not attach files from the application's
storage folder.

---

# 隐私政策 — City Poster Studio

**生效日期：2026 年 12 月 5 日**

## 一句话版本

本应用**不收集任何数据**。没有分析统计，没有遥测，没有崩溃上报服务。关于你、你如何使用本应用的任何信息，都不会发送给开发者或任何第三方——首次运行时不会，出错时不会，任何时候都不会。

本应用只与两类服务器通信：公开地图瓦片服务（用于绘制你要的地图），以及公开 CDN（用于加载「调整范围」预览所用的地图库）。它产生的一切——你导出的海报——都留在你自己的电脑上。

订阅通过微软商店购买。开发者看不到你的付款信息，应用自身也没有账号体系、不存密码。

## 本应用保存什么，保存在哪

除你导出的海报写入你选择的文件夹外，其余全部位于本机 `%LOCALAPPDATA%\Packages\` 下应用自己的文件夹内，不会上传到任何地方。

| 内容 | 位置 | 说明 |
| --- | --- | --- |
| 应用设置 | 应用设置存储 | 你选择的语言、主题、背景、纸张、标题与副标题文字、图层与配色、开机自启与托盘偏好 |
| 地图瓦片缓存 | 应用本地文件夹 | 预览时已下载的公开地图瓦片；容量有上限，从不上传 |
| `crash.log` | 应用本地文件夹 | 仅在应用意外失败时写入；只记录错误类型，不记录你的任何数据 |
| 订阅状态 | 应用本地文件夹 | 微软商店订阅是否生效；不含任何付款信息 |
| 导出的海报 | 你自己选择的文件夹 | 你导出时才写入的 PNG / PDF / SVG 文件 |

本应用**没有账号体系、没有登录、没有密码**。它从不索要，也从不保存。

### 关于日志

`crash.log` 只记录异常类型和堆栈——例如"XAML System.NullReferenceException"。它**不记录**你输入的任何内容，也不记录任何地图数据，且从不传输。你可以随时删除它。

## 本应用向谁发送什么

只发送以下**只读**请求：

- **`tiles.openfreemap.org`**——公开矢量地图瓦片（OpenFreeMap 提供 OpenStreetMap 数据），在你预览海报或调整范围时按需获取。请求中只携带瓦片坐标，不含其他任何内容：没有你的任何标识，没有设备信息，没有使用情况信息。
- **`unpkg.com`**——公开 CDN，提供「调整范围」预览所用的 MapLibre GL JS 库。请求的只是该库文件本身。

不在预览或调整地图时，应用不会获取瓦片。除此之外没有任何其他网络目的地，**不存在开发者服务器**。

## 开发者能看到什么

什么也看不到。本应用没有账号体系、无需注册，也不存在任何用于收集信息的服务器。如果你写信到下面的支持邮箱，开发者能看到的只有你自己写进那封邮件的内容。

## 儿童

本应用是地图艺术工具，并非面向儿童。它不向任何人收集信息，儿童亦然。

## 变更

若本政策发生变更，修订后的版本将发布在本网址，并标注新的生效日期。

## 联系方式

关于本政策，或关于本应用如何处理你的数据的任何疑问：**gaqo@outlook.com**

报告问题时，请**不要**附上应用存储文件夹里的文件。
