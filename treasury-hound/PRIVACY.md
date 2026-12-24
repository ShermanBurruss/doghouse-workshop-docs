# Treasury Hound — Privacy Policy

**Developer:** Doghouse Workshop  
**Effective date:** December 24, 2026  
**Applies to:** Treasury Hound v0.1.0 (pre-release/beta)

Treasury Hound is an independent Guild Wars 2 guild treasury and upgrade planning application that runs within Root. This policy explains what information the application uses, why it uses it, where it is stored, and how you can contact us about your information.

## 1. Information we collect or access

### Root community information
Treasury Hound uses the Root community and user identifiers, membership information, community owner and configured Treasury Manager permissions provided by Root to determine who can view or manage the guild connection. A device identifier is also used with the community and user identifiers to distinguish temporary API-key validation sessions.

The application does not retrieve community chat messages, attachments or member contact lists as part of its treasury features.

### Guild Wars 2 API key and account information
A community owner or authorized Treasury Manager may supply a Guild Wars 2 API key to establish a connection. The key must have Account and Guilds permissions and belong to a Guild Wars 2 account with guild-leader access to the guild being connected. We use the key to check its permissions, retrieve the account name and eligible guilds for selection, and retrieve the selected guild's information and treasury. The account name is displayed to the manager during validation; it is not included in the persistent treasury snapshot.

Use a dedicated key with only the required permissions. Treasury Hound does not request your ArenaNet password. Regular community members do not need to provide an API key to view the connected treasury.

### Guild treasury information
The application retrieves and saves the selected guild's ID, name, tag, level, membership count and capacity, favor, influence, aetherium, resonance, treasury materials and reported upgrade material requirements, associated item and upgrade names, and the date and time of the last successful update.

Treasury Hound uses this information to display treasury status, progress toward upgrades and shopping lists. A snapshot represents the latest successfully retrieved treasury, not a guaranteed real-time record of the game.

### Trading Post information
The application requests public Guild Wars 2 item, upgrade and Trading Post data to display material names and estimated shopping costs. Public price requests use item identifiers rather than a player's API key. Demo Mode uses simulated guild quantities and public market data.

### Operational and support information
The application records basic operation status messages and errors for troubleshooting. Its application-level logging is designed not to include API keys or raw authenticated API responses. Root operates the hosted infrastructure and may process service and diagnostic information under its own policies.

If you contact Doghouse Workshop, we receive the email address and information you choose to include in your correspondence. Please do not send API keys, account passwords or other secrets by email or through public GitHub issues.

## 2. How information is used
We use information to operate, support, maintain and improve Treasury Hound's stated treasury functionality; authenticate guild connections; enforce community permissions; retrieve and display treasury information; calculate material requirements and price estimates; and resolve support and privacy requests.

We do not sell personal information, use application data for targeted advertising, build profiles outside the application, or use application data to train AI models. Treasury Hound does not implement advertising or cross-site tracking.

## 3. API-key handling and security
In this beta, API keys are retained in server memory only. They are not written by Treasury Hound to its persistent datastore, browser local storage or application logs. A temporary validation session expires after 15 minutes if not completed. After a guild connection is established, the active key remains in server memory so treasury updates can be scheduled approximately every 15 minutes. The active key is discarded when the connection is disconnected or replaced, when authenticated guild access is rejected, or when the server process restarts.

The key is sent to ArenaNet's Guild Wars 2 API using an HTTPS request with an authorization header. It is not returned to regular community members. A server restart may require a Treasury Manager to enter a key again. Members may continue viewing the last saved snapshot even when there is no active key.

We use community-scoped storage and server-side authorization checks to limit access. No system can guarantee absolute security.

You may stop the app's active connection using the Disconnect Guild option if authorized, or revoke the API key through your [ArenaNet account](https://account.arena.net/applications). Revoking a key prevents subsequent authorized API use; it does not erase previously saved treasury information.

## 4. Storage and retention
Treasury Hound operates on Root-hosted infrastructure. Its saved treasury record is scoped to the applicable Root community and is replaced by subsequent successful updates or a successfully saved replacement guild connection. The current beta keeps the most recent snapshot until it is overwritten or removed; there is no automatic time-based expiration for that record. It does not maintain an intentional history of treasury snapshots.

**Disconnect Guild is not a data deletion action.** The beta intentionally retains the last saved snapshot after disconnection or loss of an active API key.

Public Trading Post quotes are held in a bounded in-memory cache, normally reused for up to two minutes; cached entries may remain in memory until eviction or server restart. Shopping-list selections are held in the running client and are not part of the saved treasury record.

Root may maintain backups and operational records as described in its own policies. We retain support correspondence only as needed to address the inquiry, maintain necessary support records, or meet applicable obligations.

## 5. Who can receive or access information
- **Authorized Root community members:** Members with access to Treasury Hound can see the configured guild's treasury information and its last saved snapshot. The community owner and designated Treasury Managers can manage the guild connection. A guild leader submitting a key should understand that the selected guild's treasury will be shared with the members who have access to the application channel.
- **Root:** Root hosts the application, provides identity and permission information, and operates and backs up its datastore. Root handles platform information under its [Privacy Policy](https://www.rootapp.com/privacy-policy) and applicable developer terms.
- **ArenaNet:** The Guild Wars 2 API receives authenticated requests necessary to validate a supplied key and obtain guild information, and public requests necessary to obtain item, upgrade and market data. See [ArenaNet's Privacy Notice](https://www.arena.net/en/legal/privacy-notice).
- **Support and legal obligations:** Doghouse Workshop may use the information supplied when you contact support to respond to your request. Information may also be disclosed as required by applicable law or valid legal process.

Treasury Hound is not designed to transmit Root community member identifiers or device identifiers to the Guild Wars 2 API. We do not publish connected guild treasury snapshots to this documentation repository or to a public website.

## 6. Your choices, corrections and deletion requests

You are not required to connect a real guild to explore Demo Mode. A Treasury Manager can replace or disconnect an active guild connection. Community administrators can control which members can access the Treasury Hound channel and who is designated as a Treasury Manager.

You can contact us to request access to, correction of, or deletion of applicable information, or to ask questions about our data handling. Email **[doghouseworkshop.support@gmail.com](mailto:doghouseworkshop.support@gmail.com)** with the subject "Treasury Hound Privacy Request." Include your Root community name and sufficient context to identify the request, but never include an API key or password. We may need to verify your identity and authority to act on behalf of a community. We will address requests promptly and coordinate with Root as needed for information held on its infrastructure.

**Beta limitation:** v0.1.0 does not yet provide a self-service permanent snapshot deletion control, and automatic uninstall cleanup has not been verified. Removing or disconnecting the app should not be treated as confirmation that stored data has been erased. If you wish to remove the beta or delete its retained information, you can contact us using the address above; we will work with Root as necessary to address the request. We are verifying the deletion and uninstall workflows before the public release.

For requests concerning Root account data or ArenaNet account data independently of Treasury Hound, please use those services' own privacy and support channels.

## 7. Changes to this policy
We will update this policy when our data practices change, including if persistent API-key storage or new features are introduced. The effective date above will reflect the latest revision. Material changes will be communicated through an appropriate application or support notice.

## 8. Contact
**Doghouse Workshop**  
Email: [doghouseworkshop.support@gmail.com](mailto:doghouseworkshop.support@gmail.com)

Treasury Hound is independently developed and is not affiliated with or endorsed by ArenaNet or Root.
