**PLUTO PRIVACY POLICY**

**Last updated:** 28 December 2026  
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

Information is not shared between communities. The only exception is a request to delete your data in every community that uses Pluto (see section 11).

**2. Who is responsible for your data?**

Root's published Developer Terms of Service and Developer Data Processing Addendum identify Root as the data controller and the app developer as the data processor.

This means Root determines the purposes and means of processing personal data, while the developer maintains Pluto and processes data as necessary to provide its features.

For requests to delete data in every community, the developer uses Cloudflare, Inc. as a service provider (see section 7).

Root's contact information and privacy details are available through [Root Support](https://www.rootapp.com/support).

For questions specifically about Pluto, you can contact the developer at **supportpluto@gmail.com**.

**3. What information does Pluto collect?**

Depending on which features are enabled and used in a community, Pluto may process the following information.

**Member information**

- Root member IDs.
- Usernames and display names.
- Bios and status texts, which the profile filter checks.
- Profile pictures and avatar information.
- Roles and membership information.
- Join dates and account age.

**Message information**

Message logging is enabled by default. Community staff can turn it off or exclude channels, roles and members. When it is enabled, Pluto can store:

- Message content, up to 4,000 characters per message.
- Message author and channel names and IDs.
- Message timestamps.
- Attachment metadata, such as file names, types and sizes, but not the actual attachment files.

When Pluto starts or its message logging settings change, it also reads the latest 50 messages of each channel, so that it can store messages it missed.

Messages can be stored even when they are sent in private channels, such as staff channels, that Pluto has permission to access.

When a message is deleted, the activity log can also contain up to 500 characters of its text. If staff have chosen a log channel, Pluto can also post a copy there.

If edit logging is enabled, Pluto can also store up to 500 characters of a message before and after an edit, and post a copy in a log channel. Edit logging is disabled by default.

**Moderation information**

Pluto may store:

- Warnings, timeouts, kicks and bans.
- Moderation reasons.
- Member and moderator IDs and names.
- Relevant message content, up to 500 characters per activity log entry.
- AutoMod matches and rule violations.
- The number of each warning given by AutoMod.
- Which messages AutoMod acted on, as message ID, member ID and time, so that no message is counted twice.
- Spam and anti-raid information.
- Profile-filter findings. The activity log contains the name, bio or status text they are about. Apart from that, Pluto keeps only a fingerprint (a SHA-256 hash) of the text, so that the same text is not reported twice.
- Activity log entries, for example about members joining or leaving, verification, role changes and changed settings.

Relevant message content can be stored even when message logging is disabled, because the activity log records messages that break a rule.

Moderation reasons written by staff may contain additional information entered by those staff members. Reasons given by automatic rules only say in general what happened, such as "Using a word that isn't allowed", and do not repeat what a member wrote. Automatic reasons from before version 0.1.32 can contain a partly hidden word or the name of a linked website from a message. They are not changed afterwards.

**Image moderation information**

The NSFW image moderation feature is optional and disabled by default. If it is enabled, Pluto checks images uploaded in messages. Depending on the settings, it may also download publicly accessible images linked in messages. All images are checked locally.

When this happens:

- The original image is temporarily held in memory for processing.
- Pluto does not send the image to an external AI classification service.
- A small, blurred 24×24 preview may be stored when an image is flagged.
- The preview is subject to the applicable retention period.

**Other information**

Pluto may also process:

- Counting game scores and mistakes, who counted last and who has to pause.
- Community settings and configuration.
- Staff permissions and moderation actions.
- Scheduled and sticky message content.
- Staff browser time-zone settings used for scheduling or night mode.
- Verification data, such as the join time, failed attempts, a personal code and a temporary role.
- Requests to delete personal data, with the member's ID and the relevant dates.
- Which of Pluto's posts in channels are about which member, and when the member text in them was written, so that Pluto can delete them on request and remove the text on time. For some posts from before version 0.1.28, this includes a copy of their text for at most 90 days.
- Names in the list of the latest 15 tasks, such as adding a role to many members.
- Notes about unfinished actions, such as a new member still to be welcomed or given a verification code, a role still to be added, a message still to be deleted, a punishment still to be carried out, or channel permissions still to be restored after a timeout or lockdown.
- Daily totals of messages, joins, leaves and moderation actions, without names.

Scores, streaks and running games of the minigames stay on the device they are played on. Pluto's server doesn't receive them, and everyone can delete their own there with the “Clear” button.

