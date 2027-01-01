# 🎮 FreeGame Radar
## Privacy Policy

**Last Updated:** January 1, 2027  
**Version:** 1.2  
**Developer:** Krishna Kangane  
**Telegram Bot:** *A potentially unsafe link has been removed*

### 1. Introduction

Welcome to **FreeGame Radar**!

FreeGame Radar is a free, independently developed Telegram bot that helps users discover limited-time free-game giveaways from popular gaming platforms, including Steam, Epic Games Store, GOG, and itch.io.

This Privacy Policy explains what information the bot processes, how it is used and stored, and what choices users have regarding their information.

FreeGame Radar is a personal, non-commercial hobby project developed and maintained by Krishna Kangane.

By using the bot, you acknowledge the data-handling practices described in this policy.

### 2. Information We Collect and Process

FreeGame Radar processes limited information necessary to manage subscriptions and deliver game notifications.

**2.1. Telegram Chat ID**

When you interact with the bot, your Telegram Chat ID is used to:

- Identify your subscription.
- Deliver game giveaway notifications.
- Manage subscription preferences.
- Prevent duplicate notifications.

Your Chat ID is stored in the bot's private subscription and notification records.

**2.2. Subscription Information**

The bot maintains your subscription status based on commands such as:

- `/start` - Subscribe to notifications.
- `/stop` - Unsubscribe from notifications.
- `/status` - Check subscription status.
- `/help` - View available commands.

**2.3. Notification History**

FreeGame Radar maintains records identifying which game giveaways have already been successfully delivered to individual subscribers.

These records help prevent repeated notifications for the same giveaway.

**2.4. Telegram Account Information**

When you interact with the bot, Telegram may provide information such as your display name, username, Chat ID, and message content.

The current application does not intentionally maintain a separate database of Telegram user profiles or conversation histories.

### 3. How We Use Your Information

Information processed by FreeGame Radar is used exclusively to:

- Register and manage subscriptions.
- Deliver free-game giveaway notifications.
- Prevent duplicate notifications.
- Process supported Telegram commands.
- Retry unsuccessful notification deliveries.
- Maintain and troubleshoot the bot.

FreeGame Radar does not use subscriber information for advertising, profiling, or marketing campaigns.

We do not sell personal information.

### 4. How Notifications Work

When you subscribe using `/start`, FreeGame Radar retrieves information about currently available game giveaways.

New subscribers receive notifications about eligible giveaways available at the time their subscription is processed.

After the initial notifications, subscribers receive alerts about newly detected giveaways or eligible offers they have not previously received.

Each subscriber's notification history is tracked independently.

**Notification timing**

The bot uses GitHub Actions to check for giveaways approximately once every hour.

Actual execution and notification delivery times may vary because of scheduling delays, API availability, and network conditions.

FreeGame Radar does not guarantee immediate or uninterrupted notification delivery.

### 5. Data Storage and Security

FreeGame Radar uses GitHub to run its automation and maintain application data.

The following files are stored in a private GitHub repository:

**subscribers.json**

Contains:
- Active subscriber Chat IDs.
- Telegram update-processing information.
- Subscription-related configuration.

**notified_games.json**

Contains:
- Giveaway notification identifiers.
- Per-user notification history.
- Records used to prevent duplicate alerts.

The Telegram bot token is stored using GitHub Actions Secrets rather than being embedded directly in the application source code.

External API requests use HTTPS.

Access controls and security measures are used to reduce unauthorized access. However, no internet-connected system can guarantee absolute security.

GitHub may retain repository history, workflow logs, and related information according to its own policies.

### 6. Third-Party Services

FreeGame Radar relies on external services to operate.

**Telegram**

Telegram provides the messaging platform and Bot API used to receive commands and deliver notifications.

**GitHub**

GitHub Actions executes the Python automation, while GitHub repositories store application configuration and notification records.

GitHub Pages hosts this Privacy Policy.

**Game Information Providers**

FreeGame Radar retrieves publicly available giveaway information from:

- Epic Games Store
- FreeToKeep.gg
- GamerPower

These services operate independently and may have their own privacy policies and terms of service.

FreeGame Radar does not require users to connect their gaming accounts to the bot.

### 7. Information We Do Not Require

FreeGame Radar does not ask users to provide:

- Phone numbers.
- Email addresses.
- Payment information.
- Banking information.
- Gaming account passwords.
- Steam or Epic Games login credentials.
- Physical addresses.
- Device location.

Telegram may independently process account and device information under its own privacy policy.

### 8. Subscription Management

Users control whether they receive FreeGame Radar notifications.

**Subscribe**

Send `/start` to activate notifications.

**Unsubscribe**

Send `/stop` to stop receiving future giveaway notifications once the command is processed.

**Check Subscription**

Send `/status` to check whether your subscription is active.

**Resubscribe**

Users who previously unsubscribed may send `/start` to reactivate notifications.

Previously recorded notification history may be used to avoid resending giveaways already delivered before unsubscribing.

### 9. Data Retention and Deletion

FreeGame Radar retains subscription information and notification records as needed for its current functionality.

When a user sends `/stop`:

- Their Chat ID is removed from the active subscriber list.
- Future giveaway notifications are stopped once the command is processed.
- Previously recorded notification history may remain stored to prevent duplicates if the user subscribes again.

**Important:** Unsubscribing does not automatically erase all historical records associated with a Telegram Chat ID.

The bot does not currently provide an automated command for permanently deleting historical notification records.

Users who wish to request access to or deletion of information maintained by FreeGame Radar may contact the developer through the bot's published project or developer contact channel.

Deletion requests will be reviewed and handled as applicable, taking into account technical limitations and relevant legal obligations.

Information previously processed by Telegram or GitHub may remain subject to those providers' separate retention policies.

### 10. Giveaway Information and Accuracy

FreeGame Radar provides giveaway notifications for informational purposes.

Game information is collected from third-party APIs and publicly available promotional sources.

The developer cannot guarantee:

- That every giveaway will be detected.
- That every listed game remains available.
- That giveaway prices and expiry dates are always accurate.
- That offers are available in every country.
- That notifications will arrive before an offer expires.

Users should verify giveaway availability and eligibility on the official gaming platform before claiming an offer.

FreeGame Radar does not automatically claim, purchase, or redeem games on behalf of users.

### 11. Children's Privacy

FreeGame Radar is intended for users who are permitted to use Telegram and the relevant gaming platforms under their applicable terms and age requirements.

The bot does not intentionally request information about users' ages or collect information specifically for identifying children.

### 12. Your Privacy Choices

Users may:

- Subscribe or unsubscribe using Telegram commands.
- Check their subscription status.
- Stop interacting with or block the bot.
- Request information about stored subscription data.
- Request deletion of information maintained by the developer.

Requests involving information controlled independently by Telegram, GitHub, or other third-party services may need to be directed to those providers.

### 13. Independent Project Disclaimer

FreeGame Radar is an independent, non-commercial hobby project.

It is not affiliated with, sponsored by, endorsed by, or officially associated with:

- Telegram
- Valve or Steam
- Epic Games
- GOG
- itch.io
- FreeToKeep.gg
- GamerPower

All trademarks, game titles, and platform names belong to their respective owners.

### 14. Changes to This Privacy Policy

This Privacy Policy may be updated when FreeGame Radar introduces new features, changes its data-handling practices, or integrates additional services.

Significant changes will be reflected in the updated policy published on the project's GitHub Pages website.

The latest revision date will appear at the beginning of this document.

### 15. Contact and Privacy Requests

**Developer:** Krishna Kangane  
**Project:** FreeGame Radar  
**Telegram:** *A potentially unsafe link has been removed*

For privacy-related questions or data deletion requests, users should use the developer contact method published alongside this policy.

---

**FreeGame Radar 🎮**  
*Never Miss a Free Game!*

**Privacy matters. Game more, spend less.**
