---
layout: post
title: "HubSpot properties: what to document and why"
meta_title: "HubSpot properties: what to document · Alfie"
description: "HubSpot properties: what to document and why. Write down each property's meaning, allowed values, owner and who may change it, starting with the ones your reports depend on."
slug: hubspot-properties-what-to-document
primary_keyword: "hubspot properties"
secondary_keywords: ["HubSpot property dictionary", "document HubSpot properties", "HubSpot custom properties", "who can change HubSpot properties"]
date: 2026-12-29
last_modified_at: 2026-12-29
category: clean-data
tags: [clean-data, properties, data-cleanup]
author: "The Alfie team"
og_title: "HubSpot properties: what to document and why"
og_description: "HubSpot properties: what to document and why. Write down each property's meaning, allowed values, owner and who may change it, starting with the ones your reports depend on."
og_image: /assets/og/blog.png
og_image_alt: "Alfie blog: HubSpot properties: what to document and why"
summary: "HubSpot properties are the fields that store information on a contact, company, deal or ticket. Document each property's meaning, allowed values, owner and who may change it, starting with the properties your reports depend on. Keep that list in one property dictionary, and have a named person approve changes to a property's settings before they go live."
faq:
  - q: "What is a HubSpot property?"
    a: "A property is HubSpot's name for a field on a record, such as close date, industry or lifecycle stage. HubSpot includes default properties for each object, and you can add custom properties for details your team needs. More in our RevOps glossary."
  - q: "What should a HubSpot property dictionary include?"
    a: "For each property: what it means, the allowed values, who fills it in, who owns the definition, and who may change the property or its values. Start with the properties your reports and required-field rules depend on."
  - q: "Should every HubSpot property be documented?"
    a: "Document the ones people report on, filter by, or are asked to fill in. Default properties HubSpot fills in on its own can wait, unless a report or a handoff depends on them."
  - q: "Who should be allowed to create or edit HubSpot properties?"
    a: "Usually your CRM admin. Creating a property, changing its type, or editing dropdown options changes what every report and import sees, so it should wait for a named yes."
  - q: "Can I change a HubSpot property's internal name later?"
    a: "No. After you create a property, you cannot edit its object type or internal name. You can still change the label people see. Check HubSpot's current property documentation for your portal."
related_pages: [/features, /how-it-works]
related_posts: [/blog/hubspot-required-fields-by-deal-stage/, /blog/revops-glossary/, /blog/who-should-approve-crm-changes/]
key_phrases: ["HubSpot properties", "property dictionary", "document properties", "property values"]
permalink: /blog/hubspot-properties-what-to-document/
---

HubSpot properties are the fields that store information on a contact, company, deal or ticket, such as close date, industry or lifecycle stage. HubSpot includes default properties for each object, and you can add custom properties for the details your team actually uses. The glossary definition is in our {% include post-link.html slug="revops-glossary" text="RevOps glossary for small SaaS teams" %}.

Most reporting trouble starts when nobody wrote down what a property means. One rep types "USA", another picks "United States", and a third leaves the field blank. HubSpot stores whatever it is given. The setup is missing a written meaning, a list of allowed values, an owner, and a rule for who may change it.

## Start with the properties your reports depend on

You do not need to document every property on day one. Start with the ones a report, a required-field rule, or a handoff already depends on.

A practical first list:

- **Deal properties** that feed the pipeline and the forecast, such as amount, close date, deal stage and lost reason.
- **Contact and company properties** you filter by, such as lifecycle stage, lead source, country and industry.
- **Owner properties**, because routing and reporting by rep both read them.
- **Any custom property** a workflow, import or required-field rule already writes to or checks.

If a property sits unused, leave it for later. Documenting a field nobody reports on is busywork. Documenting close date after the forecast is already wrong is too late.

Required fields by deal stage are a good prompt for this list. If a deal must have a close date at Proposal, that property needs a written meaning and a named owner. See {% include post-link.html slug="hubspot-required-fields-by-deal-stage" text="how to set required fields by deal stage in HubSpot" %}.

## What to write down for each property

Keep each entry short enough that a new hire can fill the field without asking. For every property on the first list, write:

1. **Meaning.** One or two sentences on what the property is for, and what it is not for. "Close date is the date we expect the deal to be won, not the date of the last meeting."
2. **Allowed values.** For a dropdown, list every option and when to pick it. For free text you still report on, write the format, such as a two-letter country code or a full country name. Prefer dropdowns for anything you will filter or report on.
3. **Who fills it in.** The rep, marketing, an import, or HubSpot itself. If HubSpot sets the value, say so, so nobody overwrites it by hand.
4. **Owner.** The person who owns the definition. On a small team that is often Sam, the admin, for data rules, with Dana, the sales lead, agreeing what sales properties mean.
5. **Who may change it.** Separate two kinds of change: editing a value on one record, and changing the property itself, such as adding a dropdown option or switching the field type.