**4. What information does Pluto not collect?**

Based on the audited Pluto 1.0.0 code, Pluto does not directly collect:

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

Pluto's own code does not send diagnostic information to Sentry, an error-reporting service. Root's client toolkit lists Sentry as an allowed connection, and the audit did not establish whether Root uses it.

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
- Carrying out requests to delete personal data.

Root, as the data controller under its published developer terms, is responsible for determining the appropriate legal basis for processing.

**6. How long is information stored?**

Retention depends on the type of information and the community's settings.

| Information | Retention |
|---|---|
| Ordinary message copies | 7 days after sending by default; configurable from 1 to 30 days |
| Deleted messages | 7 days after deletion by default; configurable from 1 to 30 days after deletion |
| Edited message records | As long as the activity log, but at most 90 days after the message was written, if edit logging is enabled |
| Activity logs | 90 days by default; configurable from 1 to 365 days |
| Member text and image previews in activity logs | As long as the activity log, but at most 90 days after the text was written |
| Warnings, timeouts, kicks and bans, including activity log entries that record them | Permanently, also after a deletion request |
| Moderation reasons | Permanently, as part of the warning, timeout, kick or ban |
| Counting scores | Until cleared or erased |
| Counted violations | 30 days |
| Notes on which messages AutoMod acted on | 30 days |
| Profile-filter findings | Until corrected, the member leaves, or erasure is performed |
| Verification data | Until the member is verified or leaves, or erasure is performed |
| List of tasks | The latest 15 tasks |
| Community settings and stored IDs | No fixed automatic expiration |
| Messages posted in community channels | Until manually deleted, or until Pluto deletes its posts about a member after a deletion request |
| Member text in Pluto's posts in community channels | At most 90 days after the text was written |
| Notes on which posts are about which member | Until the post is deleted, or for about 90 days once Pluto can no longer see its channel |
| Notes about unfinished actions | Until the action is finished or given up; in a channel that Pluto can no longer see, after about 90 days |
| Deletion requests in each community | 100 days after the deletion |
| Deletion requests on the deletion server (see section 7) | 90 days after the request; backups up to 30 more days |
| Note that a member's data was erased | 30 days, so that older messages are not stored again |
| Daily totals without names | 100 days |

Deleted messages use the same setting as ordinary message copies. If message logging is turned off, ordinary message copies are deleted within about a minute.

Pluto keeps at most 60,000 message copies and 200,000 activity log entries per community. It also deletes the oldest ones when its database for a community grows beyond about 400 MB. In very active communities, the oldest ones may therefore be deleted earlier. This does not apply to entries that record a warning, timeout, kick or ban.

These retention periods describe Pluto's audited 1.0.0 behavior. Older versions may behave differently.

Root's backup retention periods have not been established by the audit.

**Automatic deletion of member text after 90 days**

Pluto does not keep a copy of what a member wrote for longer than 90 days, no matter what the community's settings are. This covers stored messages, member text and image previews in the activity log, and copies in Pluto's posts in channels, such as log channels. What happened can stay visible without the text.

- If Root does not allow Pluto to change or delete a post, Pluto tries again every hour and informs staff in its health check.
- If Pluto can no longer see a channel, it removes the text from its posts there as soon as it can see the channel again. After about 90 days, it no longer waits for that.
- Pluto can only do this while it is running in the community.
- It does not cover member names, the original messages in Root, the reasons of warnings, timeouts, kicks and bans (see section 3), or announcements, scheduled messages and sticky messages that staff publish through Pluto.

**Permanent moderation records**

Warnings, timeouts, kicks and bans are part of a community's moderation history. Pluto keeps them permanently in every community, also after a member leaves or has their data deleted. Pluto does not delete these records or change what they say. It only adds when and why one of them ended.

If an automatic rule punishes a member, the record of the punishment stays. The activity log entry about what the rule found is deleted with the activity log.

**7. Who can access the information?**

**Root**

Root hosts Pluto and its databases and may process information as the data controller and hosting provider. To carry out its actions, Pluto passes information to Root, such as general ban reasons, notifications and posts in channels.

**Community staff**

Staff members with any Pluto permission can access the member list, punishments, the activity log and deleted-message records in Pluto.

Activity log entries and deleted messages from a channel are only shown to staff who can see that channel in Root. The community owner and roles with full control of the community can see all of them.

