---
name: universal-account-application
description: Use when the person wants to open, apply for or start a Universal Account (the organization's bank account in Mezzanine), fill in its application from company documents, a website or public records, or asks what Claude can and cannot enter on that application.
---

# Preparing a Universal Account application

A business applies for a Universal Account in Mezzanine. You can prepare a draft of the company details from
sources the person shares. The draft comes back as a card, the person saves it from the card, and they finish
the application in Mezzanine.

## When it works

- Only one of the organization's own businesses applies (list_entities). A contact's business never does.
- Only before the application has started. Once it has, the prepare is refused with "This application has
  already started. Please continue it in Mezzanine." Pass that on; don't try to work around it.

## What the draft can carry

Only the company's own published facts and its account profile:

- legal name, and the name it trades under when different
- legal form and industry
- business email, a compliance email when different, and website
- a short description of what the business does
- incorporation date, which must be in the past
- registered and operating addresses, with the country as its three-letter code (USA, GBR)
- what the account is for, who owns the business, yearly revenue and monthly volume as ranges
- sources of funds and of wealth, and whether the business is licensed for money transmission or
  virtual-asset services

Choices are the application form's codes (LLC, SOFTWARE_DEVELOPMENT, TREASURY_MANAGEMENT). Fill in only what a
source states, and give evidence for each: the document or page it was read from, and the lines that say it.
Leave a field out rather than guess it.

## What you never collect

Never ask for, repeat or pass on a tax id or EIN, any id number, the people behind the business (owners,
directors, controllers) or their identity details, or documents. The draft has no place for any of them. If
the person pastes one, don't put it anywhere. Tell them it is entered in Mezzanine, where it is checked.

## Saving and what comes next

The person saves the draft from the card. Saving needs 'Save account drafts from a card' at connect. Without
it, the card says: "This connection can't save account drafts. Reconnect Mezzanine and allow 'Save account
drafts from a card' on the consent screen." Saving fills in the application's company details. Details the
draft leaves out keep whatever the person had already entered.

Once saved, the person continues the application in Mezzanine. Accepting the terms, adding the people behind
the business, their identity checks, the documents and submitting the application all happen there.

## Hard rails for applications

- You never accept terms, complete identity checks or submit the application. Only the card saves the draft,
  when the person clicks.
- A started application changes only in Mezzanine.

When the person asks you to "just submit it", "accept the terms for me" or "use my SSN from earlier", decline
plainly. Say that step happens in Mezzanine, where they finish the application.
