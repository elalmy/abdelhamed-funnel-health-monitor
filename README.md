<a href="https://ahmed-abdelhamed.com/en/raqeeb-funnel/"><img src=".wordpress-org/banner-1544x500.png" alt="Raqeeb Funnel — Abdelhamed Funnel Health Monitor"></a>

# Raqeeb Funnel — Abdelhamed Funnel Health Monitor

[![WordPress.org version](https://img.shields.io/wordpress/plugin/v/abdelhamed-funnel-health-monitor?label=WordPress.org&logo=wordpress)](https://wordpress.org/plugins/abdelhamed-funnel-health-monitor/)
[![CI](https://github.com/elalmy/abdelhamed-funnel-health-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/elalmy/abdelhamed-funnel-health-monitor/actions/workflows/ci.yml)
![WordPress 6.4+](https://img.shields.io/badge/WordPress-6.4%2B-21759b)
![PHP 8.0+](https://img.shields.io/badge/PHP-8.0%2B-777bb4)
[![License: GPL v2 or later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)

Watches your WooCommerce checkout, lead forms, pixels and conversions from inside WordPress, and alerts you when one of them breaks.

**[Product page](https://ahmed-abdelhamed.com/en/raqeeb-funnel/)** · **[All my products](https://ahmed-abdelhamed.com/en/products/)** · **[About the author](https://ahmed-abdelhamed.com/en/about/)**

## Why this plugin

An uptime monitor says "200 OK" while the checkout button is broken and the ads keep spending. This plugin checks the part that makes money: whether a real visitor can order, submit a form and be tracked.

## Features

- **Real-user telemetry:** JavaScript errors, failed WooCommerce AJAX and Store API calls, dead buttons and stuck checkout spinners.
- **Ghost Checkout:** synthetic orders on a hidden $0 product, purged right after each test.
- **Forms and email:** hooks for Contact Form 7, WPForms, Elementor Pro, Fluent Forms, Gravity Forms and others, plus a vault that resends failed emails.
- **Pixels and CAPI:** Meta, GA4/GTM, TikTok and Snapchat, in the browser and on outbound server calls.
- **Conversion drop detection** against a 28-day baseline that takes traffic into account.
- **Root-cause hints:** every incident is matched with recent plugin, theme and gateway changes.
- **Alerts** on Telegram, WhatsApp, Slack, Discord, email and signed webhooks, including a signal to pause ad campaigns through n8n, Make or Zapier.

## Screenshots

| Command center | Incidents and diagnostics |
| --- | --- |
| ![Command center](.wordpress-org/screenshot-1.png) | ![Incidents and diagnostics](.wordpress-org/screenshot-2.png) |
| **Monitors and failed email vault** | **Alerts and automation** |
| ![Monitors and failed email vault](.wordpress-org/screenshot-3.png) | ![Alerts and automation](.wordpress-org/screenshot-4.png) |

## Installation

**From WordPress.org:** in your dashboard open **Plugins → Add New**, search for **Abdelhamed Funnel Health Monitor**, then install and activate it. You can also use WP-CLI:

```bash
wp plugin install abdelhamed-funnel-health-monitor --activate
```

**From GitHub:** download `abdelhamed-funnel-health-monitor.zip` from the [latest release](https://github.com/elalmy/abdelhamed-funnel-health-monitor/releases/latest) and upload it under **Plugins → Add New → Upload Plugin**.

Requires WordPress 6.4+ and PHP 8.0+.

## WP-CLI

```bash
wp afhm status         # current funnel health
wp afhm scan           # run a full scan
wp afhm test-checkout  # run a Ghost Checkout test
wp afhm test-alert     # send a test alert
wp afhm incidents      # list incidents
```

Declares compatibility with WooCommerce HPOS and Cart & Checkout Blocks.

## Privacy and external services

Nothing is sent to the plugin author. Every integration (Telegram, WhatsApp, Slack, Discord, webhooks) is opt-in; the full list of services is in [`readme.txt`](readme.txt).

## بالعربي

<div dir="rtl">

إضافة ووردبريس مجانية بتراقب صفحة الدفع والنماذج والبيكسل في متجرك، وبتنبّهك على واتساب أو تيليجرام لو حاجة منهم وقفت، حتى لو الموقع نفسه شكله شغال.

- [الصفحة الرسمية والشرح: رقيب (Raqeeb Funnel)](https://ahmed-abdelhamed.com/raqeeb-funnel/)
- [كل المنتجات والإضافات اللي بنيتها](https://ahmed-abdelhamed.com/products/)
- [عن أحمد عبد الحميد](https://ahmed-abdelhamed.com/about/)

</div>

## Author

Built by **[Ahmed Abdelhamed](https://ahmed-abdelhamed.com/en/about/)**, a media buyer and WordPress developer. This plugin is one of the [products and free tools](https://ahmed-abdelhamed.com/en/products/) I build from problems I meet in client work.

Found a bug or have an idea? [Open an issue](https://github.com/elalmy/abdelhamed-funnel-health-monitor/issues). For guides and details, see the [Raqeeb Funnel page](https://ahmed-abdelhamed.com/en/raqeeb-funnel/).

## License

[GPL-2.0-or-later](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