Punishments with their reasons, and activity log entries that do not belong to a channel, are visible to every staff member with any Pluto permission. An automatic reason from before version 0.1.32 can therefore contain a partly hidden word or the name of a linked website from a channel that a staff member cannot see.

Pluto does not currently provide separate read permissions for individual log categories.

If staff choose log channels, everyone who can see such a channel can read what Pluto posts there. A post leaves out the details if not everyone there can see the channel it is about.

**Community members**

Members can see information made available through community channels, their own punishments and their own counting scores. For their own punishments, Pluto does not show them the moderator's name.

Members who can see the counting channel can also see the names, profile pictures and scores of the five best counters.

Members can also see the status of their own deletion request.

**External websites**

If optional image moderation is enabled, Pluto may request images from external websites to process them. Pluto does not add any information about members to these requests.

**GitHub**

Pluto loads this Privacy Policy from GitHub when someone opens it in the app. The request comes from Pluto's server and contains no information about members.

**Cloudflare**

If you ask for your data to be deleted in every community that uses Pluto, your Root user ID and the time of your request are sent to a server that the developer runs at Cloudflare, Inc. in the United States. This policy calls it the deletion server. Pluto in the other communities reads the request there.

The deletion server does not receive your name, your messages or the name of your community.

**Developer**

The developer may encounter error messages while maintaining Pluto. If a community has enabled developer logging, they appear in Root's Developer Portal. They can contain technical details such as IDs.

The developer can also access the deletion server, which holds Root user IDs and the times of requests.

The audited code did not reveal a hidden developer master account or a mechanism for secretly sending community databases to an external service.

The audit did not establish whether Root's Developer Portal provides additional access or how long its logs are retained.

Pluto does not sell personal information or use it for advertising or AI training.

**8. Notifications**

Pluto sends moderation notifications through Root's notification system. It also sends notifications about verification and deletion requests, and staff can choose to be alerted about raids and lockdowns.

Notifications can appear on a lock screen. By default, moderation notifications therefore only say what happened, with a short, general reason, such as "spam", and the length of a timeout or ban. They do not include message content, words or links from messages, reasons written by staff, or the moderator's name.

The general reason depends on the kind of automatic rule, or staff choose it from a fixed list. For a ban, Root receives the same general reason. Members of the community can see the full reason in their own record in Pluto.

Staff may customize notification text, which could include additional information.

Root and its notification delivery providers handle notification delivery. Their specific notification retention periods have not been established by the audit.

**9. Security**

Pluto uses security measures that include:

- Root authentication.
- Separate databases for individual communities.
- Server-side permission checks, including which channels staff members can see in Root.
- Request limits.
- Automatic cleanup of expired records.
- Database overwriting for certain expired or erased records.
- Automatic deletion of member text after at most 90 days.
- General reasons instead of message content in moderation notifications.
- Protection against the deletion or alteration of moderation records in the database.
- A secret key, encrypted connections and encrypted storage for the deletion server.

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

Every member can request the deletion of their personal data directly in Pluto (see section 11). Pluto does not currently provide built-in self-service tools for accessing, exporting or correcting all personal information.

Members can view their own punishments and counting scores.

For privacy requests relating to data processed by Pluto, contact Root through its support channels. You can also contact the developer at **supportpluto@gmail.com**. Root's terms require the developer to forward such requests to Root.

**11. Deleting your information**

**Automatic cleanup**

Pluto automatically cleans up expired information approximately once per minute while the app is running. Some cleanup may happen after a restart.

Leaving a community does not immediately delete most stored information.

**Requesting deletion in Pluto**

Every member can ask for their personal data to be deleted, including staff and members who are timed out or not verified. Members find "Delete your data" when they open Pluto. Staff find it under "Your data".

You can choose this community only or every community that uses Pluto.

- Your data is deleted 48 hours after your request. A request cannot be taken back.
- If you change from this community to every community while you are waiting, the 48 hours start again.
- Pluto shows you the date and sends you a notification. The community's staff are also notified and can see your name.
- If you cannot open Pluto, for example because you are banned, an administrator of the community can make the request for you, for that community only.

Pluto then deletes:

