---
layout: default
title: Discord Server Setup
description: "Connect your Discord server to Bracket Control and use Automatic or Manual Setup to configure optional channels for teams, brackets, drafts and match results."
permalink: /guides/server-setup/
---
# Discord Server Setup

[Watch the Automatic Server Setup video tutorial]({{ '/guides/tutorials/automatic-server-setup/' | relative_url }}) for screenshots of the optional channel wizard, review screen and final checks.

Connect your server, then configure only the features your community uses. **Every Discord channel is optional.** No registration role, player-registration channel or verification message is needed.

## Connect and choose a method

1. Sign in with Discord and open **Your Discord servers**.
2. On a server marked **Not connected**, select **Connect server**. You need Manage Server or Administrator permission in Discord. The **Connect Discord Server** dialog shows the selected server's icon and name.
3. Select **Invite Bot** if the bot still needs to join. Approve the invitation in Discord and return to Bracket Control. If the bot is already in the server, select **Connect Installed Bot** to verify its access.
4. Verification progress and errors appear in the dialog. You can close it with the close button, Escape or a click outside it. If you cancel the invitation in Discord, the dialog shows the cancellation when you return and lets you try again.
5. After successful verification, the dialog closes and the server card updates. Open **Complete server setup**, or **Server settings → Open Server Setup**.
6. Choose **Automatic Setup** to use and customise the recommended layout, or **Manual Setup** to select resources you have already created in Discord.

Manual Setup keeps existing channel names and permissions. Existing channels default to **Keep Current Location**; only separately approved moves change their location. Use **Refresh Discord inventory** after making changes in Discord.

## Reconnect a disconnected server

The **Disconnected servers** section lists previously connected servers that Bracket Control can no longer access. Servers awaiting their first connection are marked **Not connected** on their cards.

Removing the Bracket Control bot in Discord disconnects the server automatically. It leaves the active server selector, and Discord-dependent registration, notifications, channel updates and draft automation pause. Tournament records, completed brackets, teams and match results are kept. Existing history links still follow the tournament's access settings.

If you still manage the Discord server, open **Your Discord servers**, find it under **Disconnected servers**, and select **Reconnect Discord Bot**. Complete the Discord installation and return to Bracket Control. If someone has already invited the bot back, open **Server settings** and select **Check bot connection**.

Bracket Control keeps the original community and its settings. Review any channel or role warnings in **Server settings** and correct them in Discord or update the saved selections. Reconnecting uses valid existing settings and skips outdated one-off messages. Review any interrupted tournament before continuing.

A permanently deleted Discord server cannot be reconnected. Connect a replacement server as a new community, even if it has the same name. The original tournament history stays with the original Discord server.

## Choose optional channels

| Setting | Purpose |
| --- | --- |
| Team Registration and Management | Captains enter ready-made teams and manage their teams. |
| Tournament Announcements | General tournament announcements. |
| Registered Teams | Approved team lists. |
| Bracket Updates | Bracket images and updates. |
| Standings | Rankings and weekly ladders. |
| Match Results | Results and scoresheets. A channel named #claim-rank can be used here. |
| Staff Approvals | Private staff notifications for team applications. |
| Support Ticket Panel | Entry point for private support tickets. |
| Draft Voice Waiting Room | Optional waiting room for draft voice automation. |

Choose **Not Required** for unused features. Website-only organisers can leave every channel unused. Draft-only communities can configure a waiting room without team-registration or staff-approval channels. Standard tournament communities can choose team registration, announcements and results as needed.

Keep Staff Approvals private. If you enable support tickets, select its panel channel, private category and support staff settings. Choose categories only where needed. Existing configured channels and support settings remain available.

### Understand the category preview

The preview groups channels by their proposed Discord location and shows each channel's purpose and action. The preview uses your selected Discord names and updates immediately when you change a selection, edit a proposed name or enable or disable Support Tickets. The same grouping appears on **Review & Confirm**.

| Recommended category | Default channels |
| --- | --- |
| 🏆 BRACKET CONTROL | `team-registration`, `tournament-announcements`, `registered-teams`, `bracket-updates`, `standings`, `match-results` |
| 📋 COMMUNITY SUPPORT | `tournament-support`, when Support Tickets are enabled |
| 🔒 STAFF MANAGEMENT | `pending-approvals` |
| 🎫 SUPPORT TICKETS | Private channels created when members open tickets |
| 🔊 TOURNAMENT VOICE | Draft Waiting Room, with temporary captain and team rooms created as needed |

Check the action beside each resource:

- **Create:** Bracket Control will create a new channel or category after approval. New channels show the selected category, or say they will be created without one.
- **Reuse:** Bracket Control will use the selected existing resource. Existing channels default to **Keep Current Location** and appear under their actual current category.
- **Move — Explicit Approval Required:** An existing channel will move only after its separate acknowledgement and the normal setup confirmation. The acknowledgement names the channel and its original and proposed categories. Permissions are kept without synchronising them to the destination.
- **Not Required:** The resource will not be configured. Disabled optional channels are not created; disabling Support Tickets creates no support channel, ticket category or panel.
- **Created When Needed:** Individual private ticket channels are created only when a member opens a ticket. Existing draft voice automation can create temporary captain and team rooms when required, in the waiting room's actual category. Setup does not create these temporary rooms.

