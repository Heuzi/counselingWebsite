# Counseling and Psychology Research Website: Strategic Plan

Last updated: December 9, 2026.
Workspace: `D:\counselingWebsite`.

## Goal and current status

Create a professional bilingual website with two equally prominent components: a counseling service and a psychology research lab involving Berry College research students. Keep initial hosting and maintenance costs as low as possible.

Planning only: no website has been implemented or deployed. Review the numbered points below one at a time, recording decisions here before moving to the next point. Assistant recommendations remain proposals until the user selects them.

## Original Squarespace site archive

The December 8, 2026 archive preserves all five pages listed in the owner’s Squarespace Pages panel. Open the [offline index](archive/2026-12-08-squarespace/index.html) to browse the full desktop and mobile captures, original Chinese and English text, layout details, and 17 local image files. A [portable ZIP](archive/ephemeralpsy-squarespace-2026-12-08.zip) contains the same reference materials.

| Original page | Path | Material to reuse |
| --- | --- | --- |
| Home | `/home` | Welcome, four illustrated statements, invitation to a free 15-minute phone conversation. |
| About | `/` | Original landing page, practitioner portrait and biography, clinical background, and approach to therapy. |
| Services | `/services` | Focus areas, three steps for starting counseling, descriptions and historical prices for three services. |
| Contact | `/contact` | WeChat information and the blank inquiry form with its bilingual labels and choices. The original booking buttons pointed here. |
| Appointments | `/appointments` | Unlinked page with a welcome and an Acuity embed that displayed an expired-trial notice. |

Use the archive as the source for the old practice website. The new lab section needs its own content. The confirmed first release uses direct contact. Review the archived fees, credentials, service area, contact details, and crisis resources with the owner before reusing them in public copy.

## Confirmed requirements

- Counseling and research receive equal prominence, with a clear switch between them.
- Support English and Chinese.
- Use direct contact through email, phone, WeChat, or similar means.
- No clinical scheduling, intake forms, payments, accounts, or custom backend features in the initial version.
- Forms and/or scheduling are planned for a later version. Make those additions possible without rebuilding the public site or unnecessarily changing hosts.
- Website portability is a confirmed design requirement from the beginning: keep the complete project under the user's control and make it practical to change hosting or integration providers while preserving the public site's content and design.
- Prefer free hosting; a paid service is not required simply to achieve a professional appearance.
- The user is comfortable having Codex edit files; a visual content editor is not required.
- The user welcomes alternative designs and questions.

## Review sequence

| Point | Topic | Status |
| --- | --- | --- |
| 1 | Names, identity, and audience | Pending |
| 2 | Site structure and navigation | Proposed |
| 3 | Visual direction | Proposed |
| 4 | Content and bilingual presentation | To define |
| 5 | Technology, hosting, and costs | Phased functionality, portability, and Cloudflare Registrar confirmed. Transfer pending. |
| 6 | First version and review | Future step |
| 7 | Launch and ongoing updates | Future step |

### 1. Names, identity, and audience

Decide the public name of the counseling practice, the research lab, and the overall site. Clarify whom each section serves: prospective counseling clients, Berry College research students, and any other intended visitors. Establish the lab's research focus and a short description of each component.

Recommendation: keep the two components connected through a shared introduction, while making each section's purpose and contact details clear. Identify the research lab's Berry College affiliation explicitly.

Decision: pending.

### 2. Site structure and navigation

Recommendation: a shared homepage with a short introduction and two equal entrances. Keep Counseling / Research Lab and English / Chinese switches available throughout. Allow visitors to link directly to either section.

Proposed structure; individual items may be sections or separate pages depending on available content:

```text
Home: short introduction and two equal entrances
Counseling
  About the counselor
  Services and approach
  Contact: email, phone, WeChat
Research Lab
  Research
  People
  Publications
  News
  Join the lab / Contact
```

Decision: pending.

### 3. Visual direction

Reference preferences:

- [Zhou Psychology](https://www.zhoupsychology.com/): the user likes the ability to switch between service and research.
- [Gratitude Interventions and Practices Lab](https://indianauresearch.wixsite.com/gratitude): the user prefers its professional presentation. Its mission-focused homepage and Research / Publications / News / Lab Members navigation are useful models for the lab section.

Options discussed:

| Direction | Appearance | Intended benefit |
| --- | --- | --- |
| Warm academic | Warm ivory, navy, muted sage, elegant headings, generous spacing, portrait and lab photographs | Balance an approachable counseling service with academic credibility |
| Modern research institute | White background, strong typography, wide photographs, restrained accent color | Give the lab and student work a prominent professional presentation |
| Minimal scholar | Simple typography, compact navigation, emphasis on text and publications | Keep a growing research section straightforward to maintain |

Assistant recommendation: warm academic, with related visual styles across the two sections. This is not yet the user's choice.

Template references for comparison: [Academic Pages](https://academicpages.github.io/) and [AstroWind](https://github.com/arthelokyo/astrowind). No template has been selected.

Decision: pending.

### 4. Content and bilingual presentation

Gather the existing material needed for the agreed structure: counselor biography, services and approach, public contact details, lab mission and research topics, member information, publications, news, and student involvement opportunities. Identify available portraits and lab photographs.

English and Chinese support is confirmed. Decide whether both sections will have complete translations, which language opens by default, and which Chinese writing system to use. Keep the language switch distinct from the counseling/research switch.

Use supplied or verified content. Do not invent credentials, research findings, student identities, or contact information. Publish only the contact methods the user chooses.

Decision: content inventory and translation scope pending.

### 5. Technology, hosting, and costs

Assistant recommendation: build the public website as a static site, keep the source files in GitHub, and host it using Cloudflare Workers Static Assets on the free plan. Add forms and scheduling as separate integrations when needed. Those additions should normally be changes to the contact/booking part of the site, rather than a move to a different host.

Proposed progression:

| Stage | Public website | Contact or booking behavior | Cost approach |
| --- | --- | --- | --- |
| Initial launch | Bilingual counseling and lab pages | Display email, phone, WeChat, and other selected contact details | Aim for zero hosting cost; optional annual domain registration |
| Add forms | Keep the site and its URLs | Connect a suitable hosted form service, or add a small endpoint for ordinary inquiries if needed | Select the service and plan after defining the information collected |
| Add scheduling | Keep the site and its URLs | Add a booking link or supported embedded scheduler from the chosen provider | Public hosting can remain free; scheduling service fees are separate |
| Custom functionality, only if justified | Preserve the public pages | Add selected server endpoints or a separate backend | Use free allowances where suitable; estimate storage, email, and other services separately |

Portability requirements (confirmed):

- Keep complete source files, English/Chinese content, images, and other required assets in a user-controlled project/repository. GitHub remains the proposed repository service.
- Make the initial public site deployable as standard static files on another compatible host. Keep any hosting-specific configuration or future server adapters separate from the main content and design.
- Keep form and scheduling integrations separate and configurable, so replacing a provider does not require rebuilding the public site. Evaluate data export/import capabilities before choosing a future provider; transferring appointments or submissions may require additional work.
- Retain control of `ephemeralpsy.com` and preserve public paths when changing hosts. The user chose to transfer the existing registration to Cloudflare.
- Document local setup, build commands, required configuration, and deployment steps, including an alternative compatible hosting path. Keep credentials out of tracked source files.

Implementation recommendations, not yet selected:

- Astro is a suitable starting point: generate static pages initially, with the option to add server-rendered pages or endpoints later using an appropriate adapter. Configuration and deployment work would still be needed for that change.
- For counseling appointments or intake, prefer a suitable healthcare service linked from the public site. Evaluate its handling of patient information and required agreements before collecting information. If HIPAA applies, relevant cloud providers handling electronic protected health information require a business associate agreement; free public website hosting is not itself a clinical data solution.
- Distinguish general lab inquiries from counseling appointment/intake information when choosing the future form service. The exact fields and scheduling workflow remain undecided.

Hosting findings from the earlier discussion:

- Cloudflare: the preferred free hosting candidate. Static asset requests are free and unlimited, subject to platform limits on assets and other resources. Workers can add custom server logic later; its paid plan currently starts at USD 5/month plus applicable usage and other service costs. A paid Workers plan is not required merely to link to a booking provider. Cloudflare Pages is another supported option.
- Netlify: the main alternative if built-in handling of ordinary inquiry forms is the priority. The current Free plan includes 300 credits/month; forms are free and unlimited on credit-based plans, while deployments, traffic, and other metered features use credits. The Personal plan currently starts at USD 9/month. These form features should not be assumed suitable for clinical information.
- GitHub Pages: suitable for a research-only site, but restrictions on running an online business make it a questionable fit for a combined site advertising paid counseling. Storing source files in GitHub is separate from using GitHub Pages as the host.
- Wix: a visual editor and free hosting with Wix branding; connecting a custom domain and removing ads require a paid plan.
- Hostinger: a paid alternative that is unnecessary for the initial requirements.

Cost approach: keep public hosting free for as long as it meets the site's needs. A provider-supplied address avoids domain registration costs; a custom domain offers a stable public address independent of the host. Budget for any future form/scheduling subscription separately. The hosting figures above were checked November 2, 2026; recheck terms and limits before setup.

Existing domain and possible Squarespace exit (November 28, 2026):

- The user reports owning `www.ephemeralpsy.com` and seeing an expired-account message on the old website, and asks about using the domain with the new site while leaving Squarespace.
- A read-only lookup of the authoritative Verisign .com RDAP record on November 28 lists `ephemeralpsy.com` with registrar Squarespace Domains LLC and registry expiration July 5, 2027. The listed statuses are client delete prohibited and client transfer prohibited; no expired/redemption status is listed. These public records do not verify which user account controls the registration or its billing settings.
- The reported message appears to concern the old website subscription. Domain registration and website hosting are separate: an active domain can remain registered at Squarespace while pointing to a website hosted elsewhere. Annual domain renewal remains necessary even if public website hosting is free.

Registrar costs checked December 1, 2026 (USD before any applicable tax):

- Keeping the existing registration at Squarespace costs $0 to connect the new site during the current term. Squarespace lists a standard `.com` at $20 per year. Confirm the renewal price for this domain in the account. [Squarespace domains FAQ](https://support.squarespace.com/hc/en-us/articles/205812208-Squarespace-domains-FAQ)
- Cloudflare Registrar lists $11.17 to transfer a `.com` and $11.17 per year to renew. The transfer normally extends the existing term by one year. Cloudflare estimates about 30 minutes of active work and up to 10 days to finish. First activate Cloudflare DNS and verify any domain email records, then unlock the domain at Squarespace and authorize the transfer. [Cloudflare prices](https://pricing.registrar.cloudflare.com/?q=com) · [Transfer guide](https://developers.cloudflare.com/registrar/get-started/transfer-domain-to-cloudflare/)

The user chose Cloudflare Registrar on December 1. The website can still move to another host. Moving authoritative DNS away from Cloudflare later would require a registrar transfer. [Cloudflare Registrar FAQ](https://developers.cloudflare.com/registrar/faq/)

#### Transfer `ephemeralpsy.com` to Cloudflare

The December 1 public registry check showed expiration on July 5, 2027, a transfer lock, four `googledomains.com` nameservers, and an unsigned DNS delegation. Account access and domain email use still need confirmation. [Verisign registry record](https://rdap.verisign.com/com/v1/domain/ephemeralpsy.com)

1. Open `ephemeralpsy.com` in the [Squarespace Domains dashboard](https://account.squarespace.com/domains). Verify access to the registrant email inbox and save a copy of the existing DNS records. Identify any email service or forwarding attached to the domain.
2. Add `ephemeralpsy.com` to a Cloudflare account on the Free plan. Compare the imported DNS records with the saved copy, including `www` and any mail or verification records. Add missing records. If DNSSEC is enabled, follow Cloudflare's instructions to disable it before switching nameservers.
3. In Squarespace, replace the existing nameservers with the exact pair assigned in the Cloudflare dashboard. Wait for Cloudflare to show **Active** and test any existing domain email. [Squarespace nameserver instructions](https://support.squarespace.com/hc/en-us/articles/4404183898125-Review-change-or-reset-your-domain-s-nameservers)
4. Unlock the domain at Squarespace and request the transfer code. Enter it directly in Cloudflare under **Transfer Domains**, review the price and authorize payment. After completion, verify the new expiration date and auto-renew settings. [Squarespace transfer instructions](https://support.squarespace.com/hc/en-us/articles/205812338-Transfer-a-domain-away-from-Squarespace) · [Cloudflare transfer guide](https://developers.cloudflare.com/registrar/get-started/transfer-domain-to-cloudflare/)

The registrar decision is confirmed and the transfer is pending. Cloudflare Workers Static Assets remains the recommended host. The new site's preview and launch can proceed separately from the transfer.

### 6. First version and review

After the earlier choices are settled, build a small first version around the agreed homepage and two sections. Review its appearance and navigation before expanding content.

Check the result on desktop and mobile, including readable English/Chinese text, working section and language switches, direct links, and the chosen email/phone/WeChat contact options. Review factual content and translations with the user before launch.

Verify portability before launch: confirm the site builds from a clean checkout using the documented steps, produces standard static output for the initial version, and has a documented deployment path to another compatible host without replacing its content or design. This does not require purchasing or deploying to a second host.

Decision: implementation has not started.

### 7. Launch and ongoing updates

Once the first version is ready, configure the selected host and address, then verify the live pages and links. Maintain member information, publications, news, and contact details through file edits with Codex. Keep this handoff updated with decisions and remaining work.

Forms and scheduling are planned for a later version, using the staged approach in Point 5. Payments, accounts, and other backend features are not currently planned. No Git commit, push, hosting account setup, or deployment has been requested yet.

Decision: launch timing and update routine pending.

## Where to resume

The old website is archived locally. For reconstruction, start from the offline index above. On December 9 the signed-in Squarespace Domains dashboard showed the domain as active, expiration July 5, 2027, and auto-renew enabled. All three records shown in DNS Settings were saved in the [DNS backup](domain-transfer/2026-12-09/dns-records.csv). Squarespace showed no custom records, MX records, or email forwarding rules. The owner confirmed access to the registrant's Berry email address.

On December 9 all three records were saved as **DNS only** in Cloudflare and verified on the **Review your DNS records** screen. Their names, types, and destinations match the Squarespace backup. Cloudflare shows TTL **Auto** for each.

On December 9, 2026, after email verification, Squarespace confirmed **Nameservers updated** at 2:57 PM. Its Domain Nameservers screen listed only `kyree.ns.cloudflare.com` and `stephane.ns.cloudflare.com`, the pair Cloudflare assigned to `ephemeralpsy.com`. These replaced the four `googledomains.com` nameservers. DNSSEC was off before the change.

Cloudflare DNS is **active** for `ephemeralpsy.com`. After initially reporting that nameserver propagation was pending, the domain overview displayed **Your domain is now protected by Cloudflare** on December 9, 2026.

The next step is to unlock the domain in Squarespace and select **Request transfer code**. Squarespace then emails the registrant, who enters the code directly in Cloudflare. The registrar transfer is pending. [Squarespace transfer instructions](https://support.squarespace.com/hc/en-us/articles/205812338-Transfer-a-domain-away-from-Squarespace) · [Cloudflare transfer guide](https://developers.cloudflare.com/registrar/get-started/transfer-domain-to-cloudflare/)

## Hosting sources consulted during planning

- https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/
- https://developers.cloudflare.com/workers/platform/pricing/
- https://developers.cloudflare.com/pages/
- https://www.netlify.com/pricing/
- https://docs.netlify.com/manage/forms/usage-and-billing/
- https://docs.astro.build/en/guides/on-demand-rendering/
- https://support.simplepractice.com/hc/en-us/articles/115004734123-Adding-the-appointment-request-widget-to-your-website
- https://www.hhs.gov/hipaa/for-professionals/faq/may-a-hipaa-covered-entity-or-business-associate-use-cloud-service-to-store-or-process-ephi/index.html
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- https://support.wix.com/en/article/what-premium-plans-does-wix-offer
- https://rdap.verisign.com/com/v1/domain/ephemeralpsy.com
- https://support.squarespace.com/hc/en-us/articles/205845348-What-to-do-with-your-domain-if-you-cancel-your-website
- https://support.squarespace.com/hc/en-us/articles/215744668-Point-a-Squarespace-domain-to-another-site
- https://support.squarespace.com/hc/en-us/articles/205812338-Transfer-a-domain-away-from-Squarespace
