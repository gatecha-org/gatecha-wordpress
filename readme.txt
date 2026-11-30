=== GateCHA CAPTCHA ===
Contributors: gatecha
Tags: captcha, recaptcha, anti-spam, gdpr, contact form 7
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.7.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Privacy-friendly reCAPTCHA alternative: invisible proof-of-work CAPTCHA, no cookies, GDPR-friendly. Free Cloud trial, or host it yourself.

== Description ==

GateCHA CAPTCHA stops spam bots on your WordPress forms without image puzzles, cookies or Google. Visitors see a checkbox that ticks itself once they start filling the form in: their browser solves a small proof-of-work puzzle in the background, and your server checks the answer with [GateCHA](https://gatecha.org), an open-source CAPTCHA service based on the ALTCHA protocol.

**Two ways to get started, same plugin, same features:**

* **GateCHA Cloud, free 30-day trial, no card needed.** Click **Start free 30-day trial** in Settings → GateCHA, sign up in a minute, and you come back with everything filled in and your login and comments protected. A paid service for businesses after the trial, hosted in France.
* **Host it yourself, free.** GateCHA is open source (MIT) and runs in a single Docker container. Enter its URL and API key in Settings → GateCHA.

Nothing in the plugin is locked behind the paid service.

**Why GateCHA?**

* **Privacy-first** — No cookies, no fingerprinting, no user tracking. Fully GDPR-compliant.
* **Self-hosted** — Your challenges and verifications stay on your own server. No data goes to third parties.
* **Proof-of-work** — Bots must solve a computational puzzle. No annoying image puzzles for humans.
* **Centralized stats** — Track challenges issued, verified, and failed across all your sites from one dashboard.
* **Interaction signals** — Optional second opinion on each submission, scored from counts and durations alone. Off by default.

**Supported forms:**

* WordPress login, registration, password reset, and comments
* WooCommerce login, registration, and password reset
* Contact Form 7
* WPForms
* Gravity Forms
* Elementor Pro Forms
* Forminator
* Formidable Forms
* HTML Forms
* Custom placement via `[gatecha]` shortcode

**Setup in a minute:**

1. Activate the plugin and open Settings → GateCHA
2. Click **Start free 30-day trial**, or enter your own GateCHA URL and API key

With the trial, your login and comments are protected as soon as you come back. Enable CAPTCHA on any other form you want to protect.

== Installation ==

1. Install the plugin from **Plugins → Add New**, or upload the `gatecha-captcha` folder to `/wp-content/plugins/`
2. Activate the plugin through the Plugins menu
3. Go to **Settings → GateCHA** and pick one:
    * **GateCHA Cloud:** click **Start free 30-day trial** and sign up. The URL, API key and stats token are filled in for you, and the login and comments are protected.
    * **Your own server:** enter your GateCHA URL and API key.
4. Enable CAPTCHA on any other form you want to protect

**Requirements:**

A GateCHA server, either one:

* GateCHA Cloud (free 30-day trial, then paid, for businesses)
* Your own [GateCHA](https://gatecha.org) instance, free and open source, with an API key from its dashboard (starts with `gk_`)

== Frequently Asked Questions ==

= What is GateCHA? =

GateCHA is a self-hosted CAPTCHA management service that wraps the ALTCHA proof-of-work protocol. It provides API key management, multi-site support, and an analytics dashboard. See [the GateCHA website](https://gatecha.org) for more information.

= How does proof-of-work CAPTCHA work? =

Instead of asking users to solve image puzzles, the browser solves a small computational challenge in the background. This is invisible to legitimate users but expensive for bots trying to submit forms at scale.

= Is my API key secure? =

The API key is used in the browser to fetch challenges, similar to how reCAPTCHA and hCaptcha use site keys. You can restrict your API key to specific domains in your GateCHA dashboard for additional security.

= Does this plugin send data to external services? =

Only to the GateCHA server you configure: your own instance, or GateCHA Cloud if you choose it. Nothing is sent to Google, Cloudflare or any other third party. See the External Services section below.

= What is GateCHA Cloud? =

An optional paid service for businesses (companies, freelancers, agencies) that runs the GateCHA server for you, hosted in France, with a free 30-day trial and no card needed. The plugin offers it only while no server is configured: on Settings → GateCHA, next to the free self-hosted option, and in a notice on the Plugins screen and the Dashboard that you can dismiss for good. It contacts the service only when you click **Start free 30-day trial**. Nothing in the plugin is locked behind it: a self-hosted GateCHA gives you every feature.

= What are interaction signals? =

Proof-of-work proves a browser did the work. It does not prove a human filled the form in, and a headless browser solving the challenge passes it exactly like a visitor does. Interaction signals describe how the form was filled: how long the page was open, whether the pointer moved and how far, how many scrolls, touches and keystrokes there were, and how irregular the typing rhythm was. Your GateCHA instance turns those eight numbers into a score between 0 and 1, where higher means more likely automated.

Only aggregates leave the browser. Never what was typed, never where the pointer was, never an IP address. Turn it on under **Settings → GateCHA → Interaction Signals**.

= Does enabling interaction signals block anyone? =

Not by itself. Collection only records scores, which you can watch on your GateCHA dashboard under HIS Monitor. Rejecting flagged submissions is a second, separate setting.

Turn that second one on only once you have watched your own traffic, because a false positive is invisible: the visitor cannot submit and will not tell you. To see the scores in your own logs first, hook the `gatecha_his_result` action:

`add_action( 'gatecha_his_result', function ( $score, $suspected ) { error_log( "GateCHA HIS $score" ); }, 10, 2 );`

= What happens when my GateCHA server is down? =

It depends on **Settings → GateCHA → Failure Mode**.

* **Fail closed** (the default): protected forms cannot be sent until the server is back. Safer against spam, but visitors are blocked during the outage.
* **Fail open**: forms keep working. If the visitor's browser cannot reach GateCHA (server down or not answering for 15 seconds, or API key disabled), the CAPTCHA is replaced by a short note and the form can be sent. Before accepting it, your WordPress server checks GateCHA itself; a submission without a solved CAPTCHA is only accepted when GateCHA really is unavailable, so a bot that skips the CAPTCHA while your server is up is still refused.

Either way, an administrator notice reports the outage in wp-admin.

= Can I see my CAPTCHA statistics in WordPress? =

Yes, with GateCHA 0.12.0 or later. On your GateCHA dashboard, open the key this site uses and click **Generate** next to **Stats token**, then paste the token (it starts with `gs_`) in **Settings → GateCHA → Stats Token**. A **GateCHA CAPTCHA** widget then appears on the WordPress dashboard with today's verified and failed submissions, the last 30 days and the top countries, and the full view sits at the top of the settings page.

The token is read-only and only opens this key's statistics. It never leaves your WordPress server: the numbers are fetched server-side and kept for 10 minutes. Leave the field empty and no statistics request is made.

= My visitors get "too many requests", or the countries shown are wrong. Why? =

The verification is sent by your WordPress server, so your GateCHA server sees every visitor of your site as one address: they share a single rate limit (60 verifications per minute by default), and the country statistics show where your site is hosted.

With GateCHA 0.14.0 or later, open the key this site uses on your GateCHA dashboard, click **Generate** next to **Verify secret**, and paste it (it starts with `gv_`) in **Settings → GateCHA → Verify Secret**. Your WordPress server then sends each visitor's IP address with the verification, so the rate limit is counted per visitor address instead of once for your whole site, and each verification is attributed to the right country. Visitors who share one public address (an office, a mobile carrier) still share a limit. GateCHA uses the address and discards it; nothing is stored. Leave the field empty and no address is sent.

If your site is behind a reverse proxy or a CDN, the address your web server sees is the proxy's. Tell the plugin where the real one is with the `gatecha_client_ip` filter. Read a forwarded header only when the request really comes from your proxy, and make sure the proxy overwrites that header instead of passing on what the visitor sent. Otherwise anyone who reaches your server directly can send the header themselves and pick a new address on every request. This example trusts `X-Real-IP` only from a proxy at 10.0.0.5:

`add_filter( 'gatecha_client_ip', function ( $ip ) { return ( '10.0.0.5' === $ip && isset( $_SERVER['HTTP_X_REAL_IP'] ) ) ? $_SERVER['HTTP_X_REAL_IP'] : $ip; } );`

= Can I use this with a custom form? =

Yes, use the `[gatecha]` shortcode to place the widget anywhere. Then verify the `altcha` POST field server-side.

= How do I bypass the CAPTCHA for automated testing (e.g. Playwright)? =

Define a bypass token in your `wp-config.php`:

`define( 'GATECHA_BYPASS_TOKEN', 'your-secret-test-token' );`

Then in your tests, set the `altcha` hidden input to this token before submitting the form:

`document.querySelector('input[name="altcha"]').value = 'your-secret-test-token';`

The plugin will accept the token as a valid verification without contacting the GateCHA server. **Never define this constant in production.**

== Screenshots ==

1. Settings → GateCHA right after activation: start a free GateCHA Cloud trial, or use your own server.

2. The WordPress login protected by GateCHA: the check runs on its own, no puzzle to solve.

3. The GateCHA server dashboard leads with what needs attention: a key failing today is named with its numbers, above the day's verifications and every site's key grouped by status.

4. One API key per site, each with its own difficulty, challenge TTL and allowed domains, so a single GateCHA instance serves every site you run.

== External Services ==

This plugin connects to your self-hosted GateCHA instance for CAPTCHA challenge generation and verification. Two API calls are made:

1. **GET /api/v1/challenge** — Fetched by the user's browser to obtain a proof-of-work challenge.
2. **POST /api/v1/verify** — Called from your WordPress server to verify the solved challenge.

One more request happens only when **Collect Interaction Signals** is enabled, which it is not by default:

3. **GET /api/public/his.js** — The interaction-signal collector, loaded by the user's browser from the same instance. It measures aggregates on the pages that carry a CAPTCHA (durations, event counts, total pointer distance, typing rhythm variance) and hands them to your WordPress server with the form, which forwards them to /api/v1/verify. It reads no field values, no pointer coordinates and no key contents.

One more request happens only when a **Stats Token** is saved in the settings, which it is not by default:

4. **GET /api/v1/stats** — Called from your WordPress server, at most once every 10 minutes and only when an administrator opens the WordPress dashboard or Settings → GateCHA, to read this key's statistics (counts of challenges, verified and failed submissions per day, and per country). It sends the stats token and nothing about your visitors.

One more piece of data is sent only when a **Verify Secret** is saved in the settings, which it is not by default:

* **The visitor's IP address**, added to the POST /api/v1/verify call of item 2, with the verify secret. Without it, your GateCHA server sees every verification as coming from your WordPress server, so all your visitors share one rate limit and the country statistics show where your site is hosted. GateCHA uses the address for the rate limit and the country lookup, then discards it: it is not stored and not written to its logs. By default the address is the one your web server sees for the request (`REMOTE_ADDR`), and the plugin reads no forwarded header. Your own code can supply another address through the `gatecha_client_ip` filter, for a site behind a reverse proxy.

One more service is contacted only if an administrator clicks **Start free 30-day trial**, on Settings → GateCHA or in the setup notice shown while no server is configured:

5. **GateCHA Cloud** (cloud.gatecha.com), the optional hosted GateCHA. The click sends the admin's browser there with this site's address, a return address in this site's admin and a random value that protects the round trip. After sign-up and payment on that service (payments are processed by Stripe), the browser comes back with a one-time code, and your WordPress server exchanges it with cloud.gatecha.com for the GateCHA URL, API key, stats token and verify secret, which it saves in the settings. From then on, GateCHA Cloud is the GateCHA server of items 1 to 4. Because a verify secret is saved, each visitor's IP address is sent with the verification as described above, so that your visitors do not all share one rate limit; the service already receives that address when the visitor's browser fetches the challenge (item 1). Empty the Verify Secret field to stop sending it. Terms: https://gatecha.com/cgv — Privacy policy: https://gatecha.com/confidentialite

No data is sent to any third-party service. All communication is between your WordPress installation and your own GateCHA instance at the URL you configure in Settings → GateCHA.

* GateCHA source code: [https://github.com/gatecha-org/gatecha](https://github.com/gatecha-org/gatecha)

== Source Code ==

The full source of this plugin is available at [https://github.com/gatecha-org/gatecha-wordpress](https://github.com/gatecha-org/gatecha-wordpress).

The plugin's own JavaScript (`assets/js/gatecha.js`) and CSS (`assets/css/gatecha.css`) are shipped unminified and human-readable.

The plugin bundles one third-party library in minified form:

* **ALTCHA widget** — `assets/js/altcha-widget.min.js`
    * Version: 3.2.2
    * License: MIT
    * Source code: [https://github.com/altcha-org/altcha](https://github.com/altcha-org/altcha)

This is the unmodified production build distributed on npm as the [`altcha`](https://www.npmjs.com/package/altcha) package (it corresponds to the package's `dist/main/altcha.min.js` build). To obtain and review the human-readable source, run `npm install altcha@3.2.2` and inspect the package's `src/` directory on [GitHub](https://github.com/altcha-org/altcha).

== Changelog ==

= 1.7.1 =
* Fix: saving Settings → GateCHA while no GateCHA server was set switched off every form you had ticked. It could happen after emptying the server URL or API key and saving again, for another setting or with only one of the two fields filled in. The ticked forms are now kept, so they are protected again as soon as the server is back.
* If your forms were ticked and your server settings were emptied at some point under 1.7.0, check the boxes on Settings → GateCHA once.

= 1.7.0 =
* The plugin now says so when it is not protecting anything. Until a GateCHA server is set, a notice on the Plugins screen and the Dashboard, and a warning on Settings → GateCHA, tell you no form is protected yet and offer the two ways to fix it: a free 30-day GateCHA Cloud trial, no card needed, or your own server. The notice can be dismissed for good.
* The form checkboxes are greyed out until a server is set, and unlock as soon as you type its URL and API key, so everything can still be saved in one go.
* Coming back from the GateCHA Cloud sign-up, your login and comments (and the WooCommerce login, if WooCommerce is active) are protected at once. Options are only ever switched on.
* Nothing changes for sites that already have a server configured.
* Translated in German and French.

= 1.6.0 =
* Visitors blocked by "too many requests" on a busy site, or countries that all show where your site is hosted? Your WordPress server sends the verifications, so GateCHA saw all your visitors as one address. With GateCHA 0.14.0 or later, generate a verify secret on the key's page of your GateCHA dashboard and paste it in Settings → GateCHA → Verify Secret: each visitor's IP address then travels with the verification, so the rate limit is counted per visitor address and the country is the visitor's. GateCHA uses the address and discards it.
* Optional and off by default: without a verify secret, nothing about your visitors is sent and verification works exactly as before, on any GateCHA version.
* Behind a reverse proxy or a CDN, name the real visitor address with the new `gatecha_client_ip` filter (see the FAQ). The plugin itself only reads the address your web server sees, never a forwarded header.
* GateCHA Cloud: the one-click connection saves the verify secret too, when the service provides one.
* Translated in German and French.

= 1.5.0 =
* No GateCHA server yet? Settings → GateCHA now offers two ways to get one: host it yourself, free, as before, or use GateCHA Cloud, an optional paid service for businesses, hosted in France, with a free 30-day trial and no card needed. One click, sign up, and you come back with the GateCHA URL, API key and stats token filled in. The values are exchanged between your WordPress server and the service, never through the browser. Nothing is sent before you click.
* Translated in German and French.

= 1.4.1 =
* Your CAPTCHA statistics in WordPress. Paste a stats token from your GateCHA dashboard (GateCHA 0.12.0 or later) in Settings → GateCHA and a dashboard widget shows today's verified and failed submissions, the last 30 days and the top countries. The full view sits at the top of the settings page. Optional: without a token the plugin makes no new request. Translated in German and French.
* Fix: "Fail open" now really keeps forms working when the visitor's browser cannot reach GateCHA (server down or not answering, API key disabled). Before, the CAPTCHA stayed stuck and blocked the form whatever the setting. A submission without a solved CAPTCHA is only accepted once your WordPress server has confirmed GateCHA is unavailable, so skipping the CAPTCHA still gets a bot nothing while your server is up. "Fail closed" is unchanged.
* 1.4.0 was never offered as an update: it was tagged by mistake with the wrong version number.

= 1.3.0 =
* Clearer error messages for visitors. Instead of one "CAPTCHA verification failed." for everything, the plugin now says whether the "I'm not a robot" check was never completed, did not pass, or could not run because your GateCHA server is unreachable, so visitors know whether to tick the box, try again, or come back later. Translated in German and French.
* Settings → GateCHA works with screen readers: every field now has a name ("GateCHA URL", "WooCommerce — Login: Enable" instead of eighteen identical "Enable" checkboxes), hints are read with their field, and the Failure Mode options are no longer cut off.
* No change to how submissions are verified, and no setting to change.

= 1.2.0 =
* Bundled ALTCHA widget updated from 2.2.4 to 3.2.2.
* ALTCHA's own interaction signature is switched off explicitly, in line with the plugin's no-fingerprinting promise.
* Widget translations now register into the widget's i18n store, and the language follows your site locale.
* German and French translations bundled, used until a language pack from translate.wordpress.org replaces them. Previously the widget read "I'm not a robot" on every site, whatever its language.
* No change to the proof-of-work itself, which is identical in both widget versions.

= 1.1.0 =
* Optional interaction signals (HIS), off by default: the collector is loaded from your own GateCHA instance and its aggregates are forwarded to /api/v1/verify on every protected form.
* Optional rejection of submissions GateCHA flags as automated, a separate setting from collection.
* New `gatecha_his_result` action, fired with the score and the flag on every verification that carried signals, for logging your own traffic before deciding to block on it.
* Requires GateCHA 0.7.0 or later for these two settings. Older instances are unaffected and keep working as before.

= 1.0.0 =
* Initial release.
* WordPress login, registration, password reset, and comments integration.
* WooCommerce login, registration, and password reset integration.
* Contact Form 7, WPForms, Gravity Forms, Elementor Pro, Forminator, Formidable Forms, and HTML Forms integration.
* `[gatecha]` shortcode for custom form placement.

== Upgrade Notice ==

= 1.7.1 =
Fix: saving the settings without a GateCHA server no longer switches your ticked forms off.

= 1.7.0 =
Clearer first setup: the plugin tells you when no form is protected yet and how to fix it. Nothing changes for sites already configured.

= 1.6.0 =
Optional verify secret (GateCHA 0.14.0): rate limits and countries per visitor instead of one for your whole site. Nothing changes until you set it.

= 1.5.0 =
Adds an optional one-click connection to GateCHA Cloud for sites without a GateCHA server. Nothing changes for sites already configured.

= 1.4.1 =
CAPTCHA statistics on your WordPress dashboard (optional, needs GateCHA 0.12.0), and "Fail open" now keeps forms working when GateCHA cannot be reached.

= 1.3.0 =
Clearer error messages for your visitors and a settings page that works with screen readers. Nothing to reconfigure.

= 1.2.0 =
Updates the bundled ALTCHA widget to 3.2.2. Same proof-of-work, same settings; check your forms once after updating.

= 1.1.0 =
Adds optional interaction signals for spam that solves the proof-of-work. Nothing changes until you enable it under Settings → GateCHA.

= 1.0.0 =
Initial release.
