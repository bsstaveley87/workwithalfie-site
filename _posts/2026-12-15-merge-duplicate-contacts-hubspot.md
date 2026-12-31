---
layout: post
title: "Merge contacts in HubSpot: how to find and merge duplicate contacts"
meta_title: "Merge contacts in HubSpot · Alfie"
description: "How to merge contacts in HubSpot: agree what counts as a duplicate and which values win, find the pairs, and merge in small batches your admin approves."
slug: merge-duplicate-contacts-hubspot
primary_keyword: "merge contacts in HubSpot"
secondary_keywords: ["hubspot merge", "merge duplicate contacts", "find duplicate contacts in HubSpot"]
date: 2026-12-15
last_modified_at: 2026-12-15
category: clean-data
tags: [duplicates, contacts, data-cleanup]
author: "The Alfie team"
og_title: "Merge contacts in HubSpot: how to find and merge duplicate contacts"
og_description: "How to merge contacts in HubSpot: agree what counts as a duplicate and which values win, find the pairs, and merge in small batches your admin approves."
og_image: /assets/og/blog.png
og_image_alt: "Alfie blog: Merge contacts in HubSpot: how to find and merge duplicate contacts"
summary: "To merge contacts in HubSpot, write down what counts as the same person and which values should win. HubSpot already deduplicates on email, so the pairs left are two emails for one person, typos, and contacts created with no email. Find those pairs, review them, and merge in small batches your admin approves. A merge can't be undone."
faq:
  - q: "How do I find duplicate contacts in HubSpot?"
    a: "If your subscription includes it, open Manage duplicates from the contacts index. Reviewing pairs there needs a Professional or Enterprise subscription on a hub that includes the tool. If you don't see it, filter the contacts index by name, company, and phone, and save the view. Review every pair against your rule before you merge."
  - q: "Does HubSpot automatically merge contacts that share an email?"
    a: "It won't let you create a second contact with an email that already exists, and a form or import with that email updates the existing contact. Two contacts with different emails stay separate until someone merges them."
  - q: "Can I undo a contact merge in HubSpot?"
    a: "No. HubSpot can't unmerge records. Export a backup first and merge in small batches. You can later delete the extra email and create a new contact with it, but the combined history stays on the merged record."
  - q: "Which email stays primary when two contacts are merged?"
    a: "The email on the contact you chose as primary stays primary. The other contact's email is added as a secondary email. Marketing email goes to the primary address, so pick that address on purpose."
  - q: "Who should approve merging contacts in HubSpot?"
    a: "A named person, usually your admin, approves each batch. A merge is hard to undo. If the owner or an open deal would change, the sales lead should see the pair too."
related_pages: [/features, /security]
related_posts: [/blog/merge-duplicate-companies-hubspot/, /blog/import-contacts-hubspot-without-duplicates/, /blog/who-should-approve-crm-changes/]
---

Merging contacts in HubSpot puts one person back on one record. HubSpot already deduplicates contacts by email, so that check is doing its job. The duplicates left are the ones it never sees: the same person with two emails, a work address and a personal one, a typo, or a contact an import or another tool created with no email. Those need a written rule for what counts as a duplicate and which values win, and your {% include post-link.html slug="hubspot-admin-jobs-founders-week" text="admin approves each batch" %}.

## The duplicates email matching leaves behind

When a contact is added, HubSpot looks for a matching email.

- **By hand.** If the email already exists, HubSpot tells you, and you can't save a second contact with it.
- **A form.** A submission with an email you already have updates that contact. A submission that uses a secondary email already on the contact overwrites the primary email.
- **An import.** A row with an email you already have updates the existing contact, and only the properties you mapped change. A file with no email, and no other unique identifier, creates a new contact for every row.

A different email is a different contact. jordan@acme.com and jordan@gmail.com don't match, and neither does a typo such as jordan@acme.co. HubSpot deduplicates against an extra email only after it is saved on the contact. If that address is already another contact, you can't add it. That pair is a merge.

## What counts as a duplicate contact?

Write this down before you open a pair. A sensible order (Example; adjust to your data):

1. **Same person, two emails you recognize,** such as work and personal. Merge, and decide which email stays primary.
2. **Same first name, last name, and phone.** Probably the same person. Review, then merge if nothing contradicts it.
3. **Same name and same company, different emails, no shared phone.** Review. It may be one person, or two people who share a name.
4. **Same name, different company, different phone.** Leave them. A shared name is not a duplicate.
5. **No email on one record,** but the name, phone, and company match. Review, then merge if it is the same person.

