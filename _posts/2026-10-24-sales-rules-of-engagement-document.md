---
layout: post
title: "What is a sales rules of engagement document, and what goes in it?"
meta_title: "Sales rules of engagement: what goes in the document · Alfie"
description: "A sales rules of engagement document writes down who owns which accounts, what each record needs, and who approves exceptions. What to put in it."
slug: sales-rules-of-engagement-document
primary_keyword: "sales rules of engagement"
secondary_keywords: ["rules of engagement document", "why write rules of engagement down", "where the document should live"]
date: 2026-10-24 # matches the preview post date; set to the real publish date when it goes live
last_modified_at: 2026-10-24
category: rules-process
tags: [rules-of-engagement, account-ownership]
author: "The Alfie team"
og_title: "What is a sales rules of engagement document, and what goes in it?"
og_description: "A sales rules of engagement document writes down who owns which accounts, what each record needs, and who approves exceptions. What to put in it."
og_image: /assets/og/blog.png
og_image_alt: "Alfie blog: What is a sales rules of engagement document, and what goes in it?"
summary: "A sales rules of engagement document is a short, written set of rules for your revenue team: who owns which accounts and leads, what a record needs before it moves, and who approves exceptions. It settles disputes before they start, gets new hires up to speed faster, and gives your CRM rules it can enforce."
faq:
  - q: "What is a rules of engagement document in sales?"
    a: "It's a short written set of rules for a revenue team covering who owns which accounts and leads, what each record needs, how disputes are settled and who approves exceptions."
  - q: "Who should own the rules of engagement?"
    a: "One named person, usually the sales leader, the founder, or a RevOps lead if you have one. They approve changes and keep the change log."
  - q: "How long should a rules of engagement document be?"
    a: "As a rule of thumb, two to four pages for a small team. Keep each rule to a sentence or two and number them."
  - q: "Do we need our rules written down before using Alfie?"
    a: "No. Alfie starts from standard rules for the basics, adjusted to your team and approved by you. Those become version one of your document."
  - q: "Where should we keep our rules of engagement?"
    a: "Wherever your team already works, such as Notion or Google Docs. Keep one version, a named owner and a change log."
related_pages: [/how-it-works, /features]
related_posts: [/blog/hubspot-required-fields-by-deal-stage/, /blog/who-should-approve-crm-changes/]
---

## Why write rules of engagement down?

Because the rules already exist, just in someone's head. "Enterprise accounts go to Dana." "Don't move a deal to Proposal without a close date." Those work while the team is small enough to ask.

They stop working when the team grows. Two reps claim the same account, and nobody can say which rule wins. A new hire guesses. The HubSpot setup reflects whoever set it up first, not how the team works today. Writing the rules down turns arguments into lookups.

## What goes in a rules of engagement document?

Five sections cover most growing SaaS teams. Keep each rule to a sentence or two, and number them so people can point to them.

| Section | The question it answers |
|---|---|
| 1. Account and lead ownership | Who owns this record, and how was that decided? |
| 2. Disputes and exceptions | Two people claim it. Who wins, and who decides? |
| 3. Required data | What must this record have before it moves on? |
| 4. Duplicates and company hierarchy | Is this one company or two, and how do they link? |
| 5. Approvals and changes to the rules | Who has to say yes, and who can change the rules? |

### 1. Account and lead ownership

Who owns what, and how it's decided.

- How accounts are assigned: by {% include post-link.html slug="revops-glossary" text="territory" %}, segment, company size, or round robin
- Whether there's a limit on how many named accounts one rep can hold
- What happens when {% include post-link.html slug="reassign-departing-rep-records-hubspot" text="a rep leaves" %} or changes role
- How long an account stays with a rep without activity before it goes back to the pool

Example: "1.1 Named accounts are assigned by territory. Moving an account to a different rep needs approval from the sales lead."

### 2. Disputes and exceptions

What happens when two people claim the same account or lead.

- Who wins by default (for example, the existing account owner, or whoever logged the first meeting)
- Who decides when the default doesn't fit
- How long the decision should take

### 3. Required data

What each record needs, and when.

- Required fields at each deal stage
- What a contact needs before it can be added to a sequence
- How company names, domains and countries are written

Example: "2.3 A deal at Proposal needs a close date, amount, and primary contact. Deals that reach Proposal without them are flagged to the owner." (More on this in {% include post-link.html url="/blog/hubspot-required-fields-by-deal-stage/" text="how to set required fields by deal stage in HubSpot" %}.)

### 4. Duplicates and company hierarchy

How you keep one record per real-world thing.

- When two records count as duplicates (same domain, same email)
- Which values are kept in a merge
- How {% include post-link.html slug="hubspot-parent-child-companies" text="subsidiaries and regional offices link to a parent company" %}, and who owns each

### 5. Approvals and changes to the rules

Who signs off on what.

- Which changes need a person to approve: moving an account to a different rep, merging important accounts, changing a closed deal
- Who that person is for each{% include post-link.html slug="who-should-approve-crm-changes" before=" (more in " text="who should approve CRM changes" after=")" fallback="" %}
- Who can change the rules themselves, and how changes are announced

## How long should it be?

Short enough that people read it. As a rule of thumb, two to four pages is plenty for a small team. If a rule needs a paragraph of explanation, it's probably two rules.

Write it in plain words, not legal language. Rules people understand get followed. Rules they don't get worked around.

## Where should the document live?

Where your team already works. A Notion page or a Google Doc is fine. What matters more:

- **One version.** Not a copy in every team's folder.
- **A named owner** who approves changes.
- **A change log** at the top: what changed, when and why.

## How do you get from a document to rules HubSpot follows?

A document on its own relies on people remembering it. The next step is to make the CRM check it. Some rules map to HubSpot settings, such as required properties on deal stages. Others, like who wins an ownership dispute, need a check before the change is made and a person to approve the exceptions.

This is the heart of how Alfie works. You don't need the document written before you start. Most teams don't have one. We begin with standard rules for the basics, adjust them to your team, and you approve them. They become version one of your rules of engagement. Alfie keeps the approved rules and gives you a written copy (Markdown or PDF) to keep wherever you like, such as Notion or Google Docs. To change a rule, you tell us, and we update it and send you the new version. From then on, Alfie checks your records against those rules, proposes fixes, and asks the right person when a rule says so. The document is yours whether or not you keep using Alfie. See [how it works, step by step](/how-it-works/) and [what Alfie does](/features/).

## How do you keep it up to date?

Update the document whenever the process changes, not once a year. A new territory, a new product or a new hire is a prompt to check the rules. If the CRM is checking the rules, the document and the CRM have to change together, or they drift apart again.
