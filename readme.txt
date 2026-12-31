=== Life Coach Hub ===
Contributors: lifecoachhub
Tags: coaching, business management, scheduling, client management, courses
Requires at least: 6.7
Tested up to: 7.1
Stable tag: 0.2.1
Requires PHP: 7.4.0
License: GPL-2.0-or-later
Author: Life Coach Hub
Author URI: https://lifecoachhub.com
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Connect your WordPress site to your coaching business. Manage clients, sessions, and courses from your WordPress dashboard.

== Description ==

## Mission & Problem

Coaching today means juggling too many tools — separate platforms for scheduling, billing, forms, online courses, client records, and digital products. This leaves coaches spending more time managing tech than serving clients.

With Life Coach Hub, you already have a complete coaching platform. Now, our official WordPress plugin lets you bring all that power into your WordPress site.

No more scattered logins. No more disconnected systems. Just your coaching business, all in one place.

## What It Does

With this plugin, you can:

* Log into your Life Coach Hub dashboard directly from WordPress — no more switching tabs or re-entering credentials
* Manage clients, sessions, courses, digital products, and payments — all from one integrated coaching backend
* Assign tools, take notes, track progress, and engage clients with session forms, notes, plans, goals and journaling— directly inside your LCH account
* Access the full Coaching Success Stack — your scheduling, automation, and business growth tools, now just one click away
* Show your offers on any page with the Life Coach Hub Shop block — pick a ready-made layout, choose which offers to show, and style it to match your theme

## How It Works (Step-by-Step Setup)

**Step 1: Install the Plugin**
Find "Life Coach Hub" in the WP Plugin Directory, install, and activate.

**Step 2: Connect Your Account**
Log into your Life Coach Hub account (or register). The plugin will auto-sync with your dashboard.

**Step 3: Start Coaching**
Manage your clients, launch digital offers, assign coaching tools, and track progress—all from inside your WordPress site.

## Who It's For

This plugin is built for:

* Coaches who want everything in one place
* Coaches who are tired of switching between a dozen tools
* Coaches ready to scale with systems that do the heavy lifting

## What You Can Do With It

Imagine a coach who runs her business through WordPress. She wants to:

* Schedule sessions and let clients self-book
* Accept payments directly via Stripe
* Automate onboarding with welcome packages and agreements
* Track client goals, session notes, and progress in one place
* Assign interactive coaching tools, worksheets, and journals
* Show tangible progress to boost retention and referrals
* Create and sell digital products from her own storefront
* Offer and run courses with built-in engagement features
* Offer lead magnets like free downloads, trials, or consultations to grow her list
* Manage it all without switching between tools

Now she can. The LCH plugin connects it all.

## Why This is Different

Unlike general automation platforms, this plugin isn't trying to duct tape together random tools. It connects directly to a platform built specifically for coaches, with tested tools and templates that save time, grow income, and increase impact.

No Zapier. No Frankenstein systems. Just seamless, professional coaching workflows.

## Performance & Reliability You Can Count On

You don't have to worry about maintenance, security, or performance. The Life Coach Hub app is hosted on our dedicated, high-speed servers, engineered and monitored by our development team for maximum reliability.

No updates to manage, no plugins to babysit — just a smooth, secure experience every time you log in.

👉 Access your dashboard anytime: https://app.lifecoachhub.com

Want to take your coaching on the go?
📱 Download the Life Coach Hub mobile app on Android:
Get it on Google Play
Coming soon to iOS!

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/lifecoachhub` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Log into your Life Coach Hub account (or register) when prompted
4. Begin managing your coaching business directly from WordPress

== External services ==

This plugin connects to and relies on the Life Coach Hub external service to provide comprehensive coaching business management functionality.

**What the service is and what it is used for:**
Life Coach Hub (https://app.lifecoachhub.com) is a comprehensive coaching business management platform that provides tools for client management, session scheduling, payment processing, course creation, digital product sales, and business automation. This plugin integrates your WordPress site with your Life Coach Hub account, allowing you to access and manage your coaching business directly from your WordPress dashboard.

**What data is sent and when:**
- **Authentication data**: Your Life Coach Hub API key is sent to authenticate your connection when you log into the dashboard
- **Proxy requests**: When you interact with coaching tools through the WordPress interface, requests are proxied to the Life Coach Hub servers to retrieve and update your coaching data
- **Connection management**: During account connection and disconnection processes, your WordPress site URL and API credentials are transmitted
- **Session data**: When managing clients, sessions, courses, and other coaching activities, relevant business data is transmitted to and from the Life Coach Hub platform
- **Shop block**: To show the Shop block, your API key is sent to Life Coach Hub to fetch your published offers (title, description, image, price and links). Visitor data is not sent. Offers are cached in WordPress for 10 minutes, and the last successful copy is kept so the shop still shows if the service is briefly unavailable

**Data transmission occurs:**
- When you first connect your Life Coach Hub account to WordPress.
- Every time you access the coaching dashboard through WordPress.
- When you manage clients, sessions, courses, or other coaching business activities.
- When a page with the Shop block is shown or edited and the cached offers have expired, or when an admin clicks Refresh in the block toolbar.
- During account disconnection processes.

**Important notes:**
- No client data is permanently stored in your WordPress database. Only your public offer details are cached for the Shop block.
- All sensitive coaching and client information remains securely hosted on Life Coach Hub's dedicated servers.
- The plugin acts as a secure bridge between your WordPress site and your Life Coach Hub account.
- You must have a Life Coach Hub account (free or paid) to use this plugin.

**Service provider:** Life Coach Hub
**Terms of Service:** https://lifecoachhub.com/terms-of-use
**Privacy Policy:** https://lifecoachhub.com/privacy-policy
**Service URL:** https://app.lifecoachhub.com

== Frequently Asked Questions ==

= What are the requirements to use this plugin? =

- Requires a Life Coach Hub account (free or paid)
- Works with WordPress 6.7 or newer
- No coding required

= Is my client data secure? =

Yes! We use a secure API connection. No client data is stored in WordPress.

= Where can I get support? =

For help, visit https://lifecoachhub.com/support

== Screenshots ==

1. Life Coach Hub dashboard integrated with WordPress
2. Create Coaching Session
3. Session scheduling and coach availability
4. Connection link with Life Coach Hub
5. Coach Offers and all digital content lists
6. Coach Profile Directory
7. Client List
8. Client Folder Details

== Changelog ==

= 0.2.1 - Dec 31, 2026 =
* Security: safer connection between your site and Life Coach Hub. Please update.

= 0.2.0 - Nov 14, 2026 =
* Tested with WordPress 7.1.
* New: Shop block to show your Life Coach Hub offers on any page, with filters, search and sorting.
* New: Ready-made shop page patterns, and a Layout picker in the Shop block toolbar.
* Security: the API key is only sent to the Life Coach Hub app, and the embedded view only opens Life Coach Hub pages.
* Disconnecting now uses a safe redirect to the Life Coach Hub app.
* Plugin data is removed when the plugin is deleted.

= 0.1.0 - Oct 06, 2025 =
* Initial release with coach/client can connect their site with Life Coach Hub.
* Client can connect / disconnect their Life Coach Hub site directly.
