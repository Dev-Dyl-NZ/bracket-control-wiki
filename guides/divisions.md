---
layout: default
title: Divisions
description: "Create and order competitive divisions in Bracket Control, assign tournament teams, set optional Discord channels and manage automatic winner promotions."
permalink: /guides/divisions/
---
# Set up divisions

Bracket Control displays a simple [website legal acknowledgement]({{ "/guides/legal-acknowledgement/" | relative_url }}). Global Player Registration and Individual Player Acceptance are no longer required. All Discord setup channels are optional. Tournament organisers communicate and enforce their own rules.

Divisions group ready-made teams by competitive level, such as **Division 1** and **Division 2**. Use them only if your community needs skill groups. Each tournament supports up to 16 teams. Draft tournaments remain independent of divisions.

## Set up divisions in the Discord wizard

During [Discord Server Setup]({{ '/guides/server-setup/#configure-divisions' | relative_url }}), configure divisions just before **Review & Confirm**. Automatic Setup can propose or reuse Discord roles and channels. Manual Setup uses resources already in Discord. You can finish server setup and manage divisions later.

## 1. Create a division

1. Sign in as an organiser and choose your server.
2. Open **Server Management → Divisions**.
3. Under **Create a division**, enter a name and select **Add division**.
4. Repeat for any other divisions you need.

**Discord Channel Settings (Optional)** lets you choose division destinations. Leave them on **Use server default** if you want the server's choices. You do not need separate registration, standings or staff channels for every division.

## 2. Order and rename divisions

1. Under **Division rules**, choose a division.
2. Use **Move up ↑** or **Move down ↓** to put the highest division first.
3. Edit **Division name** if needed.
4. Choose whether to **Post promotion updates to the results channel**.
5. Optionally update the **Discord role association**, then select **Save rules**. An associated role is a reference for organisers. Manage Discord role membership in Discord.

## 3. Understand promotion

When a tournament linked to a division is fully complete, its eligible winning team's ongoing division membership moves up one division if a higher division exists. The winner must still belong to the division it won from. The highest division has nowhere higher to move.

Optional placement matches must finish before the tournament completes. Drafts do not trigger division promotion. Standard tournaments linked to a division use the team’s Bracket Control division membership for registration eligibility. Administrators can move teams between divisions using **Team memberships**.

## 4. Assign or move a team

1. Under **Team memberships**, use **Find a team**.
2. Choose the team's new division, or **Unassigned**, from its dropdown.
3. Check **Recent team transfers**.

The choice saves the assignment. Transfers affect future entries; they do not rewrite earlier lineups, brackets or results. If an upcoming entry shows a division conflict, review that event's readiness before starting it.

## 5. Link a tournament

1. Open **Dashboard → + Create tournament**.
2. Under **Tournament details**, choose **Division (optional)**.
3. Check the schedule and rules, complete the confirmation and select **Create tournament**.

For a full walkthrough, see [Tournament creation]({{ '/guides/tournament-creation/' | relative_url }}) and [Organiser guide]({{ '/guides/organisers/' | relative_url }}).
