**PLUTO PRIVACY POLICY**

**Last updated:** 26 December 2026  
**Developer:** gonk  
**Privacy contact:** supportpluto@gmail.com  
**Privacy Policy:** https://github.com/Walz007/pluto-privacy

---

**1. About Pluto**

Pluto is a moderation and community management app for Root communities.

It provides features such as:

- Moderation tools, including warnings, timeouts, kicks and bans.
- Message logging and deleted-message history.
- AutoMod, spam protection and anti-raid features.
- Member verification.
- Welcome, scheduled and sticky messages.
- Counting games and community statistics.

Some moderation actions can happen automatically without a moderator manually approving each action.

Pluto runs separately for each community. Root hosts the app and its associated database for each community.

**2. Who is responsible for your data?**

Root's published Developer Terms and Data Processing Agreement identify Root as the data controller and the app developer as the data processor.

This means Root determines the purposes and means of processing personal data, while the developer maintains Pluto and processes data as necessary to provide its features.

Root's contact information and privacy details are available through [Root Support](https://rootapp.gg).

For questions specifically about Pluto, you can contact the developer at **supportpluto@gmail.com**.

**3. What information does Pluto collect?**

Depending on which features are enabled and used in a community, Pluto may process the following information.

**Member information**

- Root member IDs.
- Usernames and display names.
- Profile pictures and avatar information.
- Roles and membership information.
- Join dates and account age.

**Message information**

When message logging is enabled, Pluto can store:

- Message content.
- Message author and channel IDs.
- Message timestamps.
- Attachment metadata, but not the actual attachment files.

Messages can be stored even when they are sent in private staff channels that Pluto has permission to access.

If edit logging is enabled, Pluto can also store up to 500 characters of a message before and after an edit.

**Moderation information**

Pluto may store:

- Warnings, timeouts, kicks and bans.
- Moderation reasons.
- Member and moderator IDs and names.
- Relevant message content.
- AutoMod matches and rule violations.
- Spam and anti-raid information.
- Profile-filter findings and fingerprints.

Moderation reasons written by staff may contain additional information entered by those staff members.

**Image moderation information**

If the optional NSFW image moderation feature is enabled, Pluto may download publicly accessible images linked in messages to check them locally.

When this happens:

- The original image is temporarily held in memory for processing.
- Pluto does not send the image to an external AI classification service.
- A small, blurred 24×24 preview may be stored when an image is flagged.
- The preview is subject to the applicable retention period.

**Other information**

Pluto may also process:

- Counting game scores.
- Community settings and configuration.
- Staff permissions and moderation actions.
- Scheduled message content.
- Staff browser time-zone settings used for scheduling or night mode.

**4. What information does Pluto not collect?**

Based on the audited Pluto 0.1.25 code, Pluto does not directly collect:

- IP addresses.
- Device or browser information for tracking.
- Email addresses or phone numbers.
- Real names or dates of birth.
- Payment information.
- Private direct messages.
- Voice or video communications.
- Cookies or advertising identifiers.
- Location information.

Pluto does not operate its own advertising, analytics or AI-training service.

Root may independently collect technical and account information under its own privacy policy. Any separate data collection by Root is outside Pluto's direct collection.

The audit also did not establish whether Root's client toolkit sends diagnostic information to Sentry.

**5. Why does Pluto process this information?**

Pluto processes information to provide its community features, including:

- Moderating members and enforcing community rules.
- Detecting spam, raids and suspicious activity.
- Keeping moderation records.
- Reviewing deleted messages when necessary.
- Supporting member verification.
- Managing counting games and community features.
- Providing scheduled and automated messages.
- Maintaining security and preventing abuse.

Root, as the data controller under its published developer terms, is responsible for determining the appropriate legal basis for processing.

**6. How long is information stored?**

Retention depends on the type of information and the community's settings.

| Information | Retention |
|---|---|
| Ordinary message copies | 7 days by default; configurable, up to 30 days |
| Deleted messages | 7 days after deletion by default; configurable, up to 90 days after deletion, but never beyond 90 days after the original message |
| Edited message records | Up to 90 days, if edit logging is enabled |
| Activity logs | 90 days by default; configurable from 1 to 365 days |
| Member text in activity logs | Maximum 90 days |
| Moderation cases | No automatic expiration |
| Moderation reasons | No automatic expiration, except reasons repeating member message text are shortened after a maximum of 90 days |
| Counting scores | Until cleared or erased |
| Counted violations | 30 days |
| Profile-filter findings | Until corrected, the member leaves, or erasure is performed |
| Community settings and stored IDs | No fixed automatic expiration |
| Messages posted in community channels | Until manually deleted |

