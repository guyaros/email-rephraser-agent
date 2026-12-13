# Email Rephraser Agent

An AI-powered tool for rephrasing professional support emails to equipment suppliers.

## What it does
Takes rough email drafts, bullet points, or notes and rephrases them into clear, professional emails tailored to supplier support or other teams. 
The agent considers device details, urgency level, conversation context, and previous supplier messages to generate a relevant and coherent reply.

## Key features
- Device model selector (Formlabs and Markforged devices)
- Urgency levels: Low, Normal, High (production blocker)
- Tone and goal selection
- Optional context, actions taken, and previous message fields
- Outputs a subject line and email body
- Editable output with "Improve this version" option
- Formlabs support ticket: for Formlabs devices, "Open Formlabs support ticket" copies the ticket data
  (prefixed `FORMLABS-TICKET:` JSON) and opens support.formlabs.com/s/contact-support; the user's
  "Fill Formlabs" bookmarklet (built at runtime from `formlabsFiller()` in index.html) fills the form.
  It always fills the "I am a Formlabs Reseller" variant of the form, with country Israel.
  Contact details (email, additional email, phone) are saved in localStorage (`formlabs_profile`).
  The reseller form's date field only accepts US format ("Mar 15, 2025"); the filler converts it.
  If Formlabs changes field names (GuestCountry_List, SupportHardware_type, SupportSerial_Name,
  SupportDate_of_Sale_to_Customer, SupportService_Plan, SupportDescription_of_issues, ...), update
  `formlabsFiller()` and the `FORMLABS_HARDWARE` mapping, then re-drag the bookmarklet.

## Tech stack
- Pure HTML / CSS / JavaScript (single file)
- Anthropic Claude API (claude-sonnet)
- Hosted on GitHub Pages

## Live URL
https://guyaros.github.io/email-rephraser-agent/

## Source
`index.html`