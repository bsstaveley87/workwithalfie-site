---
layout: post
title: "How to reassign a departing rep's records in HubSpot"
meta_title: "Reassign a departing rep's records in HubSpot · Alfie"
description: "When a rep leaves, reassign their contacts, companies, deals and tasks in HubSpot by your ownership rules, with your admin approving each batch."
slug: reassign-departing-rep-records-hubspot
primary_keyword: "reassign records when a rep leaves"
secondary_keywords: ["hubspot contact owner", "change contact owner in HubSpot", "deactivate a HubSpot user"]
date: 2026-12-17
last_modified_at: 2026-12-17
category: routing-ownership
tags: [ownership, offboarding, approvals]
author: "The Alfie team"
og_title: "How to reassign a departing rep's records in HubSpot"
og_description: "When a rep leaves, reassign their contacts, companies, deals and tasks in HubSpot by your ownership rules, with your admin approving each batch."
og_image: /assets/og/blog.png
og_image_alt: "Alfie blog: How to reassign a departing rep's records in HubSpot"
summary: "When a rep leaves, list everything they own in HubSpot, object by object, and decide who takes each record by your ownership rules. Deactivate them on their last day so their access ends; a deactivated user stays the owner of their records, so nothing is lost while the handover is approved. Reassign in batches your admin approves, then remove the user. Moving a departing rep's records should always need approval."
faq:
  - q: "What happens to a rep's records when you deactivate them in HubSpot?"
    a: "They stay assigned to the deactivated user, and the user can be reactivated with them. The user can't log in, drops out of the list of owners you can pick, and is skipped by the rotate record owner workflow action. If you later remove the user, any records still assigned to them show Deactivated/Removed and their email address as the owner."
  - q: "How do I change the contact owner for many contacts at once?"
    a: "Filter the contacts index by owner, select the records, click Assign, and choose the new owner. Tick Reassign all incomplete tasks to move their open tasks too. For a long list, import a file with the record ID and an owner column mapped to the owner property. Owners assigned by import aren't notified, so tell them."
  - q: "Should closed deals be reassigned when a rep leaves?"
    a: "That's a rule to write down once. A common choice is to leave closed deals with the original owner, so past reports by rep stay true, and move only open deals."
  - q: "Who should approve reassigning a departing rep's records?"
    a: "Your CRM admin approves each batch before anything moves. The sales lead agrees who takes which accounts, because it changes who sells to them."
related_pages: [/features]
related_posts: [/blog/sales-rules-of-engagement-document/, /blog/who-should-approve-crm-changes/, /blog/import-contacts-hubspot-without-duplicates/]
---

When a rep leaves, their accounts don't leave with them. The contacts, companies, deals, tickets and tasks they owned stay in HubSpot with their name on them until someone moves them. Reassign them object by object, by the ownership rules you already have, and have your {% include post-link.html slug="hubspot-admin-jobs-founders-week" text="admin approve each batch" %} before anything moves.

## What happens when you deactivate the user

HubSpot separates deactivating a user from removing one. You deactivate first, and you can only remove a user once they are deactivated.

- **Their records stay theirs.** A deactivated user can't log in, but stays the owner of their records. You can reactivate them with everything still assigned.
- **They drop out of owner lists.** Nobody can pick them as the owner of a record, and the rotate record owner workflow action skips them.
- **Their work email is disconnected.** They can no longer log emails to HubSpot, and that includes sequence emails they had scheduled.
- **Bookings can still reach them.** If they own a scheduling page, sit in a round-robin page, or are part of a meeting rotation, contacts can still book them until you reassign or delete those.
- **Removing is the last step.** Once a user is removed, any record still assigned to them shows Deactivated/Removed and their email address as the owner.

So deactivate on their last day, so their access ends on time. Nothing is lost while the handover is approved. Remove the user only once every record has a new owner.

## Before their last day: list what they own

Filter each index by owner and save the view, so you can re-run it at the end.

- **Companies,** with their territory or segment.
- **Contacts,** including the ones with no company.
- **Deals,** split into open and closed.
- **Tickets and leads,** if your team uses them.
- **Open tasks.**
- **Everything that points at them:** workflows that assign to them or filter on them, sequences they own, scheduling pages, and round-robin rotations.

Export each view with the record ID and owner. That export is your backup and your handover list.

## Decide who takes each record

Use the ownership rules your team already wrote down, such as territory, segment, or named accounts.{% include post-link.html slug="sales-rules-of-engagement-document" before=" If they aren't written down yet, start with " text="a sales rules of engagement document" after="." fallback="" %} A sensible set of handover rules (Example; adjust to your rules):

| What they owned | Who takes it |
|---|---|
| Companies in a territory or segment | The rep who covers it next |
| Open deals | The new owner of the company, unless the sales lead names someone else |
| Contacts at those companies | The company's new owner |
| Contacts with no company | Back through your normal routing for new contacts |
| Closed deals | Stay with the original owner, so past reports stay true |
| Open tasks | Move with the record |

Dana, the sales lead, agrees the split, because it decides who sells to each account. Write it down as a list of records and new owners. That list is what gets approved.

## How to reassign records in HubSpot

Work in batches, one new owner at a time.

1. **Start with companies,** so contacts and deals can follow them.
2. **On the index, filter by the leaving rep as owner,** select the records for one new owner, click Assign, and pick the new owner.
3. **Tick Reassign all incomplete tasks** so their open tasks move with the records.
4. **For a long list, import it.** Include the record ID and an owner column with the new owner's name or email, and map it to the owner property. Owners assigned by import aren't notified, so tell them what landed in their book.{% include post-link.html slug="import-contacts-hubspot-without-duplicates" before=" Imports have their own traps; see " text="how to import contacts into HubSpot without duplicates" after="." fallback="" %}
5. **Fix what points at them.** Change workflows that assign to them or filter on them, move or delete their scheduling pages, and take them out of rotations.
6. **Re-run the saved views.** Each should be empty, apart from what your rule leaves with them, such as closed deals.

Then remove the user.

## Who should approve the moves?

Sam, the admin, approves every batch before it runs. Moving a departing rep's records is hard to undo once the new owners start working the accounts, so it should always need an OK, however long your other rules have run. Dana agrees the split before it reaches Sam.{% include post-link.html slug="who-should-approve-crm-changes" before=" More in " text="who should approve CRM changes, and when" after="." fallback="" %}

## Where Alfie fits

When a rep leaves, Alfie proposes who takes over each account by your rules, and nothing moves until your admin approves. Merges and moving a departing rep's records always need an OK. In the first week Alfie only reads HubSpot: it shows what it would fix and changes nothing. Approvals start in week two. See [what Alfie does](/features/).

## A short leaver checklist

- **When they give notice:** save the views, export the backup, and draft the split.
- **On their last day:** deactivate the user, and take them out of rotations, scheduling pages and workflows.
- **Once the split is approved:** reassign in batches, re-run the views, and remove the user.