These retention periods describe Pluto's audited 0.1.25 behavior. Older versions may behave differently.

Root's backup retention periods have not been established by the audit.

**7. Who can access the information?**

**Root**

Root hosts Pluto and its databases and may process information as the data controller and hosting provider.

**Community staff**

Staff members with any Pluto permission can access Pluto moderation logs and deleted-message records.

This access can include information from channels they cannot normally view through Root itself.

Pluto does not currently provide separate read permissions for individual log categories or channels.

**Community members**

Members can see information made available through community channels, their own punishments and their own counting scores.

**External websites**

If optional image moderation is enabled, Pluto may request images from external websites to process them.

**Developer**

The developer may encounter error messages while maintaining Pluto.

The audited code did not reveal a hidden developer master account or a mechanism for secretly sending community databases to an external service.

The audit did not establish whether Root's Developer Portal provides additional access or how long its logs are retained.

Pluto does not sell personal information or use it for advertising or AI training.

**8. Notifications**

Pluto sends moderation notifications through Root's notification system.

By default, notifications use general moderation reasons and do not include the full message content or moderator name.

Staff may customize notification text, which could include additional information.

Root and its notification delivery providers handle notification delivery. Their specific notification retention periods have not been established by the audit.

**9. Security**

Pluto uses security measures that include:

- Root authentication.
- Separate databases for individual communities.
- Server-side permission checks.
- Request limits.
- Automatic cleanup of expired records.
- Database overwriting for certain expired or erased records.
- General moderation notifications that avoid exposing unnecessary message details.

Connections between users and Root use TLS according to Root's published documentation.

The audit did not establish whether Root encrypts databases and backups at rest.

No security system can guarantee complete protection against every possible threat.

**10. Your privacy rights**

Depending on applicable privacy laws, you may have rights to:

- Request access to your personal information.
- Request a copy of your information.
- Request corrections.
- Request deletion.
- Object to certain processing.
- Request restrictions on processing.
- Lodge a complaint with a relevant data protection authority.

Pluto does not currently provide built-in self-service tools for accessing, exporting, correcting or deleting all personal information.

Members can view their own punishments and counting scores.

For privacy requests relating to data processed by Pluto, contact Root through its support channels. You can also contact the developer at **supportpluto@gmail.com**.

**11. Deleting your information**

Pluto automatically cleans up expired information approximately once per minute while the app is running. Some cleanup may happen after a restart.

Community administrators can use member-erasure functionality to remove most stored information associated with a member.

However, erasure may not remove everything.

Some information may remain in:

- Messages already posted in community channels.
- IDs stored in community settings.
- References to the member inside other people's messages or staff-written reasons.
- Root's own systems.
- Root's backups.

Member erasure may also be unavailable while an active ban or timeout exists.

Leaving a community does not immediately delete most stored information.

Root's documentation states that uninstalling an app deletes the app, its channel and associated data. However, Pluto does not currently perform its own complete uninstall cleanup, and messages posted in other channels may remain.

The retention period for Root's backups has not been established.

**12. Children and age requirements**

Root's published rules specify a minimum age of 16.

Pluto does not independently verify members' ages.

**13. International data transfers**

Root's published documentation states that hosting and storage take place in the United States.

The audit did not establish which specific legal safeguards or transfer mechanisms apply to international data transfers.

If optional image moderation is enabled, image requests may also reach external websites located in other countries.

**14. Automated moderation and appeals**

Pluto includes automated moderation features.

Depending on community settings, these features may automatically issue warnings, timeouts, kicks or bans without a moderator manually approving each action.

Automated decisions can sometimes be incorrect.

Pluto does not currently include a built-in appeal or human-review system.

If you believe a moderation action was incorrect, you can submit an appeal directly through the Root app or contact the developer at **supportpluto@gmail.com**.

**15. Changes to this Privacy Policy**

This Privacy Policy may be updated when Pluto's features, data processing or privacy practices change.

Important updates will be announced in Pluto's update logs inside the app.

This policy describes Pluto version 0.1.25. Older versions may have different privacy and data-retention behavior.

**Policy URL:** https://github.com/Walz007/pluto-privacy

**16. Contact**

For questions, concerns or privacy requests relating to Pluto:

**Developer:** gonk  
**Privacy email:** supportpluto@gmail.com  
**Privacy Policy:** https://github.com/Walz007/pluto-privacy

For matters relating to Root's own services and data processing, contact [Root Support](https://rootapp.gg).
