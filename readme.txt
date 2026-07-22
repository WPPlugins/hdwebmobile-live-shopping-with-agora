=== HDWebmobile Live Shopping with Agora ===
Contributors: htrxuan
Tags: live shopping, agora, livestream, commerce, woocommerce
Requires at least: 5.8
Tested up to: 7.0
Stable tag: 1.0.3
Requires PHP: 7.4
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Enable live shopping streams on your WordPress site using Agora.io.

== Description ==

HDWebmobile Live Shopping with Agora allows you to host interactive live shopping events directly on your WordPress site.
Broadcasters can feature products from WooCommerce during the stream, and viewers can chat and purchase items in real-time.

**Key Features:**
*   Live Video Streaming via Agora.io RTC.
*   Real-time Chat via Agora.io RTM.
*   Host/Broadcaster UI with camera/mic controls.
*   Product integration with WooCommerce.
*   "Floating Hearts" user engagement.
*   Analytics dashboard (viewers, duration, peak count).

== External Services ==

This plugin relies on the third-party service **Agora.io** to provide real-time video, audio, and messaging functionality, as well as usage analytics for the admin dashboard.

**What the service is and what it is used for:**
Agora.io provides the Real-Time Engagement platform required for live streaming (RTC) and real-time chat (RTM). This plugin uses these services to enable broadcasters to stream video/audio and interact with viewers. Additionally, it uses the Agora REST API (specifically `https://api.agora.io/dev/v3/usage`) to fetch and display streaming usage data in the WordPress admin dashboard.

**What data is sent and when:**
*   **Live Stream (RTC):** Real-time video and audio data are transmitted through Agora's servers whenever a stream is active.
*   **Chat Messaging (RTM):** Text messages and "like" interactions are sent through Agora's messaging servers when users communicate in the chat.
*   **Usage Analytics (REST API):** The plugin sends the Agora project ID and date ranges to `api.agora.io` to retrieve monthly usage minutes. This occurs when an administrator views the plugin's dashboard.
*   **User Identification:** A randomly generated or non-personally identifiable User ID (UID) is sent to manage connection sessions. No personal WordPress user data (like emails or passwords) is sent to Agora.

**Terms and Privacy:**
This service is provided by **Agora.io**:
*   [Agora.io Terms of Service](https://www.agora.io/en/terms-of-service/)
*   [Agora.io Privacy Policy](https://www.agora.io/en/privacy-policy/)

== Installation ==

1.  Upload the plugin files to the `/wp-content/plugins/hdwebmobile-live-shopping-with-agora` directory, or install the plugin through the WordPress plugins screen directly.
2.  Activate the plugin through the 'Plugins' screen in WordPress.
3.  Go to "Agora Live Shopping" -> "Settings" to configure your Agora App ID and Certificate.
4.  Create a new Livestream post and start selling!

== Screenshots ==

1.  Broadcaster Interface
2.  Viewer Interface
3.  Admin Dashboard

== Changelog ==

= 1.0.3 =
* Confirmed compatibility with WordPress 7.0.