- Stored copies of your messages.
- Activity log entries about you, and your name in entries about what you did.
- Counted violations, notes on which messages AutoMod acted on, profile-filter findings, counting scores and verification data.
- Your name in the list of tasks and in a running lockdown.
- Pluto's posts about you in channels, such as copies of your deleted messages. If Pluto cannot see a channel at that time, it deletes its posts there as soon as it can see the channel again, within about 90 days.

Warnings, timeouts, kicks and bans are kept permanently (see section 6), and warnings given by AutoMod still count afterwards (see section 14). The same applies to activity log entries and posts that only record a punishment. If you are a moderator, your name also stays in the punishments you gave or lifted.

What you do after the deletion is stored as usual.

**Every community that uses Pluto**

If you choose every community, your request goes through the deletion server described in section 7. Pluto in the other communities checks this server about every 15 minutes, stores your request and deletes your data 48 hours after your request.

- Your request also reaches communities you have never joined. Staff there are not told who you are if Pluto does not know your name.
- The deletion server deletes your Root user ID and the time of your request after 90 days. Backups of them are deleted within 30 more days.
- Each community keeps a record of the request for 100 days after the deletion, so that it is not carried out twice.
- Communities that use a Pluto version before 0.1.30 are only reached after they update.
- The deletion can take longer if the deletion server or a community's Pluto is unavailable.

**Erasure by administrators**

The community owner and administrators can use member-erasure functionality to remove most stored information associated with a member immediately. Warnings, timeouts, kicks and bans are kept permanently, like after a deletion request.

It does not delete Pluto's posts in channels.

**What may remain**

Deletion requests and erasure may not remove everything.

Some information may remain in:

- Records of warnings, timeouts, kicks and bans.
- Messages you wrote in community channels.
- Pluto's posts that cannot be matched to you, that Pluto is not allowed to delete or that are in channels it can no longer see, and its notes about them.
- IDs stored in community settings.
- References to the member inside other people's messages or staff-written reasons.
- Root's own systems.
- Root's backups.

Root's documentation states that uninstalling an app deletes the app, its channel and associated data. This includes the community's moderation records in Pluto. However, Pluto does not currently perform its own complete uninstall cleanup, and messages posted in other channels may remain, including member text in them.

The retention period for Root's backups has not been established.

**12. Children and age requirements**

Root's published rules specify a minimum age of 16.

Pluto does not independently verify members' ages.

**13. International data transfers**

Root's published documentation states that hosting and storage take place in the United States.

The database of the deletion server is also located in the United States. Cloudflare's published Data Processing Addendum includes standard contractual clauses for transfers of personal data protected by European data protection law.

The audit did not establish which specific legal safeguards or transfer mechanisms apply to international data transfers to Root.

If optional image moderation is enabled, image requests may also reach external websites located in other countries.

**14. Automated moderation and appeals**

Pluto includes automated moderation features.

Depending on community settings, these features may automatically issue warnings, timeouts, kicks or bans without a moderator manually approving each action.

By default, a message that breaks one or more AutoMod rules leads to one warning. These warnings add up over all rules, and their number decides what happens:

- 1st and 2nd warning: the message is deleted.
- 3rd warning: the message is deleted, and the member cannot write for 1 hour.
- 4th and 5th warning: the message is deleted, and the member cannot write for 1 day.
- 6th warning: the message is deleted, and the member is permanently banned.

Community staff can change these steps, give single rules a punishment of their own, and let warnings given by staff count as well. Pluto notifies members of every warning that AutoMod gives them.

Warnings do not expire, but staff can remove them. A removed warning stays in the record and no longer counts.

Automated decisions can sometimes be incorrect.

Pluto does not currently include a built-in appeal or human-review system.

If you believe a moderation action was incorrect, you can submit an appeal directly through the Root app or contact the developer at **supportpluto@gmail.com**.

**15. Changes to this Privacy Policy**

This Privacy Policy may be updated when Pluto's features, data processing or privacy practices change.

Important updates will be announced in Pluto's update logs inside the app, which community staff can see. Every member can read the current version of this policy in Pluto.

This policy describes Pluto version 1.0.0. Older versions may have different privacy and data-retention behavior.

**Policy URL:** https://github.com/Walz007/pluto-privacy

**16. Contact**

For questions, concerns or privacy requests relating to Pluto:

**Developer:** gonk  
**Privacy email:** supportpluto@gmail.com  
**Privacy Policy:** https://github.com/Walz007/pluto-privacy

For matters relating to Root's own services and data processing, contact [Root Support](https://www.rootapp.com/support).
