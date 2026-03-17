# Global Sites Translation Runbook (Local Author)

This runbook uses:
- Blueprint source: `/content/globalsites/language-masters/en`
- Seeded config: `/conf/globalsites/settings/cloudconfigs/translation/globalsites-default`
- Sample project: `/content/projects/globalsites-translation-sample/en-to-ca-fr-and-us-es`

## 1) Verify preconditions in local SDK

1. Start local AEM Author and sign in (`admin/admin` if default).
2. Confirm site roots exist in Sites:
   - `/content/globalsites/language-masters/en`
   - `/content/globalsites/us/es`
   - `/content/globalsites/ca/fr`
3. Confirm translation config node exists in CRX/DE:
   - `/conf/globalsites/settings/cloudconfigs/translation/globalsites-default`

## 2) Kick off from Sites (recommended)

1. Go to **Sites** and select `/content/globalsites/language-masters/en`.
2. Open **References** rail.
3. In **Language Copies**, pick target locales:
   - `us/es`
   - `ca/fr`
4. Choose **Update Language Copies** (or **Create & Translate**, depending on UI label).
5. Select:
   - **Scope**: include subpages as needed
   - **Project Title**: `LM EN to CA FR and US ES`
   - **Config**: `globalsites-default`
6. Submit to create translation jobs/projects.

## 3) Validate in Projects console

1. Go to **Projects**.
2. Open `Global Sites Translation Projects (Sample)`.
3. Open `LM EN to CA FR and US ES`.
4. Confirm translation job/cards include:
   - Source: `/content/globalsites/language-masters/en`
   - Targets: `/content/globalsites/ca/fr`, `/content/globalsites/us/es`
5. Start the job (manual/human flow in local SDK).

## 4) Approve and promote translated content

1. Review translated pages in `ca/fr` and `us/es`.
2. If using workflowed approval, complete review tasks in **Inbox**.
3. Publish approved locale pages from Author.

## Notes

- In local SDK, translation connector behavior is often mock/manual; project/job scaffolding is still valid for workflow testing.
- This repository seeds a sample project node for reproducible local testing; editors can still create fresh projects from Sites UI.
