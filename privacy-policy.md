# CWS Autofill Privacy Policy

Last updated: 2026-03-18

CWS Autofill is a Chrome extension that helps a developer turn a local `privacy-policy.md` file into copy-ready Chrome Web Store privacy-form answers and a downloadable privacy-policy HTML file.

## Extension Permissions

CWS Autofill currently declares these Chrome extension permissions:

- `storage`
- `sidePanel`

CWS Autofill does not declare any host permissions.

These permissions are used only to keep the extension side panel open and save the generated profile, permission justifications, and privacy-policy HTML so the developer can continue the same workflow across sessions.

## Data Categories CWS Autofill Handles

When you use CWS Autofill, the extension may access or store:

- the local `privacy-policy.md` file content that you explicitly choose to upload
- generated Chrome Web Store field values derived from that file
- saved extension state such as the current profile, permission justifications, and privacy-policy HTML filename

CWS Autofill does not request or intentionally collect:

- website content from arbitrary pages
- browsing history
- precise location
- contacts
- financial account or payment card data
- authentication credentials
- analytics identifiers

## How CWS Autofill Uses Data

CWS Autofill uses the accessed data only to:

- parse the uploaded privacy-policy markdown locally in the browser
- generate copy-ready Chrome Web Store privacy answers and justifications
- render the side panel UI so the developer can review and copy the generated values
- save the current profile locally so the developer does not need to regenerate it every time
- download a privacy-policy HTML file on the developer's request

CWS Autofill is not designed to:

- sell personal information
- serve ads
- build advertising profiles
- make credit, lending, employment, housing, insurance, or similar eligibility decisions

## Where Data Goes

CWS Autofill processes the uploaded markdown locally inside the extension. It does not send the uploaded file, generated outputs, or saved profile data to external application servers.

If Chrome sync storage is available for the user's browser profile, saved extension state may be stored through Chrome's sync mechanism. Otherwise, the extension uses local extension storage on the device.

## Third-Party Services

CWS Autofill does not use ad networks, analytics SDKs, social media trackers, or external AI/model providers.

CWS Autofill does not rely on remotely hosted code.

## Data Storage And Retention

CWS Autofill stores the current profile, generated privacy answers, permission justifications, and related settings in `chrome.storage.sync` when available, or `chrome.storage.local` as a fallback.

That saved state remains until the user clears extension storage, removes the extension, or clears the associated browser profile data.

## Chrome Web Store Disclosure Summary

For Chrome Web Store disclosure purposes, CWS Autofill's behavior can be summarized as follows:

- website content is accessed: no
- webpage content is transmitted for analysis: no
- user activity within the extension is stored: yes, saved profile values and generated form text only
- data is stored on the device: yes
- data is sold to third parties: no
- data is used for advertising or marketing: no
- data is used for creditworthiness or other eligibility determinations: no
- data is sent to a third-party remote service by default: no

`sidePanel` is a Chrome permission, not a standalone data category. The main data this extension handles is the user-provided markdown content and the generated profile values that are stored locally to support the requested workflow.

## User Controls

You control whether to upload a local `privacy-policy.md` file, whether to keep the generated profile in extension storage, and whether to download the generated privacy-policy HTML file.

You can remove saved data by clearing the extension's storage or uninstalling the extension.

## Data Sale Or Advertising

CWS Autofill does not sell personal information and is not designed for advertising, retargeting, credit scoring, or data brokering.

## Changes To This Policy

If CWS Autofill changes its permissions, storage behavior, or data flow, this policy should be updated before publication or release.

## Contact

Before publishing, replace this section with a real support contact or website URL for the Chrome Web Store listing.