Don't merge on a typo until a person has looked at both records. Company duplicates are a separate decision: the same domain is usually one company, and {% include post-link.html slug="hubspot-parent-child-companies" text="a subsidiary should be linked" %}, not merged. See {% include post-link.html slug="merge-duplicate-companies-hubspot" text="how to merge duplicate companies in HubSpot without losing data" %}.

## Which values should win

Agree this once, not pair by pair. You choose a primary contact, the record that remains. By default HubSpot keeps that record's {% include post-link.html slug="hubspot-properties-what-to-document" text="property values" %}, and uses the other record's value where the primary one is empty. You can pick the value to keep for the properties you review.

These contact properties don't follow that default:

- **Email.** The primary contact's email stays primary. The other email is added as a secondary email.
- **Lifecycle stage.** HubSpot keeps the stage furthest down the funnel. A Lead and a Customer become a Customer.
- **Marketing contact status,** where the account uses it. Marketing is kept over Non-marketing.

For everything else, use your rule:

- **Owner.** Keep the owner of the record with the most recent sales activity, and flag a conflict for Dana, the sales lead.
- **Primary email.** Keep the address your team actually uses, usually work, after you read both subscription statuses.
- **Values a person entered** beat an import, unless your rules say otherwise.

Write the rule with your other data rules so the next batch doesn't invent a new answer. Property history from both contacts is kept on the merged record.

## How to find the pairs

Use Manage duplicates when your subscription includes it. Reviewing pairs there needs a Professional or Enterprise subscription on a hub that includes the tool, such as Sales Hub or Service Hub. Open it from the contacts index.

By default it compares first name, last name, email, phone number, company name, zip code, and IP country. It updates the list as new contacts are created, and checks at least daily when none were created that day. Merge pairs that match your rule. Reject a pair that is two different people so it drops off the list.

Some subscriptions can merge many pairs at once, for example into the record with the most recent engagement, or the one created first. That still can't be undone, so Sam, the admin, approves the batch first. If you don't have Manage duplicates, filter the contacts index on name, company, and phone, and save the view. A suggested pair is not a duplicate until it matches your rule.

## How to merge a contact

Merge the clearest pairs first, in small batches.

1. **Export a backup** of the batch, including email, owner, lifecycle stage, and company.
2. **Pick the primary record** with your rule. That contact remains.
3. **Merge from that contact,** and check the values you are keeping before you confirm.
4. **Spot-check.** Primary email, secondary email, owner, and lifecycle stage. Companies and deals from both contacts are kept. The primary company label stays on the primary contact's company; the other company stays associated, without that label. Both timelines are kept, and HubSpot can take up to 30 minutes to finish showing the activity.
5. **Treat it as permanent.** HubSpot can't unmerge a contact. You can delete the extra email and create a new contact with it later, but the combined history stays on the merged record.

By default the merged contact gets a new Record ID. The earlier IDs are stored on Merged contact IDs. If another tool looks up contacts by Record ID, check HubSpot's current merge article for your portal before a large batch.

## Checks before you merge

Look at both records before you confirm.

- **Owner.** If they differ, your rule picks the winner, and Dana should know the contact is leaving someone's book.
- **Lifecycle stage.** The stage furthest down the funnel wins, so a lead merged with a customer stays a customer. Skip the pair if that stage is wrong.
- **Open deals.** Deals from either contact land on the merged record. If they belong to two different buyers, don't merge.
- **Subscription status.** Unsubscribes and bounces belong to the email address, not the contact. Marketing email goes to the primary address, so read both subscriptions before you choose it.

## Who should approve each batch?

Sam approves every batch. A merge is hard to undo, so it shouldn't happen because someone had the permission and a quiet afternoon. Dana reviews any pair where the owner would change or an open deal would move.{% include post-link.html slug="who-should-approve-crm-changes" before=" More in " text="who should approve CRM changes, and when" after="." fallback="" %}

## Where Alfie fits

Alfie finds duplicate contacts using your matching rules and drafts each merge, with the surviving values chosen by rule. Merges go ahead once your admin OKs them. In the first week Alfie only reads HubSpot: it shows what it would fix and changes nothing. Approvals start in week two. See [what Alfie does](/features/) and [how we handle access and data](/security/).

## How those duplicates stay gone

- **Imports.** Include an email, or another unique identifier, so a row updates the contact you have. See {% include post-link.html slug="import-contacts-hubspot-without-duplicates" text="how to import contacts into HubSpot without duplicates" %}.
- **A second email you already know.** Add it on the existing contact, and HubSpot will deduplicate against it. If it is already its own contact, merge.
- **Other tools.** Check which ones create contacts with no email. Those skip the email check.
- **A regular pass.** The saved view, or Manage duplicates, on a schedule. When the list is empty for a month, check monthly.