A short table is enough (Example; adjust to your properties):

| Property | Meaning | Allowed values | Owner | Who may change the property |
|---|---|---|---|---|
| Close date | Date the deal is expected to be won | A real date, not a placeholder | Dana | Sam, after Dana agrees |
| Lost reason | Why a deal was closed lost | The dropdown options you agreed | Dana | Sam, after Dana agrees |
| Lead source | Where the contact first came from | The dropdown options you agreed | Sam | Sam |
| Country | Where the company is based | One written format | Sam | Sam |

Put this in the same place as your {% include post-link.html slug="sales-rules-of-engagement-document" text="rules of engagement" %}, so the people filling records and the people building reports read one version.

## Why the documentation matters

A property with no written meaning drifts. Reports split the same idea across three spellings. Imports write values the dropdown does not have. A new hire copies whatever the last record used.

The gap shows up in ordinary work:

- **Reports** count "United States", "USA" and "US" as three countries.
- **{% include post-link.html slug="import-contacts-hubspot-without-duplicates" text="Imports" %}** overwrite a clean dropdown with a free-text guess, because the file used a different label.
- **Merges** have to pick a winning value for each property. Without a written rule, the surviving value is a coin toss. See {% include post-link.html slug="merge-duplicate-contacts-hubspot" text="how to merge duplicate contacts in HubSpot" %}.
- **Handoffs** stall when customer success inherits a closed-won deal whose custom properties nobody can explain.

Writing the meaning down does not fill the field. It gives everyone the same answer when they do.

## How to document HubSpot properties in the portal

HubSpot already gives each property a place for a description. Use it, and keep the longer dictionary next to your other CRM rules.

1. **Open Properties.** In HubSpot, click the settings icon, then go to **Properties** in the left sidebar. Filter by object, such as Deal properties.
2. **Check whether a default property already covers the need.** HubSpot ships default properties for contacts, companies, deals and tickets. Creating a second "Lead source" next to the default one splits your reports.
3. **Add the meaning on the property.** HubSpot's property editor has a Documentation tab for optional context and how a user should fill in values. Put the one-line meaning there so it shows up where people edit the field.
4. **Set the field type and options on purpose.** Use a dropdown when you will report on the value. Write the options in the dictionary before you add them in HubSpot.
5. **Note the internal name.** After a property is created, you cannot edit its object type or internal name. You can still change the label people see. Integrations and imports often use the internal name, so record it.
6. **Limit who can create and edit properties.** HubSpot lets you set who can view and edit a property, and creating or editing property settings needs the right permissions. Keep that with Sam unless your team has agreed otherwise.

Menus and options change, and some features depend on your HubSpot subscription, so check HubSpot's current documentation for your plan.

When you add a custom property, decide the meaning, the allowed values and the owner before you click Create. A property created for one campaign, with no owner, is how portals collect unused fields.

## Who should approve a change to a property

Changing a property is not the same as filling in a value on one record. Adding a dropdown option, renaming a label, or changing a field type can break a report, a workflow or an import in one step.

A practical split for a small team:

- **Filling in or correcting a value** on a record the person owns can follow your usual data rules.
- **Creating a property, changing its type, or editing its options** waits for Sam, the admin.
- **Changing what a sales property means**, such as when a deal counts as lost for a given reason, needs Dana to agree first, then Sam to make the change.

Write those names next to the property list.{% include post-link.html slug="who-should-approve-crm-changes" before=" More in " text="who should approve CRM changes, and when" after="." fallback="" %}

## Where Alfie fits

Alfie tidies property values your team already agreed, such as emails, phone numbers, websites, countries and states, and clears placeholder values like "test" or "n/a". It proposes each fix, and the change waits for your admin. Deals missing the details your team agreed are flagged to the owner in a Slack digest, not filled in automatically. In the first week Alfie only reads HubSpot: it shows what it would fix and changes nothing. Approvals start in week two. See [what Alfie does](/features/).

## A short property documentation checklist

- **Start with report properties:** document the fields your pipeline, forecast and required-field rules already depend on.
- **Write meaning, values, owner and who may change it:** keep one dictionary, and put the one-line meaning on the property in HubSpot.
- **Keep property-setting changes with a named admin:** filling in a value is everyday work; changing the property itself waits for a yes.
