---
layout: post
title: "How to import contacts into HubSpot without duplicates"
meta_title: "Import contacts into HubSpot without duplicates · Alfie"
description: "How to import contacts into HubSpot without creating duplicates: map a unique identifier, clean the file, test a small batch, and check companies by hand."
slug: import-contacts-hubspot-without-duplicates
primary_keyword: "hubspot import"
secondary_keywords: ["import contacts into HubSpot", "HubSpot import duplicates", "unique identifier HubSpot import", "import companies HubSpot"]
date: 2026-12-10
last_modified_at: 2026-12-10
category: clean-data
tags: [imports, duplicates, data-cleanup]
author: "The Alfie team"
og_title: "How to import contacts into HubSpot without duplicates"
og_description: "How to import contacts into HubSpot without creating duplicates: map a unique identifier, clean the file, test a small batch, and check companies by hand."
og_image: /assets/og/blog.png
og_image_alt: "Alfie blog: How to import contacts into HubSpot without duplicates"
summary: "To import contacts into HubSpot without duplicates, give every row a unique identifier HubSpot can match on: email for contacts, company domain name for companies, or the Record ID from an export. Clean the file first, import a small test batch, check the results, then import the rest. Check new companies by hand, because names and domains are where duplicates slip through."
faq:
  - q: "How does HubSpot match imported contacts to existing ones?"
    a: "By a unique identifier in your file. For contacts that's usually Email; for companies, Company domain name; for any object, the Record ID from an export, or a custom property that requires unique values. Check HubSpot's current import documentation for the details on your portal."
  - q: "Why did my HubSpot import create duplicates?"
    a: "Usually because rows had no unique identifier, the identifier didn't match (a different email or domain), or companies were imported by name only. Rows without a match are created as new records."
  - q: "Should I import a test batch first?"
    a: "Yes. Import a small batch, open a few of the records, and confirm they updated the right contacts and companies before you import the whole file."
  - q: "Can I undo a HubSpot import?"
    a: "Don't count on it. Export a backup of the records the import will touch, and test a small batch first, so a mistake stays small."
  - q: "Who should approve a large import?"
    a: "The person who owns your CRM rules, usually your admin. A large import can create or change many records at once, so it should be checked against your rules before it runs."
related_pages: [/features, /enrichai]
related_posts: [/blog/merge-duplicate-companies-hubspot/, /blog/hubspot-required-fields-by-deal-stage/, /blog/who-should-approve-crm-changes/]
---

## Where import duplicates come from

An import creates a duplicate when HubSpot can't tell that a row is a record it already has. That happens in a few common ways:

- **No unique identifier.** The file has names and companies but no email, domain or Record ID column, so every row looks new.
- **A different identifier.** The contact is already in HubSpot under {% include post-link.html slug="merge-duplicate-contacts-hubspot" text="a work email, and the file has their personal one" %}.
- **Companies matched by name.** "Acme", "Acme Inc." and "ACME Corp" are three different names, so a name-only file can make three companies.
- **The same file imported twice,** or two people importing overlapping event lists in the same week.

HubSpot handles imports well when it has something to match on. The work is in getting the file and your setup ready before you click import.

## Step 1: Pick the identifier you'll match on

Every import that updates records or avoids duplicates needs a unique identifier for each object. Choose one before you touch the file:

- **Contacts:** Email is the usual choice.
- **Companies:** Company domain name, such as acme.com. Not the company name.
- **Any object:** the Record ID, which you get by exporting the records first. This is the safest option when you're updating records you already have.
- **A custom property that requires unique values,** if your team keeps its own ID, such as an account number from billing.

Write the choice down as part of your data rules, so the next person who imports a list uses the same one. HubSpot's import documentation covers how each identifier behaves, including a few exceptions for secondary emails and domains, so check it for your portal.

## Step 2: Clean the file before it goes in

A few minutes on the spreadsheet saves a lot of merging later.

1. **Remove duplicate rows** in the file itself, by email for contacts and by domain for companies.
2. **Trim the domains.** Use acme.com, not https://www.acme.com/about. HubSpot only keeps the domain up to the top-level part.
3. **Drop placeholder values** like "test" and "n/a", so they don't overwrite real data.
4. **Match your {% include post-link.html slug="hubspot-properties-what-to-document" text="property values" %}.** If a dropdown in HubSpot says "United States", don't import "USA".
5. **Leave blank cells blank** rather than filling them with guesses.

## Step 3: Import a small test batch

Take ten to twenty rows, including a few you know already exist in HubSpot, and import those first. Then open the records and check:

- The existing contacts were updated, not created again.
- Each contact is associated with the right company.
- The owner, lifecycle stage and source fields look the way you expect.
- Nothing you care about was overwritten with an older value.

If anything looks wrong, fix the file or the mapping and test again. Then import the rest.

Before the full import, export a backup of the records it will touch. Assume you can't cleanly undo an import.

## Step 4: Check companies by hand

Contacts usually match cleanly on email. Companies are where duplicates slip through, because one business can have several names, several domains, or regional offices that look like separate companies.

After the import, list the new companies it created and compare them against companies you already had:

- **Same domain as an existing company:** almost always a duplicate. Merge it, following your rules for which values win.
- **Same name, different domain:** often a subsidiary or regional office. {% include post-link.html slug="hubspot-parent-child-companies" text="Link it to the parent company" %} instead of merging.
- **No domain at all:** find the domain before anyone starts working the account.

For the merge itself, see {% include post-link.html slug="merge-duplicate-companies-hubspot" text="how to merge duplicate companies in HubSpot without losing data" %}.

## Who should approve a big import?

Sam, the admin, should sign off any import large enough to change a lot of records at once. Dana, the sales lead, should see any list that brings in new accounts reps will be assigned. An import can create duplicates or overwrite good values in bulk, so it deserves the same check as any other change that's hard to undo.{% include post-link.html slug="who-should-approve-crm-changes" before=" More in " text="who should approve CRM changes, and when" after="." fallback="" %}

## Where Alfie and EnrichAI fit

Alfie works on the duplicates and fields after records are in HubSpot. Duplicates are found by rule and merged once your admin approves, with the kept values chosen by rule, not by guesswork. New contacts and companies are routed by your rules, and new owners are proposed, never assigned without an OK. See [what Alfie does](/features/).

If the reason you're importing is to fill in missing details or find more people at your target accounts, that's [EnrichAI](/enrichai/), an add-on to Alfie. A value a rep typed in stays put unless your rules allow an overwrite or someone OKs it, and each new value records where it came from and when it was found.

## How do you keep imports clean next time?

Make the steps above the rule, not a one-off:

- **One identifier per object,** written down: email for contacts, domain for companies, Record ID for updates.
- **A short checklist** for anyone importing a list: dedupe the file, trim domains, drop placeholders, test a batch.
- **One owner for imports,** usually your admin, who checks large files before they go in.
- **A regular check** for new companies that share a domain with an existing one, so the duplicates an import does create get caught in days, not months.
