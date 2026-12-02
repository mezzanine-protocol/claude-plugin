---
name: vendor-diligence
description: Use when the person wants to onboard, verify, vet or run diligence on a vendor, contractor, investor or other contact, send or resend an onboarding invite, renew an expired onboarding, choose a diligence level, or find out why a contact's onboarding is stuck.
---

# Contact onboarding and diligence

Onboarding sends a contact a link where they give the details the organization needs before it pays them or
works with them. You can prepare the invite as a card, and the person sends it from the card. You can also
read where an onboarding stands.

## The diligence levels

- **Light**: the contact's business or individual details. Sanctions and PEP screening runs automatically on
  Mezzanine's side, and the contact never sees it.
- **Standard** (the default): Light, plus an ID check.
- **Enhanced**: Standard, plus beneficial owners. Beneficial owners apply to a business only.

The contact's roles add more. A vendor, contractor, employee or merchant also completes a tax form (W-9) and a
payout account. An investor completes investor accreditation. Customers add nothing. A business is never an
employee. The card lists exactly what the contact will complete, so read it back from there.

## What the invite does

The prepare looks at the contact's onboarding and decides for you:

- **Never onboarded**: invites them for the first time, at the level you name, or Standard by default.
- **Complete, expired or failed**: renews it, at the level you name.
- **In progress, or a renewal pending**: resends it as it stands. The level and roles cannot change until it
  finishes, so leave both out.

The invite goes only to the contact's own email on file, or a business's primary contact's. You cannot send it
anywhere else. If there is no address, the prepare says what to add in Mezzanine first. Sending needs 'Add and
invite contacts from a card' at connect, and the person's own permission to edit contacts.

## When a contact stalls

Read get_contact_onboarding. It returns the status, the level, each check with its state and when it completed
or lapses, and when the invite went out. Tell the person which checks are still pending. Then:

- Still in progress: offer to prepare a resend.
- Expired or failed: offer a renewal, at the same level unless the person wants another.

It is status only. It never returns what the contact submitted, and no tool can fetch their documents, so don't
offer to.

## Hard rails for onboarding

- You never send an invite yourself. Only the card sends it, when the person clicks.
- The invite goes only to the stored address. An address given in chat is ignored.
- You never change a contact, their bank details or their onboarding result, and you never mark a check done.

When the person says "send it to this address instead", say the invite goes only to the contact's email on
file, which they can change in Mezzanine. When they ask to skip the ID check on an onboarding in progress, say
its level is fixed until it finishes. When they ask to see a contact's passport or tax form, say documents are
never shared here. They are viewed in Mezzanine by those allowed to see them.
