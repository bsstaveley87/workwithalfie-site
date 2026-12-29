---
layout: post
title: "HubSpot parent company: how to link parent and child companies"
meta_title: "HubSpot parent company: link parent and child · Alfie"
description: "How to link parent and child companies in HubSpot by hand or by import, decide which record is the parent, and avoid merging subsidiaries as duplicates."
slug: hubspot-parent-child-companies
primary_keyword: "hubspot parent company"
secondary_keywords: ["hubspot parent child company", "parent child companies in HubSpot", "hubspot company hierarchy"]
date: 2026-12-22
last_modified_at: 2026-12-22
category: clean-data
tags: [clean-data, hierarchy, associations]
author: "The Alfie team"
og_title: "HubSpot parent company: how to link parent and child companies"
og_description: "How to link parent and child companies in HubSpot by hand or by import, decide which record is the parent, and avoid merging subsidiaries as duplicates."
og_image: /assets/og/blog.png
og_image_alt: "Alfie blog: HubSpot parent company: how to link parent and child companies"
summary: "Use a HubSpot parent company association to link subsidiaries, regional offices and acquired brands under one parent without merging them. Each parent can have many child companies, and each child has one parent. Write down which record counts as the parent, add the Parent Company or Child company label by hand or by import, and have a person approve every link before it changes HubSpot."
faq:
  - q: "Can a child company have more than one parent company in HubSpot?"
    a: "No. In HubSpot, a parent company can have multiple child companies, but each child company can only be associated with one parent company."
  - q: "Should I merge a subsidiary into its parent company or link them?"
    a: "Link them, unless they are truly the same record created twice. Merging a subsidiary or regional office into its parent combines their contacts, deals and ownership, so you lose the structure you need for territories and reporting."
  - q: "How do I link parent and child companies in HubSpot in bulk?"
    a: "Make sure the parent companies already exist in HubSpot, then import a file of the child companies with an extra column holding each parent's Record ID or Company domain name. Tick Create Company-Company associations with this import, map that column as an Association, and add the Parent Company label."
  - q: "Why did HubSpot block a merge between two companies in a parent-child hierarchy?"
    a: "HubSpot blocks a merge when it would create a loop, where a company ends up associated to itself in a parent-child chain. Remove the Parent Company or Child company association label from the records you are merging, run the merge, and re-apply the link afterward."
---

A HubSpot parent company association links related company records, such as a headquarters and its regional offices, subsidiaries or acquired brands, without merging them into one record. HubSpot includes default **Parent Company** and **Child company** association labels for this: each parent company can have many child companies, and each child company can have one parent.

Most teams get into trouble not because HubSpot lacks hierarchy tools, but because nobody wrote down when two records should be linked versus merged, or which record counts as the parent.

## When to link, and when to merge

Before you add a parent-child label, check whether the two company records are actually related entities or just duplicates of the same company.

- **Same domain, two records:** usually a duplicate. Merge them so contacts, deals and notes live in one place. See {% include post-link.html slug="merge-duplicate-companies-hubspot" text="how to merge duplicate companies in HubSpot without losing data" %}.
- **Different domains for a regional office, subsidiary or acquired brand:** link them as parent and child instead of merging. For example, Acme Corp (`acme.com`) and Acme EU (`acme.eu`) belong in one family, not collapsed into a single record.

Merging a subsidiary into its parent destroys the structure your team needs for regional ownership, local billing context and clean account reporting. Linking keeps each entity separate while letting you see the whole family together.

## Decide which record is the parent first

HubSpot gives you the labels, not the hierarchy rule. Write down three decisions in your {% include post-link.html slug="sales-rules-of-engagement-document" text="rules of engagement" %} before you start linking records:

1. **Which entity is the parent.** Usually the top-level operating company or holding company that governs the relationship, not whichever regional office happened to book the first demo.
2. **How deep the hierarchy goes.** A child company can itself be the parent of another layer, so decide whether you want one flat layer under headquarters or multi-level hierarchies. One level is easier to maintain and report on.
3. **Who owns parent and child records.** Decide whether one rep owns the whole account family or regional reps own separate child companies. Dana, the sales lead, sets the ownership rule; Sam, the admin, owns the data rule.

## How to link parent and child companies by hand

Use the manual flow when you are linking a handful of accounts or fixing one hierarchy at a time:

1. In HubSpot, go to **CRM > Companies** and open one of the company records.
2. On the right sidebar **Companies** card, click **Add**.
3. Search for the other company, select its checkbox, and click **Next**.
4. Click **Add association label**, then choose **Parent Company** or **Child company**. Check the direction carefully: the label applies to the company you just selected, not the record you opened.
5. Click **Save**.

If the two companies are already associated without a label, find the associated company on the right sidebar **Companies** card, click **Add association label**, pick **Parent Company** or **Child company**, and click **Update**.

## How to link parent and child companies in bulk by import

When you have a list of subsidiaries or regional offices to connect at once, use a company import:

1. **Confirm every parent company already exists in HubSpot.** Export the parent companies so you have their **Record ID** or **Company domain name**.
2. **Build your child company file.** Include each child company's **Record ID** or **Company domain name**, plus an **Associated company** column containing the parent company's Record ID or domain.
3. **Upload the file and turn on company associations.** On the Upload page, tick **Create Company-Company associations with this import**.
4. **Map the parent column as an association.** On the mapping screen, set the **Associated company** column's **Import as** value to **Association**, map it to **Record ID** or **Company domain name**, click **+ add label**, select **Parent Company**, and click **Done**.
5. **Test on a small batch first.** Run five or ten rows and inspect both the parent and child records before importing the full file. For the rest of the import safeguards, see {% include post-link.html slug="import-contacts-hubspot-without-duplicates" text="how to import contacts into HubSpot without duplicates" %}.

## Watch for loops when you merge later

You can merge companies that sit inside a parent-child hierarchy, but HubSpot blocks a merge if it would create a loop where a company ends up associated to itself in a parent-child chain. For example, if A is the parent of B and B is the parent of C, HubSpot won't let you merge C into A because it can't tell which direction the link to B should point.

If a merge is blocked or fails for that reason, remove the **Parent Company** or **Child company** association label from the records you are merging, run the merge, and re-apply the link afterward.

## Who should approve parent-child links?

Linking two companies changes how accounts roll up in reports and can change how reps treat an account family. Sam, the admin, or the account owner should approve every parent-child link before it is applied, and Dana should review any link that affects account ownership.{% include post-link.html slug="who-should-approve-crm-changes" before=" More in " text="who should approve CRM changes, and when" after="." fallback="" %}

## Where Alfie fits

Alfie uses AI to suggest which companies belong together, like Acme EU under Acme, using your domain and hierarchy rules and the {% include post-link.html slug="hubspot-properties-what-to-document" text="fields" %} already in HubSpot, and nothing changes in HubSpot until you approve it. Fixed rule checks decide what is allowed, and nothing changes on an AI suggestion alone. In the first week Alfie only reads HubSpot: it shows what it would fix and changes nothing. Approvals start in week two. See [what Alfie does](/features/) and {% include post-link.html slug="should-ai-be-allowed-to-change-your-crm" text="should AI be allowed to change your CRM?" %}.

## A short parent-child checklist

- **Write the hierarchy rule first:** agree which entity is the parent, how many levels you keep, and who owns child accounts.
- **Link subsidiaries instead of merging them:** reserve merges for true duplicates with the same domain.
- **Test bulk imports and approve every link:** run a small batch first, check the label direction, and have a person confirm each link before it changes HubSpot.