Automatic Setup offers creation and reuse. Manual Setup only selects existing resources; enabling tickets or draft voice still allows their existing workflows to create channels later when needed. Review the grouped actions before approving the existing confirmation checkbox.

### Customise the proposed layout

In Automatic Setup, select **Use Recommended Layout** to fill in the recommended channel and category choices in one action. Support Tickets remain opt-in. Select **Not Required** for individual features you do not use.

For any resource set to **Create**, edit its **Proposed name** or use **Restore default name**. Select **Add custom category** to add another category, then enter its name and choose public or private staff access. Public access lets members read text channels and connect to voice. Private staff access is restricted to authorised tournament staff. The separate support ticket category uses the configured support role. Each custom category becomes available in the placement menus. Use **Remove custom category** after reassigning any channels that use it.

Select **Reset to Default Layout** and confirm to restore the proposed names and recommended placements. The reset clears unused category proposals and preserves optional feature choices and existing channel assignments.

### Fit your existing server structure

Every configured channel has a **Category for ...** dropdown. It lists the server's existing categories, recommended and custom category proposals in Automatic Setup, **No Category**, and **Keep Current Location** for existing channels. The current location is shown beneath each existing channel's selection.

For a migrating community, select your existing channels and leave **Keep Current Location** selected. No reorganisation or permission changes are needed. For new channels, choose a compatible existing category or an optional recommended category. Unused proposed categories will not be created. Manual Setup uses only existing channels and categories.

Changing a category moves the channel between the proposed layout groups immediately. On **Review & Confirm**, check each existing channel's current and destination categories. Each move needs its own unchecked acknowledgement as well as the normal setup confirmation. Existing channel names and permissions stay unchanged.

Moves are blocked if the destination has a different visibility audience, if permissions cannot be verified, or if the bot or approving administrator cannot view and manage the channel and destination. Choose Keep Current Location or correct permissions directly in Discord; setup never synchronises existing channel permissions for you. Draft waiting rooms cannot move while a draft is live, and existing temporary voice rooms are never relocated by setup.

The public support panel has its own channel location. The separate **Support Tickets** category still controls where private ticket channels are created when members request help. Staff Approvals remains private to authorised tournament staff; choosing a support role does not grant tournament administration access.

### Support ticket closure settings

After setup, open **Server Management → Support Tickets → Support Ticket Settings** to manage tickets for that Discord server. The following options are enabled by default:

| Setting | What it does |
| --- | --- |
| **Send closure DM** | Sends a private sign-in link when the ticket creator has enabled support notifications. |
| **Allow ticket creators to reopen** | Lets the original creator reopen from My Support Tickets or an existing Discord reopen control. |
| **Automatically delete closed ticket channels** | Removes the Discord channel immediately after a complete, encrypted transcript is successfully archived and verified, provided no preservation hold blocks deletion. |

These settings apply per server. Turning off automatic channel deletion keeps closed ticket channels until an administrator explicitly manages them; it does not switch to delayed automatic deletion. If archiving or integrity verification fails, the bot preserves the channel for review. Failed Discord DM delivery does not prevent a completed ticket closure or an otherwise safe channel cleanup.

Support staff can manage tickets without inheriting tournament-administration permissions. Authorised administrators can reopen closed tickets through the dashboard.

## Review and finish

1. Continue to **Optional messages** and choose whether to publish the team-registration message.
2. Review **Support Ticket Configuration**; leave tickets disabled if unused.
3. Select **Review Configuration** and check the proposed actions.
4. Check the confirmation, then select **Apply Configuration**.
5. Select **Go to Dashboard** when setup completes.

Use **Save draft** or **Continue** to save your selections, then **Continue saved setup** when you reopen the wizard. You can refresh Discord inventory while editing. After completion, the wizard uses saved resource IDs and displays their current Discord names, so renaming a configured channel in Discord keeps its assignment.

For an interrupted apply, reopen the wizard and confirm **Resume setup** after any displayed Discord wait. Bracket Control uses its saved Discord receipts to verify resources from the interrupted attempt. If it cannot prove the result, it pauses the operation to avoid a duplicate. For an older plan that predates the current wizard, review a new plan and select the existing resources you want to reuse.

The bot needs permissions only for features you use: text publishing needs channel access, sending messages, embeds, attachments and message history. Creating channels needs Manage Channels and View Audit Log. Draft voice also needs Connect and Move Members. Support ticket privacy checks remain in place.

## Players and rules

Bracket Control displays a compact [website legal acknowledgement]({{ '/guides/legal-acknowledgement/' | relative_url }}). Discord Global Player Registration roles and channels are no longer required. Individual Player Acceptance is no longer required. Organisers communicate and enforce their own community and tournament rules.

Team registration, approvals, captain dashboards, drafting, substitutes, brackets, reporting, publishing and support continue normally.

## Illustrated references and downloads

These earlier illustrations remain available. Some show retired registration or acceptance screens; follow the current guidance above.

The [original Discord Server Setup PDF]({{ '/assets/guides/server-setup/Bracket_Control_Discord_Server_Setup_Guide.pdf' | relative_url }}) is still available. Its screenshots may show an earlier setup screen. Use this page for current channel requirements and button instructions.
