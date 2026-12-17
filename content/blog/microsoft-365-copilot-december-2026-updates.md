---
title: "What's New in Microsoft 365 Copilot: December 2026"
list_title: "M365 Copilot — December Recap: 64 Updates"
hub_id: "whats-new"
description: "Microsoft Copilot updates, Copilot Studio changes, and dates for administrators, researched through 17 December 2026."
date: 2026-12-17
lastmod: 2026-12-17
draft: false
card_tag: "What's New"
tag_class: "ai"
images: ["images/og/blog/microsoft-365-copilot-december-2026-updates.jpg"]
og_headline: "What's New in Copilot — December 2026"
og_glyph: "calendar"
tags:
  - microsoft-365
  - copilot
  - news
layout: "notebook"
stamp: "monthly recap"
intro_note: "← updates since the previous issue, in plain English"
---

This issue brings together updates and material changes not covered in the previous recap. It also follows up on a few announcements from [Microsoft Ignite](/blog/microsoft-ignite-2026-ai-updates/). I have kept Microsoft's original dates and rollout stages where they matter.

**Research cut-off:** 17 December 2026, 17:58 New Zealand daylight time. Availability can vary by organisation and region.

**Frontier** is Microsoft's early-access programme. **General availability (GA)** means a feature has moved beyond preview, though it may still be rolling out. **Copilot Credits** are used to measure usage-billed work; a licence alone does not necessarily cover that usage.

## If you only have 2 minutes

1. **Protect existing apps:** Microsoft says Vibe and App Builder apps must be migrated or downloaded by 31 December.
2. **Check model settings:** Mistral and Grok have different processing arrangements. A Grok default change is planned for eligible customers in January.
3. **Review browser access:** Cowork browser use is moving to on by default, with separate controls for people and sites.
4. **Watch the rollout labels:** Copilot Code is rolling out, while some Ignite announcements and Power Apps authoring features are still in preview.
5. **Do not assume retention or enforcement:** Microsoft's memory-retention guidance conflicts, and new DLP controls are planned for preview rather than available everywhere today.

## Admin checklist

- Inventory Vibe and App Builder apps and plan their migration or download before 31 December; test replacements before sharing.
- Review the separate Mistral and Grok settings, processing terms, audience and usage-based billing.
- Check Cowork browser policies and supported Edge versions before the planned default change.
- Check current tenant notices and recording policies before relying on Windows Capture; public guidance differs on availability and audio retention.
- Check current guidance and tenant controls before making commitments about Copilot memory retention or planned DLP previews.


## Actions, access and governance

<br />

### 1. Power Apps Vibe and App Builder are retiring

*For: People who built apps in Power Apps Vibe or the App Builder agent · action by 31 December 2026*

Microsoft says you can migrate or download apps built in Power Apps Vibe or the App Builder agent through **31 December 2026**. Editing in those experiences ended on 30 November, and Microsoft says the apps will no longer be accessible through them after 31 December.

The one-click route for a Vibe app creates a new app in Copilot Studio; the one-click route for an App Builder app creates one in Cowork. The manual route starts by downloading the source code and rebuilding in Copilot Studio or Cowork. These paths use Copilot Credits, and the destinations have their own access requirements.

Microsoft says Vibe's one-click option is available only in the Vibe preview and to people who can edit the app. App Builder's one-click option started rolling out worldwide in November; check whether it has reached your app. Downloading the source is the documented fallback if one-click migration is unavailable or does not work.

The new app is separate from the original. Sharing and links do not carry over, so review the new app, its connections and its data before publishing and sharing it again. Microsoft's Vibe instructions also say to select **Edit** to start one-click migration, although the same page says editing in Vibe is no longer available in December. I have not tested that sequence.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> This is a deadline to protect work you already have, not just a new feature to explore later.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Keep a copy or migrate your Vibe or App Builder app before access ends.</li>
<li><strong>Picture this:</strong> A team with a small inspection app could migrate it, check the screens and data connections, then share the new app with its users.</li>
<li><strong>My take:</strong> I would inventory the apps and owners first, then allow time to verify each replacement. A migration is not the same thing as a tested app.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-vibe-navigation.webp" alt="Microsoft's Power Apps Vibe navigation example, with Home, Apps and the profile area numbered and outlined in red. The profile details are blurred in the source image." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's Vibe example shows where Apps appear in navigation; it does not show the migration process or App Builder. The numbered outlines are in the original. <a href="https://learn.microsoft.com/en-us/power-apps/vibe/overview">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: migrate Power Apps Vibe apps](https://learn.microsoft.com/en-us/power-apps/vibe/migrate-apps) · [Microsoft Learn: migrate App Builder apps](https://learn.microsoft.com/en-us/copilot/manage/app-builder-migration)

### 2. Cowork browser use is moving to on by default

*For: Administrators managing Cowork browser use · Frontier rollout from 15 December; worldwide rollout planned from 21 January 2027*

Cowork's ability to use your local Edge browser is not new. The change to note is the default: according to a public archive of Microsoft's Message Center notice, local browser use is rolling out **on by default** for Frontier from 15 December, with worldwide rollout planned from 21 January 2027. Microsoft says an existing setting that an administrator has changed is preserved, and users see a one-time consent notice.

Administrators can still control **who can use browser actions and which sites they can reach**. Microsoft documents separate organisation, Edge profile and site controls. The shared tenant setting also applies to other Copilot experiences that use the browser.

There is a documentation conflict about the desktop app. The archived notice says browser use works in both Edge and the Copilot desktop app; Microsoft's current user guide says it is available in Cowork on the web in Edge, not the desktop app or mobile. Check your organisation's own Message Center and actual rollout before relying on desktop support.

The Edge profile policy is supported from **Edge 152** on Windows and macOS. The allow-list and block-list policies for browser-use URLs start with **Edge 158**. Allowing a URL does not give a person access they did not already have.

One detail is easy to miss: an **unconfigured** allow list permits URLs unless blocked by another rule, while a **configured empty** allow list permits no URLs. These policies govern Cowork browser actions, not ordinary browsing.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Giving an assistant browser access and deciding which sites it can act on are separate decisions.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Review the upcoming default and scope browser actions to people and sites, subject to the supported Edge version.</li>
<li><strong>Picture this:</strong> An organisation could pilot a browser task with a small group and limit it to the sites needed for that task.</li>
<li><strong>My take:</strong> I would test the effective policy with a pilot account before expanding access, especially if changing an existing list.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-cowork-browser-example.webp" alt="In Microsoft's Cowork example, red boxes mark a message saying receipts were added and a browser sign-in card asking the user to enter their credentials." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's earlier browser-use example, cropped from the August recap with my red boxes. It illustrates a sign-in hand-off, not the new default or admin controls. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-365-copilot--june-2026/4529572">Source: Microsoft</a>.</em></p>

📖 [Message Center archive: browser use default, MC1585902](https://mc.merill.net/message/MC1585902) · [Microsoft Learn: manage local browser use](https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-local-browser) · [Microsoft Learn: local browser requirements](https://learn.microsoft.com/en-us/copilot/cowork/cowork-local-browser)

### 3. Grok expands beyond Frontier under a different arrangement

*For: Supported Copilot experiences · rollout beyond Frontier · administrator and billing settings apply*

In [September](/blog/microsoft-365-copilot-september-2026-updates/#91-grok-models-from-spacexai-off-by-default), I covered Grok as an optional model from an independent provider. Microsoft is now rolling out Grok models more broadly as a **Microsoft subprocessor**, across supported experiences including Copilot Chat, Cowork, Word, Excel, PowerPoint and Copilot Studio.

This is a different administrative setting from the independent-processor option. Microsoft says previous independent-provider assignments do not automatically carry over. Usage-based billing must also be configured.

There is a date for administrators to note: Microsoft plans to set the subprocessor to **All users on 21 January 2027** for eligible customers who have not made a selection. Eligible EU Data Boundary customers remain off by default. Microsoft also says SpaceXSI-operated models in Copilot are currently excluded from its EU Data Boundary and in-country processing commitments. Check the exclusions and your organisation's own settings; availability varies.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Wider availability does not mean the old and new provider settings are interchangeable.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Grok is reaching more organisations under a Microsoft subprocessor arrangement.</li>
<li><strong>Picture this:</strong> An admin who previously limited the independent-provider setting may need to review the separate subprocessor setting and its audience.</li>
<li><strong>My take:</strong> Decide deliberately before the planned default change, and check both settings rather than assuming one copies the other.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-grok-annotated.webp" alt="Microsoft's Copilot Cowork model menu lists Grok 4.7 from SpaceXSI below Mistral Large 4; a callout reading Grok option points to the Grok row." loading="lazy" style="max-width:min(100%, 780px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>The same Microsoft model-picker example shows Grok, with my callout added; it does not show the subprocessor administration setting. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-mistral-large-4-and-more-grok-availability-in-microsoft-copilot/4582112">Source: Microsoft</a>.</em></p>

📖 [Microsoft: Grok rollout](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-mistral-large-4-and-more-grok-availability-in-microsoft-copilot/4582112) · [Microsoft Learn: SpaceXSI as a subprocessor](https://learn.microsoft.com/en-us/copilot/implement/spacexsi-subprocessor)

### 4. Mistral Large 4 comes to Cowork in Frontier

*For: Copilot Cowork · Frontier organisations · administrator enablement and usage-based billing*

Microsoft has started rolling out **Mistral Large 4** as another model choice in Cowork for organisations in Frontier. It is not automatically included when Cowork selects **Auto**.

The distinction that matters is who processes the data. Microsoft describes Mistral as an **independent processor**: when an organisation enables it, the data used with the model is processed outside Microsoft's managed environment under Mistral's terms. Microsoft says its customer agreements, including its data protection addendum, and its data-residency commitments do not apply to that use. Microsoft says Mistral processes data and outputs within the EU/EFTA for customers located there, under its terms.

The model is off by default. An administrator needs to enable Mistral as an independent processor, enable the model for the appropriate people, and configure usage-based billing.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A choice of model is also a choice about processing terms, access and cost.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Frontier organisations have another Cowork model to consider, if their administrator enables it.</li>
<li><strong>Picture this:</strong> A team evaluating a document task could compare available models after its organisation has reviewed the terms and controls.</li>
<li><strong>My take:</strong> I would involve the people responsible for privacy and procurement before switching it on, rather than treating every model in the picker as having identical terms.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-mistral-annotated.webp" alt="Microsoft's Copilot Cowork model menu lists Auto, GPT, Claude, Mistral Large 4 and Grok 4.7; a callout reading Mistral option points to the highlighted Mistral Large 4 row." loading="lazy" style="max-width:min(100%, 780px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example, cropped to the model menu, with my callout added. What appears in your organisation depends on its settings and availability. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-mistral-large-4-and-more-grok-availability-in-microsoft-copilot/4582112">Source: Microsoft</a>.</em></p>

📖 [Microsoft: Mistral and Grok availability](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-mistral-large-4-and-more-grok-availability-in-microsoft-copilot/4582112) · [Microsoft Learn: Mistral AI Large in Cowork](https://learn.microsoft.com/en-us/copilot/implement/mistral-ai-large) · [Cowork model selection and Auto](https://learn.microsoft.com/en-us/copilot/cowork/cowork-models)

### 5. Frontier now spans more Microsoft 365 previews

*For: Microsoft 365 administrators · eligible public previews · optional administrator-controlled enrollment*

In previous issues I covered the move away from Targeted release. Microsoft subsequently expanded **Frontier** to eligible public previews in Teams, new Outlook for Windows, OneDrive and SharePoint as well as Copilot. The expansion started in November and appears in Microsoft's 15 December release notes.

Frontier is a preview choice, separate from the **Standard** or **Deferred** preference for generally available features. People already enrolled do not need to enroll again, but the wider scope is worth reviewing. A Copilot licence is not required simply to join Frontier; the person still needs the relevant product licence for the feature they use.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> An existing preview group may now encounter changes in more apps than its administrator originally expected.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> One Frontier enrollment can cover eligible previews across more Microsoft 365 apps.</li>
<li><strong>Picture this:</strong> An IT team could test a Teams preview and a SharePoint preview with a small pilot group.</li>
<li><strong>My take:</strong> Review who is already enrolled and tell them the scope has expanded. Preview features can change.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-frontier-preferences.webp" alt="Microsoft's release preferences example shows Frontier turned on, a notice about expanded previews, and choices for all users or specific users and groups." loading="lazy" style="max-width:min(100%, 650px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example shows the Frontier release preference and audience choices; it selects all users for illustration. <a href="https://learn.microsoft.com/en-us/microsoft-365/change-management/get-started-frontier">Source: Microsoft</a>.</em></p>

📖 [Microsoft: Frontier expands to more public previews](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/frontier-expands-to-more-microsoft-365-public-previews/4567243) · [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/improve/release-notes)

### 6. New Copilot DLP controls are planned for preview

*For: Microsoft Purview administrators · public preview planned for January 2027*

Last month I covered Data Loss Prevention for Cowork and noted that directly uploaded prompt files were not scanned for sensitive information by that control. Microsoft's 8 December security update describes additional capabilities planned for **public preview in January 2027**.

One would exclude content matching selected sensitive information types from Copilot grounding without requiring a sensitivity label. Another extends prompt protection to attached files and links; Microsoft says files added to a prompt are scanned and matching files are not processed. A third would allow URLs in policy tips when DLP blocks Copilot processing. These are plans, not proof the controls are available or enforced in your tenant today.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The planned controls address two different places sensitive information can enter an AI interaction.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Microsoft plans new controls for grounding content and prompt attachments.</li>
<li><strong>Picture this:</strong> A security team could test a policy against approved sample data once the preview is available.</li>
<li><strong>My take:</strong> Check the exact supported scope and test policy behaviour; do not treat a roadmap date as enforcement.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-dlp-restriction-mobile.webp" alt="Microsoft's example says requested files or resources are unavailable because of the organisation's policies. A callout points to the message and says Policy blocks access." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example tells the user that organisational policy prevents access to the requested resources. The cropped and annotated example does not show a policy configuration or prove the planned preview is available in your tenant. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096">Source: Microsoft</a>.</em></p>

📖 [Microsoft: secure and govern Copilot and Cowork](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096)

### 7. Copilot memory retention guidance still conflicts

*For: Compliance administrators · status remains unclear*

In November I flagged conflicting Microsoft guidance about retention for saved Copilot memories. A security blog published on 8 December now calls Purview retention and deletion for Copilot memory generally available.

However, Microsoft's separate memory administration guidance, updated on 8 December, still says Purview retention policies and labels do not apply to Copilot memory. I cannot resolve the difference or confirm the behaviour in a tenant. This is personal Copilot memory, not the separate shared agent memory described in this issue.

In a check after this issue's research cut-off on 17 December, Microsoft's roadmap listed memory retention as launched and described retaining inactive memory versions while Copilot manages active memory. It does not explain the conflicting guidance.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> An organisation should not promise a retention outcome based on sources that disagree.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Microsoft's announcement and detailed documentation still give different answers.</li>
<li><strong>Picture this:</strong> A compliance team checks the available setting and current documentation before committing to a retention period.</li>
<li><strong>My take:</strong> Keep memory separate from chat retention in your assessment and seek clarification where needed.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-memory-retention-claim.webp" alt="Microsoft's example shows the Microsoft Copilot memory location switched on. A callout says Memory location." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's security announcement illustrates a memory location in a retention policy. The screenshot does not resolve the conflicting Learn guidance or prove availability in your tenant. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096">Source: Microsoft</a>.</em></p>

📖 [Microsoft: security and governance update](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096) · [Microsoft Learn: Copilot memory retention](https://learn.microsoft.com/en-us/copilot/manage/copilot-personalization-memory#manage-copilot-memory-retention) · [Microsoft 365 roadmap: memory retention](https://www.microsoft.com/en-us/microsoft-365/roadmap?filters=&searchterms=569612)

### 8. Bring Trello cards and Zendesk tickets into search

*For: Microsoft 365 administrators · check connector availability and source permissions*

Microsoft's December release notes describe connectors for **Trello** and **Zendesk Ticket**. These can index Trello cards and Zendesk tickets so people can find that content through Microsoft 365 Copilot and search. This Zendesk Ticket connector is distinct from the Zendesk Help Center connector I covered in April.

There is an important difference in Microsoft's setup guidance: Trello's documented default makes indexed content visible to **everyone**, while Zendesk Ticket's default is **only people with access to the source**. Both offer a more restricted access option. Check and test access settings and identity mapping before rolling either connector out.

The Trello setup guide lists a Trello Enterprise plan and developer account as prerequisites. Zendesk Ticket requires an appropriately configured service account and OAuth client. The release-note date alone does not establish when either connector first became available.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> People can find relevant project cards or support tickets without searching each tool separately, but only if access is configured appropriately.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Copilot connectors can bring indexed Trello and Zendesk content into Microsoft 365 search.</li>
<li><strong>Picture this:</strong> An administrator tests a limited rollout with two users who have different access to the source data.</li>
<li><strong>My take:</strong> Review the Trello default particularly carefully; don't assume all connector defaults match.</li>
</ul>

<!-- IMAGE PENDING: official Trello or Zendesk Ticket connector setup showing the relevant access settings. -->

📖 [Microsoft 365 Copilot release notes: connectors](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: deploy Trello](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/trello-connector) · [Microsoft Learn: deploy Zendesk Ticket](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/zendesk-ticket-deployment)

### 9. Permission updates can reach connector content sooner

*For: Copilot connector administrators · behaviour depends on the connector and its configuration*

Microsoft's December notes describe support for processing permission updates between full crawls. The notes specifically describe more frequent updates for the **ServiceNow Knowledge sync connector**, with timing of around two to three hours depending on crawl frequency and the number of access-control changes.

For changes such as group membership, the connector's detailed setup guidance adds an important condition: incremental identity sync requires the **Advanced** flow, ServiceNow auditing and the configured `user_changes` resource. Check the setup and test the timing in your environment.

That is different from the parallel content and identity crawling I covered in September. It is also not a promise that every connector updates permissions at the same speed. For example, Microsoft's Salesforce CRM connector guidance says updates to groups governing access sync during full crawls only.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A shorter delay can reduce the time between a source-system access change and that change being reflected in indexed content.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Supported connectors can process some access changes without waiting for the next full crawl.</li>
<li><strong>Picture this:</strong> An administrator changes who can access a ServiceNow knowledge item and checks when that change reaches the connector.</li>
<li><strong>My take:</strong> Check the documentation and test the actual connector before relying on a particular delay, especially when removing access.</li>
</ul>

<!-- IMAGE PENDING: exact official ServiceNow Knowledge permission-sync interface or explanation. -->

📖 [Microsoft 365 Copilot release notes: permission synchronization](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: ServiceNow Knowledge crawl settings](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment) · [Microsoft Learn: incremental identity sync setup](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#set-up-rest-api-for-incremental-identity-sync) · [Microsoft Learn: Salesforce CRM connector permissions](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/salesforce-crm-overview)

### 10. Edit more settings on existing ServiceNow connections

*For: Microsoft 365 administrators · ServiceNow connector settings*

Microsoft's December release notes describe two changes to existing connections. Administrators can edit the **URL property** for ServiceNow connectors and define default URLs without creating a new connection. For the **ServiceNow Tickets** connector, they can also edit role-based permissions for selected tables used for ingestion.

These are more specific than the earlier ServiceNow permission and query-editing changes covered in previous issues. Review the selected tables and test results with affected users; editing a setting is not proof that every user's access is configured correctly.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> An administrator can adjust these settings without rebuilding the existing connection just to make the change.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> More ServiceNow connector settings can be changed in place.</li>
<li><strong>Picture this:</strong> An administrator reviews role-based access on a selected ticket table and then validates the resulting search access.</li>
<li><strong>My take:</strong> Treat a permissions change as something to verify, not simply save.</li>
</ul>

<!-- IMAGE PENDING: official ServiceNow connector URL or Tickets role-permission edit experience. -->

📖 [Microsoft 365 Copilot release notes: ServiceNow connector settings](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: ServiceNow Tickets setup](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-tickets-deployment)
### 11. Cowork becomes available in GCC

*For: Eligible US Government Community Cloud organisations · usage-based billing and spending policy*

Microsoft announced **Copilot Cowork in GCC** on 18 November. The announcement says Cowork uses OpenAI models hosted in Azure Government for GCC and does not use Anthropic models there.

An eligible Microsoft 365 Copilot licence, billing setup and a spending policy that includes Cowork are required. Microsoft said GCC High would follow; that announcement does not establish a completed GCC High rollout.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Government-cloud customers can assess Cowork using the requirements for their own environment.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Cowork has reached GCC, with its own hosting and billing conditions.</li>
<li><strong>Picture this:</strong> A GCC administrator checks licensing, access and a spending policy before a pilot.</li>
<li><strong>My take:</strong> Check each government cloud separately rather than assuming one announcement covers them all.</li>
</ul>

<!-- IMAGE PENDING: official Cowork GCC availability or configuration example. -->

📖 [Microsoft: Cowork in GCC](https://techcommunity.microsoft.com/blog/publicsectorblog/copilot-cowork-is-now-generally-available-in-gcc-delegate-multi-step-work-inside/4574184)

### 12. Salesforce CRM connector supports custom fields

*For: Salesforce CRM connector administrators · check field selection and access settings*

Microsoft's December release notes highlight support for **custom fields** in the Salesforce CRM connector. Administrators can select Salesforce custom fields and supported standard fields beyond the default schema. This indexed connector is different from the Salesforce in Copilot preview plugin covered later in this issue.

There is an important access distinction: Microsoft says fields restricted by Salesforce field-level security are excluded by default. If an administrator chooses to index them, the connector does **not** enforce that field-level security when showing results. Review the field selection and access configuration before enabling that option.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Search can include business-specific CRM information, but a broader field selection needs careful access review.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Administrators can add relevant Salesforce fields to the connector's indexed data.</li>
<li><strong>Picture this:</strong> A CRM administrator checks whether a custom case field should be searchable and who can see it.</li>
<li><strong>My take:</strong> Don't confuse Salesforce record access with field-level security; check both settings before indexing sensitive fields.</li>
</ul>

<!-- IMAGE PENDING: Salesforce CRM connector custom-field selection and field-level-security controls. -->

📖 [Microsoft 365 Copilot release notes: Salesforce custom fields](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: Salesforce CRM connector capabilities and limitations](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/salesforce-crm-overview#salesforce-crm-connector-capabilities-and-limitations)



## Copilot, Cowork and Microsoft 365 apps

<br />

### 13. Copilot is available without a Microsoft 365 subscription

*For: Organisations evaluating Copilot plans · available from 1 December according to Microsoft*

Microsoft says organisations can now purchase Copilot without a Microsoft 365 subscription. Its announcement describes access to Chat and Office capabilities in Copilot, as well as Cowork, Code and Autopilot, subject to the relevant plan and availability.

That does not make the two arrangements identical. Microsoft says a Microsoft 365 licence adds Work IQ and Copilot within the full suite of Microsoft 365 apps. Check the exact plan, prerequisites and usage billing before comparing offers.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> More organisations can consider Copilot, but the surrounding work context and app entitlements still matter.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> A Microsoft 365 subscription is no longer the only purchase path for Copilot.</li>
<li><strong>Picture this:</strong> A business using another productivity suite can compare the Copilot offer with what its staff need.</li>
<li><strong>My take:</strong> Start with the work and data people need, then check the plan details rather than assuming every capability is identical.</li>
</ul>

<!-- IMAGE PENDING: official comparison of the Copilot purchase options. -->

📖 [Microsoft: expanding the availability of Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/expanding-the-availability-of-copilot/4578077)

### 14. Copilot Home moves beyond Frontier

*For: Microsoft Copilot app users · generally available according to Microsoft's Ignite announcement*

In October I described **Home** as a Frontier experience bringing Chat and Cowork together. At Ignite on 17 November, Microsoft announced that Home and Office in the Copilot app had reached general availability.

Home provides a starting point for asking questions and handing off larger tasks. Office in Copilot lets people create and edit Word, Excel and PowerPoint files inside the Copilot app. Availability and the capabilities someone can use still depend on their licence and organisation.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The shared starting point I previously described as early access has moved to a broader release stage.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Home and Office in Copilot are no longer described by Microsoft as Frontier-only.</li>
<li><strong>Picture this:</strong> A team could draft a brief in Copilot and continue editing the Office file with colleagues.</li>
<li><strong>My take:</strong> Explain the difference between the starting screen, the Office file and usage-billed work so people know what they are opening.</li>
</ul>

<!-- IMAGE PENDING: official Home example reflecting the current experience. -->

📖 [Microsoft: Copilot at Ignite](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/) · [Microsoft: Office at Ignite](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/office-at-ignite-2026-from-apps-to-agentic-system-of-work/4572226)

### 15. Copilot Code is rolling out beyond Frontier

*For: Eligible Microsoft 365 Copilot users and administrators · staged rollout · spending policy required*

In October I introduced **Copilot Code** for creating apps and other software from a description. Microsoft's roadmap now marks it as rolling out. An archived Message Center notice says the general-availability rollout begins in mid-December for Standard Release and mid-January for Deferred Release.

The same notice tells administrators to review execution location, sandbox and Work IQ settings. Local plugins have a separate policy, and local Work IQ access needs additional administrator consent. Availability is gradual, not an assurance that every eligible user has it today.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> More people can start building, while IT needs to understand where work runs and which data it can reach.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Code is moving beyond its earlier Frontier stage in phases.</li>
<li><strong>Picture this:</strong> A team could build a simple tracker, then review its data access and sharing before colleagues use it.</li>
<li><strong>My take:</strong> Check the spending policy and local versus cloud settings before extending access.</li>
</ul>

<!-- IMAGE PENDING: official Code experience or its administrator controls. -->

📖 [Microsoft roadmap: Copilot Code](https://www.microsoft.com/microsoft-365/roadmap?id=571887) · [Message Center archive: Code rollout, MC1587361](https://mc.merill.net/message/MC1587361)

### 16. The plugin registry reaches more apps

*For: Word, Excel, Teams, SharePoint, Copilot and Cowork · generally available; PowerPoint rollout in progress*

In [October](/blog/microsoft-365-copilot-october-2026-updates/), I covered the plugin registry as it was rolling out. Microsoft now says the shared registry is generally available in Word, Excel, Teams, SharePoint, Copilot and Cowork. The PowerPoint rollout has started, with completion targeted for the end of December.

A plugin can bring together reusable instructions, called **skills**, and tools such as connectors. The idea is that an approved plugin can be available in supported experiences without rebuilding the same setup for each app. What someone can actually use still depends on the plugin, administrative controls and their permissions.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The same approved tools can follow work across more of the places where people create and review it.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Microsoft has expanded the shared plugin registry across more Copilot experiences.</li>
<li><strong>Picture this:</strong> A finance team could start with a workbook, then continue its work in another supported experience using an approved plugin.</li>
<li><strong>My take:</strong> Check the plugin's own permissions and availability before promising the same workflow everywhere, especially while PowerPoint is still rolling out.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-plugins-cross-apps.webp" alt="Microsoft illustration of the Copilot logo above Excel, PowerPoint and Word icons." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's illustration of Copilot across apps; it is not a screenshot of the plugin registry. PowerPoint was still rolling out when Microsoft published it. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/your-plugins-available-across-all-apps/4582076">Source: Microsoft</a>.</em></p>

📖 [Microsoft: plugins across apps](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/your-plugins-available-across-all-apps/4582076)

### 17. Workspaces can suggest where to pick up work

*For: Copilot Workspaces · Frontier first · worldwide rollout planned*

Last month I covered Notebooks becoming shared Workspaces. Microsoft's November roundup describes a further step: Copilot can suggest relevant Workspaces and surface recent changes, unresolved items and actions that need attention.

The roundup also describes Work IQ retaining useful Workspace context, such as preferences and recurring instructions, across sessions. It says these updates rolled out to Frontier in November and were planned for worldwide rollout in December. The corresponding roadmap entries still say **in development**, so a planned date is not confirmation that your tenant has received either update. The roadmap lists suggestions for desktop, mobile and web; its separate memory entry lists desktop and web.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A team returning to ongoing work could find the right space and see what needs attention without reconstructing the whole history.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Workspaces can help people find their work and carry useful context between sessions.</li>
<li><strong>Picture this:</strong> A project team returns to a shared workspace and reviews the unresolved items before its next meeting.</li>
<li><strong>My take:</strong> Check the available memory and access controls before using a shared workspace for sensitive material.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-workspace-next-step.webp" alt="Microsoft's Workspace example shows a What's next card suggesting a session lineup be finalised, with related documents and a Finalize button. A callout says Suggested next step." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example of a suggested next step inside a Workspace, cropped and annotated. It does not show Workspace discovery or memory settings. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395">Source: Microsoft</a>.</em></p>

📖 [Microsoft's November roundup: Workspaces](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395) · [Roadmap: Workspace updates](https://www.microsoft.com/microsoft-365/roadmap?id=579889) · [Roadmap: Workspace memory](https://www.microsoft.com/microsoft-365/roadmap?id=580869)

### 18. Cowork Auto can split complex work across models

*For: Copilot Cowork · Frontier rollout described in November · model settings and usage-based billing apply*

Microsoft's November roundup says **Auto** can split a complex request among parallel subagents, using a model suited to each part and combining their results. It also says Auto can adjust reasoning effort to the task. This builds on the model choices discussed earlier; it is not a guarantee that every task uses every model.

The same roundup describes proactive task recommendations based on work signals such as email, meetings and Teams chats. Unlike the task catalog I covered last month, these suggestions draw on the person's work context rather than presenting a general starting task. Microsoft says the Auto updates and recommendations rolled out to Frontier in November; access and settings depend on your organisation.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Cowork can suggest a starting point and divide a complex request into smaller pieces, while you remain responsible for reviewing the result.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Auto may use several subagents for a complex task, and Cowork can suggest work to delegate.</li>
<li><strong>Picture this:</strong> A team member asks for a comparison, then checks the sources and conclusions before sharing it.</li>
<li><strong>My take:</strong> Review enabled models and billing first; parallel work is not a substitute for checking the output.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-cowork-auto-tasks.webp" alt="Microsoft's Cowork example lists four background tasks with different model labels and durations. A callout says Background tasks." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's Cowork Auto example, cropped and annotated. It shows background tasks with different model labels, not the task recommendations or a guarantee of which models your request will use. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395">Source: Microsoft</a>.</em></p>

📖 [Microsoft's November roundup: Cowork](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395) · [Microsoft Learn: Cowork models](https://learn.microsoft.com/en-us/copilot/cowork/cowork-models)

### 19. Teams Interpreter adds turn-by-turn interpretation

*For: Eligible Teams meeting organisers · usage-based billing and spending policy*

Microsoft's November roundup describes **consecutive interpretation**: the Interpreter agent waits for a speaker to finish, then plays interpreted audio to the meeting participants. Microsoft says it rolled out in November.

The roadmap lists May 2026 for general availability, while an updated Microsoft notice says worldwide rollout was scheduled to begin in November and finish in early December. Those dates do not agree, so check the current status for your organisation.

This is different from the existing simultaneous mode, which provides a personal listening experience. Consecutive interpretation is billed through Copilot Credits to the eligible organiser after a spending policy is configured.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Everyone can follow a shared turn-by-turn conversation rather than each person relying on a separate audio stream.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Interpretation follows each speaker's turn.</li>
<li><strong>Picture this:</strong> A bilingual meeting can pause after each contribution while the interpretation plays.</li>
<li><strong>My take:</strong> Check the supported languages, meeting setup and costs before depending on it for an important discussion.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-teams-consecutive.webp" alt="Microsoft's Teams example shows Consecutive interpretation selected with two language selectors. A callout says After each speaker." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's April preview example, cropped and annotated. It shows the interpretation mode, not the current rollout in your organisation. <a href="https://techcommunity.microsoft.com/blog/microsoft365insiderblog/converse-naturally-across-languages-with-consecutive-interpretation/4514327">Source: Microsoft</a>.</em></p>

📖 [Microsoft's November roundup: Teams Interpreter](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395#community-4576395-Teams) · [Microsoft roadmap: consecutive interpretation](https://www.microsoft.com/microsoft-365/roadmap?id=557180) · [Message Center archive: rollout timing](https://mc.merill.net/message/MC1239927)

### 20. Teams adds intelligent call delegation

*For: Eligible Teams users · public preview described by Microsoft · rollout status differs across sources*

Microsoft describes **intelligent call delegation** as assistance for incoming Teams calls: it can answer, gather context and help you decide whether to join. It can also use Microsoft Bookings to arrange a follow-up.

This is separate from the Teams Phone Agent hand-off to a custom voice agent covered in this issue.

Microsoft first announced the Frontier preview in April. Its November roundup calls this a public preview, while the linked roadmap record says **rolling out** and lists a November general-availability date. Those descriptions do not establish which experience is available in your organisation.

Microsoft Support, checked after this issue's research cut-off on 17 December, describes Frontier access with a Microsoft Copilot licence and English Teams app language. It lists Windows, Mac and web as supported, and says iOS and Android are not supported; the roadmap, however, lists both mobile platforms. Support also describes Frontier limits of four minutes per call and 15,000 minutes per tenant each month, subject to change. Turning the feature on replaces the user's existing call-routing settings, so check the current requirements and call flow before enabling it.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A caller can provide context while the recipient is deciding how to respond.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Teams can help handle an incoming call and arrange a follow-up.</li>
<li><strong>Picture this:</strong> Someone in a meeting reviews the caller's context and decides whether to join or follow up later.</li>
<li><strong>My take:</strong> Check availability, calling requirements and your organisation's policies before relying on it.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-call-delegation-insights.webp" alt="Microsoft's Teams example shows intelligent call delegation active, with cards for follow-ups, screened calls and a missed call. A callout says Delegation active." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's April Frontier example, cropped and annotated; example names are blurred. It illustrates the experience, not current availability or supported platforms. <a href="https://techcommunity.microsoft.com/blog/microsoftteamsblog/focus-on-the-teams-phone-calls-that-matter-most-with-intelligent-call-delegation/4512533">Source: Microsoft</a>.</em></p>

📖 [Microsoft's April Frontier announcement](https://techcommunity.microsoft.com/blog/microsoftteamsblog/focus-on-the-teams-phone-calls-that-matter-most-with-intelligent-call-delegation/4512533) · [Microsoft's November roundup: Teams](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395) · [Microsoft roadmap: intelligent call delegation](https://www.microsoft.com/microsoft-365/roadmap?id=565216) · [Microsoft Support: requirements and setup](https://support.microsoft.com/en-us/teams/copilot/use-copilot-call-delegation-in-microsoft-teams)

### 21. Planner status reports reach basic plans

*For: Shared Planner basic plans · Microsoft 365 Copilot licence required to generate reports*

Microsoft's December release notes say the Project Manager agent can now generate status reports for **basic plans**. People can review, adjust and share a report covering progress, milestones and upcoming tasks.

I covered the agent's basic-plan chat and status reports separately in earlier issues. This update brings the status-report experience to the basic-plan audience; the release-note window does not tell us when every tenant received it.

Microsoft Support, checked after this issue's research cut-off, says generating a report requires Planner Agent to be enabled, a Microsoft 365 Copilot licence, a plan shared with a Microsoft 365 Group and at least 10 tasks. People without that licence can view and edit reports but cannot generate them. The guidance also says reports are not supported for “named orgs”, without defining that term.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A team using a basic plan can start with a report drawn from its plan instead of assembling the update from scratch.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Generate and review a plan status report in a basic plan.</li>
<li><strong>Picture this:</strong> A project lead checks a draft against the latest tasks before sharing it with the team.</li>
<li><strong>My take:</strong> Check the plan data and the report's conclusions; a polished summary is not a substitute for an accurate plan.</li>
</ul>

<!-- IMAGE PENDING: Planner basic-plan status report and its plan context. -->

📖 [Microsoft 365 Copilot release notes: status reports for basic plans](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Support: Planner report requirements](https://support.microsoft.com/en-us/planner/copilot/generate-automatic-status-reports-with-planner-agent)

### 22. Catch up on Outlook email by voice

*For: Outlook for Android and iOS · version 5.2645.0 or later · eligibility and rollout apply*

The December release notes describe a **Voice catch-up** experience in Outlook mobile. You can ask Copilot to summarise unread email and use voice to flag, pin, archive, delete or mark messages as read, or draft a reply. You can interrupt to ask questions.

Microsoft Support specifies Outlook mobile version **5.2645.0 or later**. The December release-note mention does not by itself establish when every customer received the feature.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A short inbox review can be conversational when navigating the screen is inconvenient.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Listen to an inbox catch-up and ask for supported actions by voice.</li>
<li><strong>Picture this:</strong> Someone between meetings could hear what is new and flag a message for later.</li>
<li><strong>My take:</strong> Review the message and any draft before sending, and be deliberate with destructive actions.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-outlook-voice.webp" alt="Microsoft's Outlook mobile Copilot screen shows a Voice catch-up option above the Ask Copilot field." loading="lazy" style="max-width:min(100%, 603px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example shows where to start Voice catch-up in Outlook mobile. <a href="https://support.microsoft.com/en-us/outlook/catch-up-on-your-inbox-with-copilot-voice-in-outlook">Source: Microsoft</a>.</em></p>

📖 [Microsoft Support: Voice catch-up in Outlook](https://support.microsoft.com/en-us/outlook/catch-up-on-your-inbox-with-copilot-voice-in-outlook) · [December release notes: Outlook mobile voice](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026)

### 23. Windows Capture has a new rollout status

*For: Eligible OneNote for Windows users and administrators · roadmap says rolling out · availability guidance differs*

Last month I shared a planned rollout date for **Capture on Windows**. Microsoft's roadmap now marks the feature as **rolling out**, with December listed for general availability. That is a status update, not confirmation that every organisation has it.

Microsoft's Support article still says Capture for offline and third-party meetings on Windows is available only to Office Insiders Beta customers. The archived Message Center notice gives an earlier rollout plan, so I would check the current notice and availability in your own tenant.

Microsoft says Notebooks requires a Microsoft Copilot licence and an active SharePoint or OneDrive licence. Capture is limited to commercial work or school accounts; on Windows, the documented entry point is OneNote.

The sources also differ on audio retention: Support says audio is deleted after transcription; the archived notice says captured audio is stored in the notebook. I cannot resolve that difference from these public sources. Obtain participants' consent and check your organisation's recording and retention policies before using it.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The roadmap has moved on from a planned date, but the availability and retention details still need checking before a team relies on Capture.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Windows Capture is marked as rolling out, while Microsoft's other public guidance has not caught up consistently.</li>
<li><strong>Picture this:</strong> A project team could check whether the feature is available and agree on consent and retention rules before recording a discussion.</li>
<li><strong>My take:</strong> Treat the roadmap as a signal to investigate, not proof of access or a promise about what audio is retained.</li>
</ul>

<p><img src="/images/blog/copilot-november-2026/official-onenote-windows-capture.webp" alt="Microsoft's OneNote system-tray menu shows New Capture, highlighted with a red callout saying Start a new capture." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's Windows Capture example, reused from the November recap with my callout. It illustrates the menu, not current availability or a test in my tenant. <a href="https://support.microsoft.com/en-us/microsoft-365-copilot/capture-conversations-copilot-notebooks">Source: Microsoft</a>.</em></p>

📖 [Microsoft roadmap: Windows Capture](https://www.microsoft.com/microsoft-365/roadmap?id=566322) · [Microsoft Support: availability and audio processing](https://support.microsoft.com/en-us/microsoft-365-copilot/capture-conversations-copilot-notebooks) · [Message Center archive: MC1405506](https://mc.merill.net/message/MC1405506)

### 24. Share Researcher reports in more formats

*For: Researcher in Microsoft 365 Copilot · web · availability and licence requirements apply*

Microsoft's December release notes say Researcher reports can be exported to **PowerPoint, PDF, an infographic or an Audio Overview**. Word and Pages were already available; their export experience is being updated.

The timing is unclear. Microsoft's December release notes describe these as new formats in the 2–15 December release window, while its roadmap marks them launched with an April 2026 availability date. An archived Message Center notice instead gives late December 2027 as the expected rollout completion. Those dates do not align, so I would check the current notice and what is available in your tenant.

The format changes how a report is presented, not whether its sources or conclusions are correct. Review the report and the output before sharing either.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The same research can have a starting point for a briefing, a document, a visual or a listen.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Choose a different format for a Researcher report without rebuilding it from scratch.</li>
<li><strong>Picture this:</strong> A project lead could prepare a PDF for review and an audio overview for a colleague to listen to later.</li>
<li><strong>My take:</strong> Check the original references and the converted output; a tidy format is not a fact check.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-researcher-formats.webp" alt="Microsoft's Researcher example shows Convert to options for Word, PowerPoint, PDF, Infographic and Audio Overview, inside a red outline." loading="lazy" style="max-width:min(100%, 710px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's export options, cropped from its Message Center illustration; the red outline is in the original. <a href="https://mwpro.co.uk/blog/2026/01/30/microsoft-365-copilot-researcher-agent-output-formats-mc1224569/">Source: Microsoft notice archived by Modern Workspace Pro</a>.</em></p>

📖 [Microsoft 365 Copilot release notes: Researcher output formats](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft roadmap: Researcher output formats](https://www.microsoft.com/microsoft-365/roadmap?id=546246) · [Archived Message Center notice: MC1224569](https://mwpro.co.uk/blog/2026/01/30/microsoft-365-copilot-researcher-agent-output-formats-mc1224569/)

### 25. Add a search result to a Workspace

*For: Copilot Workspaces in the Microsoft 365 Copilot app · web*

Microsoft's December notes describe adding a search result directly as a **Workspace reference**. From the result's menu, choose **Add to**, then **Workspaces**, and select the destination.

Earlier I covered adding a Quick Access item to a Notebook. This is the related search-result action as Notebooks become Workspaces.

The related Notebook search-result action predates December: Microsoft's roadmap gives it an April 2026 availability date. The December notes describe the action for Workspaces, but do not establish precisely when the Workspace version first became available.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A useful source can join the right collection while you are already looking for it.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Save a search result as a reference in the Workspace for that work.</li>
<li><strong>Picture this:</strong> A team member finds a relevant project document and adds it to the project Workspace.</li>
<li><strong>My take:</strong> Check the destination and who can access the underlying source; adding a reference is not the same as granting access.</li>
</ul>

<!-- IMAGE PENDING: official search-result Add to Workspaces menu. -->

📖 [Microsoft 365 Copilot release notes: add search results to Workspaces](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft roadmap: search results as Notebook references](https://www.microsoft.com/microsoft-365/roadmap?id=510100)

### 26. Word on mobile gets more help with edits and comments

*For: Copilot in Word on iOS and Android · availability and licence requirements apply*

Microsoft's December notes say Copilot in **Word for iOS** can handle more complex edits and work with comments: reading, adding, replying to, editing, deleting and resolving them. That goes beyond simply applying a document change requested in a comment, which I covered in August.

The notes also describe a task-oriented Word for Android experience for drafting, reasoning over existing text and refining it. Android editing had already reached the Office apps in September, so this is not the first arrival of Copilot editing on Android.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> More of the document-review loop can happen on a phone, without losing the need for a person's review.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Word's mobile Copilot can help with editing and, on iOS, managing comments.</li>
<li><strong>Picture this:</strong> A reviewer asks Copilot to summarise a comment thread and then checks a suggested reply.</li>
<li><strong>My take:</strong> Read the changes and comments before closing a review thread.</li>
</ul>

<!-- IMAGE PENDING: official Word mobile comment-management experience. -->

📖 [Microsoft 365 Copilot release notes: Word on mobile](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026)

### 27. Turn OneNote notes into Office files

*For: Copilot in OneNote · Frontier public preview · licensing and access apply*

Microsoft describes Copilot in OneNote turning notes into a Word document, Excel workbook or PowerPoint presentation. Its November roundup says the capability rolled out to Frontier in November.

This is different from Cowork reading a OneNote notebook, which I covered last month: here the starting point is Copilot in OneNote and the output is a native Office file.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Notes from the work can become a first draft in the format the next person needs.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Use notes as the starting material for an editable Office file.</li>
<li><strong>Picture this:</strong> Turn workshop notes into a draft FAQ in Word, then check it with the team.</li>
<li><strong>My take:</strong> Review the source notes and the new file before sharing either.</li>
</ul>

<!-- IMAGE PENDING: official OneNote-to-Office creation example. -->

📖 [Microsoft: Office at Ignite](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/office-at-ignite-2026-from-apps-to-agentic-system-of-work/4572226) · [Microsoft's November roundup: OneNote](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395#community-4576395-OneNote)

### 28. Cowork updates image generation and explains where it runs

*For: Cowork users and administrators · worldwide hosting depends on the OpenAI subprocessor setting*

Cowork's image generation is not new; the December change is that Microsoft says it now uses **ChatGPT Images 2.6**. Microsoft has also clarified where image requests are hosted.

For worldwide customers, if the organisation allows OpenAI as a subprocessor, the image service is operated by OpenAI. If it does not, Microsoft says image generation uses Microsoft-hosted Azure OpenAI. Neither option currently provides in-country image processing in Japan. Government customers have different hosting guidance.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The model name and the organisation's processing settings answer different questions.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Cowork uses an updated image model, with hosting determined by the organisation's setting.</li>
<li><strong>Picture this:</strong> A team could create a draft illustration for a presentation, then check it before reuse.</li>
<li><strong>My take:</strong> Review generated visuals for accuracy and check the relevant data-processing commitments before using sensitive prompts.</li>
</ul>

<p><img src="/images/blog/copilot-august-2026/june-27-cowork-visual-creation-annotated.webp" alt="An earlier Microsoft Cowork example shows a red box around a request for a product mockup, followed by an image of brightly coloured fabric." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's earlier Cowork image-generation example, reused from the August recap with my red box. It illustrates the workflow, not the new model or hosting setting. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-365-copilot--june-2026/4529572">Source: Microsoft</a>.</em></p>

📖 [Cowork December release notes](https://learn.microsoft.com/en-us/copilot/cowork/whats-new) · [Microsoft Learn: image-generation hosting](https://learn.microsoft.com/en-us/copilot/cowork/responsible-ai/cowork-responsible-ai-faq#how-does-cowork-generate-images)

### 29. Accounting for Cowork moves beyond Frontier

*For: Accounting teams using Cowork · generally available according to Microsoft Learn · commercial Copilot licence and Cowork access*

Last month I covered accounting skills in Excel. The related **Accounting for Cowork** plugin has now moved from Frontier to general availability, according to Microsoft's December Cowork release notes, and has added skills. Microsoft's archived rollout notice says worldwide rollout began in November and was expected to finish in late December.

It can help prepare work such as reconciliations, draft journal entries and financial statements from the material available to the user. The accounting professional still needs to check calculations, assumptions and sources, and follow the organisation's review and approval process. A role-based skill is not a substitute for professional judgment.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Cowork can help prepare a reviewable accounting work product across materials, not just answer a question about one workbook.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Accounting for Cowork has moved beyond its Frontier stage.</li>
<li><strong>Picture this:</strong> An accountant could prepare a reconciliation from a ledger and supporting statement, then investigate the proposed exceptions.</li>
<li><strong>My take:</strong> Keep the source records and the human review together. Do not treat a generated entry as an approved posting.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-accounting-catalog-annotated.webp" alt="Microsoft's Accounting for Cowork plugin catalog page lists sample skills including financial statements. A callout reading Example skills points to that row." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's public plugin catalog, captured on 17 December after this issue's research cut-off, with my callout added. The catalog is not a test of the plugin. <a href="https://www.microsoft.com/en-us/copilot/features/plugins/plugin/P_280dbf54-bcb5-2747-ea84-354455124ba0">Source: Microsoft</a>.</em></p>

📖 [Cowork release notes: December](https://learn.microsoft.com/en-us/copilot/cowork/whats-new) · [Microsoft Learn: Accounting for Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-available-plugins#accounting-for-cowork) · [Message Center archive: accounting rollout, MC1536053](https://mstracker.changepilot.cloud/message-center/MC1536053)

### 30. Educators can provide a Copilot starter prompt

*For: Educators and eligible students · standard assignments · licence and age requirements apply*

Educators can add an optional **starter prompt** to Student AI Guidelines for an assignment in Teams or a supported learning management system. When an eligible student opens Copilot from the assignment, the prompt is ready in the chat. Microsoft's roadmap lists the feature as launched with November availability; the December release note is not its original launch date.

Microsoft's Teams guidance says this is for standard assignments where AI assistance is allowed. Students must be at least 13, have a Microsoft 365 Education A1, A3 or A5 licence, and have Copilot Chat enabled; additional age-gating controls apply to learners aged 13–17. Assignment instructions and resources are **not automatically added** to a Copilot conversation, so the educator should include the context the student needs.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A teacher can give students a clearer starting point without assuming Copilot already has the assignment context.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> An assignment can open Copilot with a teacher-written prompt ready to use.</li>
<li><strong>Picture this:</strong> A teacher offers a brainstorming prompt while asking students to check and write their own final work.</li>
<li><strong>My take:</strong> Make the allowed use of AI clear and check student eligibility before relying on the link.</li>
</ul>

<!-- IMAGE PENDING: educator-defined Copilot starter prompt in assignment guidelines. -->

📖 [Microsoft 365 Copilot release notes: assignment starter prompt](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Support: Student AI Guidelines](https://support.microsoft.com/en-us/education/assignments/set-ai-guidelines-assignment-microsoft-teams) · [Microsoft roadmap: assignment starter prompt](https://www.microsoft.com/microsoft-365/roadmap?id=577173)



## Copilot Studio and Power Platform

<br />

### 31. Building apps in Copilot Studio reaches general availability

*For: Copilot Studio makers · generally available according to Microsoft's November Studio notes · usage-based billing applies*

In October I covered creating an app alongside agents and workflows in preview. Microsoft's later Studio notes now list **app creation as generally available**.

Describe the business need, refine the app in conversation, then preview, publish and share it. The app follows its environment's data and sharing policies, and people still need access to the underlying data. Building, previewing, testing and using apps can consume **Copilot Credits**.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A small business process can become a shared app without starting with a blank code editor.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Describe an app, test what Studio creates and share it when it is ready.</li>
<li><strong>Picture this:</strong> A team could prototype a simple request tracker, check its data connections and then share it with a pilot group.</li>
<li><strong>My take:</strong> Test permissions and expected credit use as well as the screens before inviting a wider audience.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-studio-apps.webp" alt="Microsoft's Copilot Studio example shows an event registration app, preview and code controls, and a Publish button, with numbered red highlights." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's app-authoring example, cropped to the app and its controls; the numbered highlights are Microsoft's. <a href="https://learn.microsoft.com/en-us/microsoft-copilot-studio/apps-experience/apps-overview">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: Copilot Studio release history](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new) · [Microsoft Learn: apps overview and billing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/apps-experience/apps-overview)

### 32. Managed Runtime reaches general availability

*For: Makers, developers and administrators · GA rollout; additional capabilities remain preview*

In October I covered **Copilot Managed Runtime** in public preview. Microsoft announced general availability at Ignite and says it is beginning to roll out to tenants. It provides Microsoft-managed hosting for supported published apps, with identity, access and app-management controls.

The same announcement describes separate previews, including Fabric integration for app data. Do not treat those preview additions as generally available simply because the runtime itself has reached GA.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> An app needs somewhere to run and an owner after it has been built.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> The managed hosting option has moved beyond preview, while rollout continues.</li>
<li><strong>Picture this:</strong> A team can publish a reviewed internal tracker and manage who can access it.</li>
<li><strong>My take:</strong> Review the app's connections, owners and lifecycle as well as the hosting platform.</li>
</ul>

<!-- IMAGE PENDING: official Managed Runtime hosting or app-management example. -->

📖 [Microsoft: Managed Runtime GA and preview features](https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/copilot-managed-runtime-is-now-generally-available-with-additional-new-preview-f/4571846)

### 33. Customer Conversation harness reaches general availability

*For: Copilot Studio makers building customer-facing voice and chat agents · generally available · usage-based billing*

In November I introduced the **Customer Conversation harness** as a preview. Microsoft now says it is generally available. A harness is the underlying way an agent works through a conversation and uses its tools.

This one is designed for customer conversations over voice and chat. A primary agent can work with specialist sub-agents and route unresolved questions to a person. Microsoft says building, testing and running these agents can consume Copilot Credits.

There is a useful channel distinction: speech channels do not support end-user sign-in, so knowledge sources that require the end user's credentials work only in chat conversations.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A previously previewed option for customer conversations has moved to general availability, but its channels and costs still need planning.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Teams can build an agent for customer voice or chat conversations using this now generally available harness.</li>
<li><strong>Picture this:</strong> A customer asks about an order, and a specialist agent handles the question or routes it to a person when needed.</li>
<li><strong>My take:</strong> I would test the escalation and the knowledge permissions for each channel before directing customers to it.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-customer-conversation.webp" alt="Microsoft's Contoso Telecom customer-service agent canvas shows a primary agent linked to specialist sub-agents; a close-up lists skills, human transfer and 10 sub-agents." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's customer-conversation example shows the main agent and its specialist agents. The close-up is part of the original illustration. <a href="https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/">Source: Microsoft</a>.</em></p>

📖 [Microsoft's Copilot Studio roundup](https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/) · [Microsoft Learn: Customer Conversation harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/overview-customer-conversation)

### 34. Agent memory is rolling out to general availability

*For: Agents powered by the Microsoft Copilot harness · GA rolling out; preview may remain in some regions · Copilot Credits may apply*

An agent can remember selected useful context, such as someone's preferences, corrections or progress on ongoing work, for later conversations. Microsoft says this memory is rolling out to general availability, although it might still be in preview in some regions.

For an agent using **personal memory**, Microsoft says memories are kept separately for each user. That is different from an agent with its own account: those agents use **shared memory**, even in one-to-one conversations. Microsoft says shared memory has no privacy boundary between users and cannot be opted out of during that preview. Its guidance warns that a shared file or chat may be summarised in a response to someone who cannot access the original, regardless of its sensitivity label.

Memory can be wrong or out of date. Approval is still needed for actions that require it.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> An agent may need less repeated context, but the memory boundary depends on how that agent is set up.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Supported agents can carry selected context forward, with a different memory model for agents that have their own account.</li>
<li><strong>Picture this:</strong> An agent helping with supplier comparisons could remember that a user prefers the results in a table.</li>
<li><strong>My take:</strong> Check the agent's identity and memory settings before sharing sensitive context. Do not assume the personal-memory boundary applies to an agent account.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-agent-memory.webp" alt="Microsoft's agent configuration panel shows the Memory toggle enabled and outlined in red." loading="lazy" style="max-width:min(100%, 404px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's agent configuration example; the red outline is in the original. This screen does not show the separate shared-memory behaviour of agents with their own account. <a href="https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-manage-privacy">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: memory in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-overview) · [Microsoft Learn: agent-account shared memory](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-account#memory)

### 35. Check what changed in a Studio agent

*For: Copilot Agent Kit users · setup and supported app version required*

**Agent Change Tracker** is part of the Copilot Agent Kit. After you start tracking an agent, it can show supported saved changes, who made them and when. For supported components, you can compare values or inspect the component definition.

It is not a complete historical audit. Changes made **before tracking starts** are not reconstructed, some properties are not tracked, and Microsoft says history is retained for **30 days**. Tracking agents in other environments requires both setup in those environments and an app version that supports selecting them.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A change timeline can help a team investigate a saved configuration change, within the tracker's stated limits.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> The kit can show supported agent changes after you set up tracking.</li>
<li><strong>Picture this:</strong> A maker notices an agent's answers have changed and reviews whether its instructions were edited recently.</li>
<li><strong>My take:</strong> I would treat the tracker as a helpful investigation view, not a substitute for your organisation's full audit and retention requirements.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-agent-tracker.webp" alt="Microsoft's Agent Change Tracker example shows a tracked agent and change-history cards for instructions, an icon and a model; names and avatars are masked." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's change-history example, with names and avatars masked. Tracking and retention limits still apply. <a href="https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/kit-agent-change-tracker">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: Agent Change Tracker](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/kit-agent-change-tracker)

### 36. Computer use reaches the Microsoft Copilot harness in preview

*For: Copilot Studio makers · Microsoft Copilot harness · preview, regional rollout and admin controls*

Computer use lets a supported agent work with a website through a Microsoft-hosted **cloud browser**: it can read a page, select controls and enter information. This preview is for agents using the Microsoft Copilot harness. It is separate from computer use on the standard harness, which Microsoft describes as generally available.

The agent needs a supported model, and an administrator must enable computer use and allow the relevant websites. Microsoft says this preview is not intended for production use and recommends confirmation for consequential actions. Ambiguous instructions or unexpected page content can lead to unintended actions. Screenshots are taken after actions and stored for up to 28 days; page titles, URLs and actions are kept in conversation history.

For this preview, Microsoft says the cloud browser can use **public HTTPS websites without sign-in**. It cannot reach private networks or desktop apps, sign in, or upload files. That is a different set of capabilities from Cowork using your local Edge session.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A browser can reach a website that has no suitable connector, but a working browser is not the same as a safe, tested workflow.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> A supported Studio agent can use a cloud browser to interact with allowed websites during the preview.</li>
<li><strong>Picture this:</strong> An agent could look up a public reference on a site and return the relevant details for someone to review.</li>
<li><strong>My take:</strong> Start with approved, low-risk sites and test what the agent actually does. Check what is captured before using real data.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-computer-use-setting.webp" alt="The Computer use row in Microsoft's agent settings says the agent can interact with websites using a cloud browser; the setting is Off." loading="lazy" style="max-width:min(100%, 404px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's agent configuration panel, cropped to the Computer use row; the example shows it off, not a running browser. <a href="https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-manage-privacy">Source image: Microsoft's memory settings example</a>; the computer-use guidance is linked below.</em></p>

📖 [Microsoft Learn: computer use on the Microsoft Copilot harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/computer-use-overview)

### 37. An agent can work as a step in a workflow

*For: Copilot Studio workflow makers · usage-based billing · check environment availability*

Microsoft's December notes describe an **agent node** that can reason over information, use tools and return a response as a workflow step. You can choose an existing published agent or create one inside the node with its own instructions, tools and knowledge.

I covered this as a planned capability in September. Microsoft's roadmap, checked after this issue's research cut-off, now marks the agent node **launched** and lists September 2026 for general availability. That does not confirm access in every environment. This is different from the Copilot node for Chat and Cowork covered in October.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A repeatable workflow can hand a judgement-dependent step to an agent and use its response later.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Put an agent inside a workflow step, or call a published agent.</li>
<li><strong>Picture this:</strong> A workflow asks an agent to classify an incoming request before routing it for review.</li>
<li><strong>My take:</strong> Test the tools, connection permissions, output and credit use before relying on an automated decision.</li>
</ul>

<!-- IMAGE PENDING: agent node with an existing or inline agent selected. -->

📖 [Microsoft 365 Copilot release notes: agent node](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: add an agent node](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/agent-node-workflow) · [Microsoft roadmap: agent node](https://www.microsoft.com/microsoft-365/roadmap?id=562222)

### 38. Give a workflow agent success criteria

*For: Inline agents in Copilot Studio workflows · preview · early-release environments · Copilot Credits may apply*

You can describe the outcome you want an inline workflow agent to achieve and review the result after it runs. For example, a criterion might ask whether a draft reply includes an order number and a delivery date.

Microsoft evaluates criteria against the agent's run record. A result can be passed, failed or **not measurable** when there is not enough evidence. The evaluation is AI-generated and can be wrong, so check the run record.

These are checks **after the run**. A workflow can complete even if a criterion fails; success criteria do not replace workflow conditions or approval steps.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Completing a workflow and meeting the outcome you wanted are not always the same thing.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Define an observable outcome and review whether the agent's recorded work appears to meet it.</li>
<li><strong>Picture this:</strong> A team checks whether each drafted reply contains the information its process requires, then investigates runs that do not.</li>
<li><strong>My take:</strong> Keep each criterion specific and retain the actual approval step for decisions that need one.</li>
</ul>

<!-- IMAGE PENDING: exact official workflow success-criteria interface. -->

📖 [Microsoft Learn: success criteria for workflow agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/agent-success-criteria)

### 39. Task agents can help a Studio agent with focused work

*For: Agents using the Microsoft Copilot harness · early-release environments · Copilot Credits may apply*

A **task agent** is a helper that a parent agent can use for a specific piece of work, such as a separate research question or a focused review. It returns its findings to the parent, which continues the task. The maker can guide this behaviour through the agent's instructions or a skill; there is no need to publish a separate connected agent for every assignment.

Microsoft says task agents are available only in early-release environments. They use the parent's tools and shared workspace under the same permissions, so parallel helpers can affect the same files. Delegation can increase total usage, so compare the benefit with the extra credit consumption.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A larger job can be divided into bounded pieces without making a separate agent product for each piece.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> A parent agent can ask a helper to carry out a clearly scoped part of its work.</li>
<li><strong>Picture this:</strong> An agent preparing a briefing could assign separate research questions and combine the returned findings.</li>
<li><strong>My take:</strong> Give each task a clear scope and check the returned evidence. More helpers do not automatically mean a better answer or lower cost.</li>
</ul>

<!-- IMAGE PENDING: official task-agent trace or configuration. -->

📖 [Microsoft Learn: task agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/task-agents-overview)

### 40. Use MCP tools in Copilot Studio workflows

*For: Copilot Studio workflow makers · access and availability depend on the configured tool*

Microsoft's December release notes say workflows can use **MCP-compliant tools** to connect systems, knowledge sources or custom actions. This is about a workflow using a tool; it is not the same thing as connecting a developer client to the Copilot Studio MCP server.

The capability predates December: Microsoft's roadmap marks it launched with a June 2026 availability date.

A shared integration can reduce repeated setup, but it does not remove the need to review the tool's permissions, inputs and outputs.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A workflow can use a supported external capability without each step needing a separate bespoke integration.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> A workflow can call a compatible tool as part of its work.</li>
<li><strong>Picture this:</strong> A team could check a business system for information before the next step in a workflow.</li>
<li><strong>My take:</strong> Start with a narrowly scoped test and check what the connection is allowed to do.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-workflow-add-tools.webp" alt="Microsoft's workflow agent settings show Microsoft IQ, Tools and Knowledge. An Add tools callout points to the plus beside Tools." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's agent-node example, cropped and annotated to show where tools are added. It does not show a configured MCP server. <a href="https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/agent-node-workflow">Source: Microsoft Learn</a>.</em></p>

📖 [Microsoft 365 Copilot release notes: MCP tools in workflows](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft roadmap: MCP tools in agent workflows](https://www.microsoft.com/microsoft-365/roadmap?id=562221)

### 41. MCP apps bring interactive tools into agent conversations

*For: Agents using the Microsoft Copilot harness · preview · supported hosts and configured MCP server required*

Microsoft's December Studio roundup describes **MCP apps** in preview. A configured MCP server can provide an interactive interface for a tool, so a person can explore information in a conversation rather than only reading a text response.

The server must provide an appropriate UI resource: connecting a server alone does not create an app. Microsoft lists support in Microsoft Copilot and Copilot Studio preview chat, **not Teams or web chat**. The app runs in a sandbox, and its tool calls remain subject to the configured connection and access checks.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The useful moment may be letting a person explore a result, not just receiving a paragraph about it.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> A supported agent conversation can display an interactive view supplied by an MCP tool.</li>
<li><strong>Picture this:</strong> A project manager could explore a milestone dashboard while discussing a project with an agent.</li>
<li><strong>My take:</strong> Test the actual host, connection and actions before promising the same experience in every channel.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-mcp-app-demo.webp" alt="A frame from Microsoft's MCP app demonstration shows a launch schedule with a calendar and coloured milestones." loading="lazy" style="max-width:min(100%, 520px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>A cropped still from Microsoft's MCP app demonstration; the interactive calendar itself is shown here as an image. <a href="https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/">Source: Microsoft</a>.</em></p>

📖 [Microsoft: December Copilot Studio updates](https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/) · [Microsoft Learn: supported MCP app hosts](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/mcp-apps)

### 42. A command line for Copilot Studio agents

*For: Developers working with Copilot Studio agents · `msagent` CLI preview*

Microsoft introduced the **`msagent` command-line interface** in preview for creating, testing and deploying Copilot Studio agents from a terminal. Agent source can be kept in a repository and reviewed using familiar development practices.

This is different from the Copilot Studio MCP server I covered last month, which lets compatible tools connect to Studio. Both still depend on the appropriate environment, account and permissions.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A team can bring agent work closer to the source-control and review process it already uses.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Developers get a terminal tool for working with Copilot Studio agents.</li>
<li><strong>Picture this:</strong> A developer could test a change locally, review it with a colleague and deploy to the intended environment.</li>
<li><strong>My take:</strong> Keep development and production targets clear, and review changes before deployment.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-msagent-cli.webp" alt="Microsoft's illustration connects Copilot Studio, a terminal and IDE, and GitHub with a shared agent source repository." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's conceptual illustration of makers, developers and reviewers working with one agent source. <a href="https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/">Source: Microsoft</a>.</em></p>

📖 [Microsoft: December Copilot Studio updates](https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/) · [Microsoft Learn: msagent command reference](https://learn.microsoft.com/en-us/copilot/managed-runtime/developer/agents/cli/command-reference)

### 43. Teams Phone Agent can hand off to a custom voice agent

*For: Teams Phone and Copilot Studio administrators · integration generally available · licensing, region and harness requirements apply*

Microsoft's Studio notes now list the integration between **Teams Phone Agent** and supported Copilot Studio voice agents as generally available. A call can be handed to a custom agent for a specialised task, such as an order-status enquiry.

Microsoft documents separate setup for the standard and Customer Conversation harnesses. For the standard harness, the channel supports **basic voice agents**, not real-time voice agents. Teams Phone and Copilot Studio licensing and supported-region requirements still apply.

The standard-harness instructions also require **No authentication** and classic orchestration. Treat the agent as reachable by callers and design its information access and actions accordingly; do not assume the caller has signed in.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The front door for a call can pass a suitable request to a more specialised experience.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Connect the phone agent to a supported custom voice agent for a particular workflow.</li>
<li><strong>Picture this:</strong> A caller asking about an order could be directed to an agent configured for that process.</li>
<li><strong>My take:</strong> Test the hand-off and the path to a person before callers depend on it.</li>
</ul>

<!-- IMAGE PENDING: exact official Teams Phone Agent hand-off configuration with confirmed reuse rights. -->

📖 [Microsoft Learn: Studio release history](https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new) · [Microsoft Learn: Teams Phone Agent and the standard harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/voice-teams-phone-agent) · [Microsoft Learn: Customer Conversation setup](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/voice-teams-phone-agent-customer-conversation)

### 44. An authoring agent helps build Power Apps canvas apps

*For: Power Apps makers · preview in the United States · English only · GitHub account and admin enablement required*

Microsoft describes an authoring agent inside canvas studio that proposes a plan from a maker's description. After the maker approves it, the agent builds or edits a regular canvas app, including screens and formulas.

The preview uses a connected GitHub account, and GitHub bills that account for usage. Microsoft says the agent cannot save, publish or share the app for the maker. Review the plan and the finished app before using it.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A maker can start building within the existing canvas-app studio while retaining the decision to approve and publish.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Describe a canvas app, review the plan and let the agent help build it.</li>
<li><strong>Picture this:</strong> A maker asks for a small event tracker, then tests its screens and formulas.</li>
<li><strong>My take:</strong> Check the regional, account and billing requirements before planning a pilot.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-canvas-authoring-approval.webp" alt="Microsoft's canvas authoring example asks for plan approval, with options to continue or suggest changes. A callout says Review the plan." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example asks the maker to review a proposed action before continuing. <a href="https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/canvas-authoring-agent">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: canvas authoring agent](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/canvas-authoring-agent)



## SharePoint and connected work

<br />

### 45. SharePoint tools in Work IQ enter public preview

*For: Developers and administrators using Work IQ · public preview · Copilot Credits*

In October I mentioned SharePoint tools for Work IQ as coming. Microsoft announced their **public preview on 3 November**, with more than 60 operations for tasks involving lists, libraries, files, search and other SharePoint work.

The tools use the signed-in person's delegated permissions. Microsoft describes separate **WorkIQ.Read** and **WorkIQ.Act** permissions; an administrator also enables the service, consents to the app and controls allowed actions. Microsoft says usage is billed through Copilot Credits.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A supported agent can use purpose-built SharePoint operations rather than only answering questions about content.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Agents can use a preview set of SharePoint tools through Work IQ.</li>
<li><strong>Picture this:</strong> An agent could help build a list view after the organisation enables the necessary actions.</li>
<li><strong>My take:</strong> Start with read-only access where possible, and test any write action and its cost before wider use.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-sharepoint-workiq.png" alt="Microsoft's diagram connects Copilot agents and your agents through Work IQ MCP endpoints to SharePoint AI capabilities labelled Understand and Act." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's conceptual overview of the Work IQ connection to SharePoint; it is not a screenshot of a configured agent. <a href="https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917">Source: Microsoft</a>.</em></p>

📖 [Microsoft: introducing SharePoint tools in Work IQ](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917)

### 46. Save a live dashboard as a list view

*For: Copilot in SharePoint · list and library owners · Microsoft 365 Copilot licence for the creator*

Microsoft says you can create an interactive HTML dashboard or report from a SharePoint list or library and save it as a view. The view stays connected to the list, so its figures can change as the underlying items change.

Different views can show the same information in different ways. Microsoft says the person building the view needs a Microsoft 365 Copilot licence; people who can open the list can use the view.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A dashboard can sit beside the data it describes instead of becoming another file to find and update.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Turn a list into a saved, interactive view that stays connected to its data.</li>
<li><strong>Picture this:</strong> A project team could show overdue tasks in one view and the full schedule in another, using the same list.</li>
<li><strong>My take:</strong> Check the numbers and the list's permissions before relying on a generated dashboard. A useful view starts with useful source data.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-sharepoint-list-view.webp" alt="Microsoft's Aurora Launch Tracker example shows a selected Milestone Status view and a live dashboard with counts for work items, completed items, at-risk items and milestones." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>A cropped frame from <a href="https://medius.microsoft.com/Embed/video-nc/9279d2fb-b116-40ed-8083-b831779a12e9">Microsoft's live list-view demo</a>, showing an example dashboard saved as a view.</em></p>

📖 [Microsoft's December SharePoint roundup: HTML list views](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

### 47. Use interactive forms for SharePoint processes

*For: Copilot in SharePoint · Microsoft 365 Copilot licence · access to the relevant list or library*

Microsoft describes interactive forms that can use information from a list or library. A person can review or adjust the information in the form before submitting it; the described process can then write results back to the list or help produce a document.

Microsoft says the form can be saved as a skill or a button on the list for reuse, though a separate published tenant test reported that a list button could not hold the form. Check which option works in your environment. What an individual can access or change still depends on their permissions, and a generated form needs testing before a team relies on it.

Separately, Microsoft says Copilot in SharePoint can ask a clarifying question when a request is ambiguous before it continues. That is a chance to check the missing detail, not a guarantee that every change will be correct.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A guided form can make a repeatable task easier to review than a long free-form request.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Use a form to review information and provide the choices needed for a SharePoint task.</li>
<li><strong>Picture this:</strong> A team lead could review pending leave requests in a form before saving decisions back to a list.</li>
<li><strong>My take:</strong> Test the write-back and the approval process with sample data. A form does not replace the people responsible for the decision.</li>
</ul>

<!-- IMAGE PENDING: official interactive SharePoint form and its list context. -->

📖 [Microsoft's December SharePoint roundup: interactive forms and clarifying questions](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424) · [Independent tenant test: interactive forms as skills](https://mstechtalk.com/copilot-interactive-form-sharepoint-list/)

### 48. SharePoint personal skills appear in the December release notes

*For: Copilot in SharePoint users · availability and site access apply*

In September I covered personal SharePoint skills as a preview with a planned December rollout. Microsoft's December release notes now list personal skills in the 2–15 December update window. That is a useful follow-up, not proof that the rollout has finished in every tenant.

Microsoft's current guide says a personal skill is stored in its owner's OneDrive and can be used across supported SharePoint sites. A site skill belongs to a specific site. Neither gives the person running it access they do not already have.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A repeatable personal workflow can travel with its owner rather than being recreated on every site.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Save a personal SharePoint skill in OneDrive and reuse it where you have access.</li>
<li><strong>Picture this:</strong> A reviewer uses the same checklist on documents in two sites they can already open.</li>
<li><strong>My take:</strong> Check the skill instructions and existing site permissions before relying on its output.</li>
</ul>

<!-- IMAGE PENDING: personal skill creation or use in SharePoint. -->

📖 [Microsoft 365 Copilot release notes: personal skills](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: SharePoint skills](https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-skills)

### 49. Generate documents from a SharePoint template

*For: SharePoint document libraries · Word templates · Microsoft 365 Copilot licence and Edit permission for form creators*

Structured document generation lets a content manager turn a Word template into a form. When someone submits it, SharePoint creates a new document with the submitted values in the mapped fields.

The creator can review suggested fields, set required values and configure conditional sections. Microsoft notes that conditional sections do not automatically re-evaluate after an edited field changes in Word for the web: submit the form again or use Word for Windows as described in its guidance.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A team can start from an agreed template rather than asking everyone to find and edit their own copy.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Fill in a form to create a document from a prepared Word template.</li>
<li><strong>Picture this:</strong> A team could create a standard agreement with fields for the organisation name and effective date.</li>
<li><strong>My take:</strong> Review the template and the finished document. Consistent formatting does not guarantee that the information or legal wording is right.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-document-form.webp" alt="Microsoft's SharePoint Forms menu shows File upload Form and Document Generation Form, which creates documents from a Word file." loading="lazy" style="max-width:min(100%, 510px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's Forms menu, cropped to the two form options. <a href="https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-structured-document-generation">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: structured document generation](https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-structured-document-generation) · [Microsoft's December SharePoint roundup](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

### 50. Create or convert a PDF in SharePoint chat

*For: Copilot in SharePoint · Microsoft 365 Copilot licence · rollout and access apply*

Microsoft says you can ask Copilot in SharePoint to create a PDF from supplied content, or convert an Office document to PDF in the conversation. These add to the PDF split, merge and review capabilities Microsoft described earlier.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> The final sharing format can be part of the same conversation as the work that produced the document.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Ask for a new PDF or a PDF copy of an Office document.</li>
<li><strong>Picture this:</strong> A project manager could convert a reviewed Word report to PDF before sending it to the team.</li>
<li><strong>My take:</strong> Open the resulting PDF and check its layout and contents before sharing it.</li>
</ul>

<!-- IMAGE PENDING: exact official SharePoint PDF creation or conversion example. -->

📖 [Microsoft's December SharePoint roundup: PDF creation and conversion](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

### 51. SharePoint reports can use richer visual components

*For: Copilot in SharePoint · Microsoft 365 Copilot licence · available libraries and permissions apply*

Microsoft says the HTML pages, reports and dashboards Copilot builds can use a curated set of libraries hosted by SharePoint. These include tools for charts, diagrams, maps and interactive visualisations.

That is different from the earlier ability to create and publish HTML pages: the follow-up here is the broader set of visual components those pages can use. Microsoft says the libraries run in the SharePoint sandbox without loading outside code.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A report can help someone explore a set of figures instead of presenting only a static paragraph.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Ask for a chart, diagram or interactive visual when it helps explain your SharePoint content.</li>
<li><strong>Picture this:</strong> A team could turn a purchasing policy into a flowchart showing the steps for different approval levels.</li>
<li><strong>My take:</strong> Treat a generated chart as a draft: check the calculations, labels and source data before sharing it.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-sharepoint-rich-report.webp" alt="Microsoft's SharePoint HTML preview shows part of a contract approval flowchart, alongside a prompt asking for a Mermaid diagram of the approval process." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>A cropped frame from <a href="https://medius.microsoft.com/Embed/video-nc/4e64e217-66d7-41f6-b1c0-76f8a68286ef">Microsoft's interactive-report demo</a>, showing an HTML preview of an approval flowchart.</em></p>

📖 [Microsoft's December SharePoint roundup: richer interactive reports](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424) · [Microsoft Support: create and publish HTML pages](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)

### 52. A closer look at where agents use SharePoint content

*For: SharePoint or AI administrators · preview in Microsoft's detailed guidance · Agent 365 or Microsoft 365 E7 licence*

At Ignite I noted Microsoft's plan for an agent access heatmap. Microsoft now describes a **preview** heatmap under **Agent governance** in the SharePoint admin center. It brings together a report of agent activity across SharePoint sites, OneDrive accounts and Teams-connected sites.

The view can group activity by business group or site sensitivity when those features are configured. It is a snapshot for a chosen period, not a live feed, and does not replace an audit investigation. The older Agent access insights report remains separately available.

There is a status wrinkle: a similarly named roadmap item is marked launched, while the detailed documentation for the Agent governance heatmap calls it preview. I would check the exact experience and licence in your tenant rather than assume both reports have the same release status.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> An agent inventory tells you which agents exist; a content-first view helps you see where they are active.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Explore a report of which content agent platforms have accessed.</li>
<li><strong>Picture this:</strong> An administrator could investigate an unexpectedly busy site with its owner before deciding whether any restrictions are needed.</li>
<li><strong>My take:</strong> Use the heatmap to find questions, then use the appropriate audit tools to investigate them.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-agent-governance-heatmap.webp" alt="Microsoft's example agent access heatmap groups resource counts by agent platform and department, with darker blue cells representing more resources." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example heatmap groups resource access by agent platform and department. <a href="https://learn.microsoft.com/en-us/sharepoint/agent-governance-generate-agent-access-report">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: agent access heatmap](https://learn.microsoft.com/en-us/sharepoint/agent-access-heatmap-overview) · [Microsoft roadmap: Agent Access Insights](https://www.microsoft.com/microsoft-365/roadmap?id=565027)



## Sales and customer context

<br />

### 53. Sales Agent can use Dataverse business skills

*For: Sales Agent and Dynamics 365 administrators · launched according to Microsoft's roadmap · licensing, environment settings and permissions apply*

Business skills are instructions that describe how an organisation wants a particular kind of work done. Microsoft's roadmap now marks **Dataverse business skills in Sales Agent** as launched, with December listed for general availability.

An administrator can enable the required Dataverse and Work IQ features, and a skill author can create instructions for work such as pipeline reviews or account briefs. Sales Agent must be connected to the appropriate Dynamics 365 organisation. Microsoft says this particular capability is **not supported on mobile**.

Users need the appropriate Microsoft 365 Copilot and Dynamics 365 Sales licences, as well as at least the Basic User role in the environment. Other environment and administrator prerequisites apply.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A team's own process can guide the agent, instead of asking every seller to describe it from scratch.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Sales Agent can discover and use business skills stored in an appropriately configured Dataverse environment.</li>
<li><strong>Picture this:</strong> A sales team could create a skill describing the information it wants considered in an account brief.</li>
<li><strong>My take:</strong> Test a small read-only skill first and check both the connected environment and permissions before relying on its output.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-sales-workiq-detail.webp" alt="Microsoft's example shows the Turn on Business Applications in Work IQ checkbox selected." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Detail 1: Microsoft's example selects “Turn on Business Applications in Work IQ.” <a href="https://learn.microsoft.com/en-us/microsoft-sales-copilot/business-skills-dataverse">Source: Microsoft</a>.</em></p>
<p><img src="/images/blog/copilot-december-2026/official-sales-mcp-detail.webp" alt="Microsoft's example shows the Allow MCP clients to interact with Dataverse MCP server GA version checkbox selected inside an existing red outline." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Detail 2: Microsoft's example selects “Allow MCP clients to interact with Dataverse MCP server (GA version).” The red outline is Microsoft's. These are separate crops, not proof of a completed skill. <a href="https://learn.microsoft.com/en-us/microsoft-sales-copilot/business-skills-dataverse">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: enable business skills for Sales Agent](https://learn.microsoft.com/en-us/microsoft-sales-copilot/business-skills-dataverse) · [Microsoft roadmap: Dataverse business skills in Sales Agent](https://www.microsoft.com/microsoft-365/roadmap?id=571394)

### 54. Salesforce in Copilot enters public preview

*For: Organisations using Salesforce and Microsoft Copilot · public preview · permissions and access apply*

At Ignite, Microsoft and Salesforce announced **Salesforce in Copilot**, a preview plugin with more than 38 prebuilt sales skills. It brings Salesforce customer context together with relevant Microsoft 365 work, such as emails, meetings and documents.

Microsoft says Salesforce continues to govern access and supported business actions. Its announcement says supported CRM writeback actions require explicit user confirmation. This is separate from the Dataverse business skills in Sales Agent covered earlier in this issue.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A seller can bring customer records and the surrounding conversations into the same workflow.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> A preview plugin connects supported Salesforce work with Copilot.</li>
<li><strong>Picture this:</strong> A seller prepares a deal review using accessible opportunity information and meeting context.</li>
<li><strong>My take:</strong> Review the sources, the suggested action and the existing permissions before confirming an update.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-salesforce-beta.webp" alt="Microsoft's Connectors gallery example highlights a Salesforce Beta card with an Add button." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's setup example, cropped to the Salesforce Beta connector. The red outline is Microsoft's; the image does not show a connection or a completed sales task. <a href="https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/salesforce-admin-published-federated-connector">Source: Microsoft Learn</a>.</em></p>

📖 [Microsoft: Salesforce in Copilot announcement](https://news.microsoft.com/source/2026/11/17/microsoft-and-salesforce-announce-copilotforce-bringing-trusted-customer-context-and-action-into-microsoft-ai-experiences/)

### 55. Sales skills reach PowerPoint and Cowork

*For: Eligible sales teams using PowerPoint or Cowork · plugin and connected-source requirements apply*

Microsoft's Ignite announcement describes sales skills for preparing pitches, proposals and reviews using relevant customer and business context. Its November roundup says the skills rolled out in November; the Ignite post describes the sales solution as Frontier public.

The roundup also says PowerPoint's source picker can use emails, meetings, Teams chats and people as well as files. The sources and skills someone can use depend on access and configuration.

Microsoft's December notes also describe the Dynamics 365 Sales plugin in Cowork bringing customer, opportunity and pipeline context into sales tasks. Microsoft's setup guide says that plugin requires Sales Enterprise or Premium and Copilot access, an enabled Dataverse MCP server and the relevant admin settings; CRM-agnostic sales skills are a separate option. Check installation and access rather than assuming it is enabled for everyone.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A seller can start with an appropriate workflow and supporting material instead of a blank slide.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Sales skills help prepare presentations and related sales work.</li>
<li><strong>Picture this:</strong> A seller prepares a customer review from approved source material and checks the resulting slides.</li>
<li><strong>My take:</strong> Verify claims and keep internal account preparation separate from customer-facing material.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-powerpoint-source-picker.webp" alt="Microsoft's source-picker example shows tabs for people, files, meetings, emails, chats and channels, with Channels selected. A callout says Channel sources." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's PowerPoint source-picker example, cropped and annotated. It shows source selection, not the sales skills themselves. <a href="https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395">Source: Microsoft</a>.</em></p>

📖 [Microsoft: Office at Ignite](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/office-at-ignite-2026-from-apps-to-agentic-system-of-work/4572226) · [Microsoft Support: sales skills](https://support.microsoft.com/en-us/powerpoint/copilot/use-sales-skills-in-powerpoint-and-cowork) · [Microsoft's November roundup: PowerPoint](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395) · [Microsoft Learn: sales skills in Cowork](https://learn.microsoft.com/en-us/dynamics365/sales/use-copilot-cowork-sales-skills)

### 56. Opportunity Research highlights deal changes and next steps

*For: Eligible Dynamics 365 Sales users and Sales agent chat users · separate licence and CRM requirements apply*

Microsoft's December notes describe a redesigned **Opportunity Research** experience with a deal overview, prioritised risks, supporting evidence and suggested actions. The notes also describe asking Sales agent questions about opportunity research and requesting more detail when needed.

For Sales agent chat, Microsoft describes two access routes: Microsoft 365 Copilot access plus Dynamics 365 Sales or Salesforce, with CRM and Microsoft Graph data; or Dynamics 365 Sales Enterprise or Premium without Microsoft 365 Copilot, with CRM data only. The agent must be installed and connected to the CRM. Check the separate requirements for Opportunity Research.

A separate Microsoft release-plan page, now archived, describes a **what changed** summary and timeline since the last research, with a July 2026 availability date. That is an older capability included here for context, not a new December launch. Check current availability and the sources behind each insight.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A seller can look for the changes and evidence that matter before deciding what to do next.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Review a deal's research and ask follow-up questions about the opportunity.</li>
<li><strong>Picture this:</strong> A seller checks a newly flagged risk against the underlying CRM record before a customer call.</li>
<li><strong>My take:</strong> Treat suggested next steps as a starting point, not a substitute for account judgement.</li>
</ul>

<!-- IMAGE PENDING: opportunity research showing evidence, risks or changes. -->

📖 [Microsoft 365 Copilot release notes: Opportunity Research](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [December release notes: chat about opportunity insights](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-01-2026) · [Microsoft Learn: Sales agent chat](https://learn.microsoft.com/en-us/microsoft-sales-copilot/use-sales-chat) · [Microsoft's archived release plan: changes since the last research](https://learn.microsoft.com/en-us/previous-versions/dynamics365/release-plan/2026wave1/sales/dynamics365-sales/stay-track-at-every-deal-stage-delta-first-guidance-sales-close-agent)

### 57. Review sales record suggestions from conversations

*For: Eligible Dynamics 365 Sales users and administrators · configuration, permissions and usage-based capacity apply*

Microsoft's December release notes highlight **Data Enrichment** for customer records. Depending on the sources an administrator enables, the agent can use CRM notes, Outlook emails and Teams meeting information to suggest changes or associate relevant conversations with records.

The behaviour differs by record type. Contact suggestions cover a fixed set of fields; lead and opportunity records can receive broader field suggestions. Accounts get relevant email and meeting links, **not field suggestions**. Linking a conversation to a record does not automatically track it in CRM for other users.

An administrator can choose manual suggestions or automatic updates. In manual mode, sellers can review the source and accept or reject a suggestion; where automatic updates are enabled, they can review and undo changes. The feature consumes capacity, and email or Teams sources need the appropriate permissions and Dataverse search.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Useful details from customer conversations can be easier to bring into the sales record without treating every suggestion as fact.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Data Enrichment helps connect relevant conversations and possible record updates to the sales work they relate to.</li>
<li><strong>Picture this:</strong> A seller could review a suggested contact job-title change against the source before accepting it.</li>
<li><strong>My take:</strong> Check the update mode, connected sources and usage costs first. A suggested association is not the same as a verified CRM update.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-sales-data-enrichment.webp" alt="Microsoft's sample Data Enrichment pane shows suggested fields, a source described as an Outlook email, and accept or reject controls." loading="lazy" style="max-width:min(100%, 583px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's sample opportunity suggestions, cropped to the source and proposed fields. It illustrates the review workflow rather than a contact or account record. <a href="https://learn.microsoft.com/en-us/dynamics365/sales/use-data-enrichment-agent">Source: Microsoft</a>.</em></p>

📖 [Microsoft Learn: Data Enrichment overview and record types](https://learn.microsoft.com/en-us/dynamics365/sales/data-enrichment-agent-overview) · [Microsoft Learn: review and undo changes](https://learn.microsoft.com/en-us/dynamics365/sales/use-data-enrichment-agent) · [Microsoft Learn: setup and permissions](https://learn.microsoft.com/en-us/dynamics365/sales/data-enrichment-agent-configure)



### 58. Customer Service skills help prepare case work in Cowork

*For: Eligible Dynamics 365 Customer Service and Cowork users · permissions and configuration apply*

The Customer Service plugin I mentioned in August can bring case records and Microsoft 365 context into a Cowork task. Microsoft's December notes give more detail: the skills can help prioritise cases, prepare briefings and draft replies or escalation summaries.

Microsoft's guidance says users need the appropriate Cowork and Customer Service access, the assigned Service app and the required configuration. Representatives review proposed updates and actions; some service tool calls require approval before changes are applied. This describes an existing workflow, not a claim that the plugin first launched in December.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A case hand-off can start with the history and next steps together, while a person checks what is passed on.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Cowork can use Service skills to help organise and draft case work.</li>
<li><strong>Picture this:</strong> A representative reviews a draft escalation summary before handing a case to the next owner.</li>
<li><strong>My take:</strong> Check the chosen environment, source records and any proposed changes before approving them.</li>
</ul>

<!-- IMAGE PENDING: Dynamics 365 Customer Service skill working on a case in Cowork. -->

📖 [Microsoft 365 Copilot release notes: Customer Service in Cowork](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-01-2026) · [Microsoft Learn: Customer Service skills in Cowork](https://learn.microsoft.com/en-us/dynamics365/customer-service/use/use-copilot-cowork-service-skills)

## Reports, feedback and insights

<br />

### 59. Agent 365 Business Analytics connects spend and usage

*For: Business and IT leaders · Frontier rollout · licence and tenant eligibility apply*

Microsoft introduced **Agent 365 Business Analytics** in November to bring spend, usage and estimated value into one view. It is related to, but distinct from, the cost-management controls I covered in October.

Microsoft describes **assisted hours** as a directional estimate based on work AI helped complete. They are not measured time saved or proven financial return. At launch, analytics for Microsoft services required at least 50 Microsoft 365 Copilot licences; Microsoft planned to expand that to tenants with one or more by mid-December. Analytics for connected non-Microsoft services require Agent 365 and/or ME7 licensing. Check current availability in your tenant.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Cost and adoption are easier to discuss when the assumptions behind the value estimate are visible too.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Business Analytics brings together AI spending, usage and estimates.</li>
<li><strong>Picture this:</strong> A leader compares a pilot's consumption with the types of work people are asking Copilot to do.</li>
<li><strong>My take:</strong> Use estimates to ask better questions, not as proof of realised savings.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-business-analytics-estimate.webp" alt="Microsoft's example Research and Discovery card shows sample sessions, cost, active users, AI value and assisted hours. A callout says Estimated work." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's sample Business Analytics card, cropped and annotated. Assisted hours are an estimate, not measured time saved. <a href="https://techcommunity.microsoft.com/blog/ai-finops-blog/introducing-microsoft-agent-365-business-analytics-turn-ai-investment-into-busin/4574149">Source: Microsoft</a>.</em></p>

📖 [Microsoft: Agent 365 Business Analytics](https://techcommunity.microsoft.com/blog/ai-finops-blog/introducing-microsoft-agent-365-business-analytics-turn-ai-investment-into-busin/4574149)

### 60. Copilot reports get more detailed prompt categories

*For: Copilot Dashboard and Agent 365 Business Analytics viewers · worldwide rollout planned from mid-December*

Microsoft is replacing four broad Copilot Chat reporting categories with **13 categories and 41 subcategories**. The rollout is planned to finish by the end of December, according to a public archive of Microsoft's Message Center notice.

The breakdown applies to Copilot Chat prompts from people with a **Microsoft 365 Copilot licence**; it does not include prompts from people without that licence. The Copilot Dashboard shows users by category on its Adoption tab and prompts by category on Impact. Agent 365 Business Analytics offers additional breakdowns. Microsoft says the dashboard does not show the text of individual prompts.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> More specific categories can help an adoption team see what kinds of work people bring to Copilot.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Usage reports are moving from four broad groups to a more detailed classification.</li>
<li><strong>Picture this:</strong> An adoption lead could compare which types of task appear most often before planning training.</li>
<li><strong>My take:</strong> A prompt category is a signal about use, not proof that the work succeeded or saved a particular amount of time.</li>
</ul>

<!-- IMAGE PENDING: official enhanced prompt-category reporting example, not the older four-category dashboard. -->

📖 [Message Center archive: enhanced prompt categories, MC1560923](https://mc.merill.net/message/MC1560923) · [Microsoft roadmap: enhanced prompt categories](https://www.microsoft.com/microsoft-365/roadmap?id=581736)

### 61. Check the people data behind organisational answers

*For: Organisational Data, People and AI administrators · launched earlier; included in Microsoft's December release notes*

Microsoft's December release notes also point to the **Data Quality Report for Microsoft 365 Profile Data**. This is not a December launch: Microsoft's roadmap lists it as launched with an October availability date. It is worth catching because people and reporting relationships help Copilot understand questions such as “my team.”

The report helps administrators find gaps in attributes and manager relationships. A missing or unresolved manager can affect an entire reporting chain, not just one person. Microsoft's guidance also notes that the report does not identify which source supplied a particular value: corrections generally belong in the authoritative source.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Better answers about people start with the quality of the data those answers depend on.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Administrators can review the coverage and health of organisational profile data.</li>
<li><strong>Picture this:</strong> A team finds an unresolved manager relationship and asks the people-data owner to check the source record.</li>
<li><strong>My take:</strong> Use the report to start the right conversation, not as proof that a field is correct simply because it is populated.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-profile-data-quality.webp" alt="Microsoft's manager hierarchy health example shows a completeness bar and counts for missing managers, unresolved managers and reporting loops." loading="lazy" style="max-width:100%;border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's example of manager hierarchy health and issue categories. <a href="https://learn.microsoft.com/en-us/microsoft-365-apps/org-data-service/manage/data-quality-metrics">Source: Microsoft</a>.</em></p>

📖 [Microsoft 365 Copilot release notes: profile data quality](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: understand data quality metrics](https://learn.microsoft.com/en-us/microsoft-365-apps/org-data-service/manage/data-quality-metrics) · [Microsoft roadmap: Data Quality Report](https://www.microsoft.com/microsoft-365/roadmap?id=568937)

### 62. See how people rate Copilot responses

*For: People with access to the Microsoft Copilot Dashboard · availability and reporting thresholds apply*

Microsoft's December release notes describe a **satisfaction rate** in the Copilot Dashboard. It shows the share of positive reactions among the thumbs-up and thumbs-down reactions people have given to Copilot responses across Microsoft 365 apps.

This is earlier coverage rather than a December launch: Microsoft's roadmap marks the metric launched with a March 2026 availability date, and an earlier Message Center notice planned worldwide rollout between March and April.

The rate covers a rolling **28-day** period. Microsoft says the card needs at least **30 reactions from five distinct users** in that period; otherwise it indicates there is not enough feedback to display the rate. The dashboard also supports trends and group breakdowns where available.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Feedback on responses can give an adoption team another place to look for areas that need attention.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Of the responses people chose to rate, see what proportion received a thumbs-up.</li>
<li><strong>Picture this:</strong> An adoption lead could notice a change in the trend and ask a pilot group what is helping or getting in the way.</li>
<li><strong>My take:</strong> This measures reactions, not the satisfaction of everyone who used Copilot. Read the number alongside the amount of feedback and real conversations with users.</li>
</ul>

<p><img src="/images/blog/copilot-december-2026/official-satisfaction-rate.webp" alt="Microsoft's sample Satisfaction rate card shows 62 percent, based on 120 likes from 193 user reactions." loading="lazy" style="max-width:min(100%, 286px);border:1px solid var(--border);border-radius:var(--radius-md);margin:var(--space-4) 0;" /></p>
<p style="font-size:0.88rem;opacity:0.78;margin-top:calc(var(--space-3) * -1);"><em>Microsoft's sample satisfaction-rate card, cropped from its earlier announcement. The numbers are an illustration, not results from my organisation. <a href="https://mc.merill.net/message/MC1248394">Source: Microsoft Message Center notice, archived by Merill Fernando</a>.</em></p>

📖 [Microsoft 365 Copilot release notes: satisfaction rate](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: Copilot Dashboard metric and thresholds](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard) · [Microsoft roadmap: satisfaction rate](https://www.microsoft.com/microsoft-365/roadmap?id=496655) · [Archived Message Center notice: MC1248394](https://mc.merill.net/message/MC1248394)

### 63. Fresher Copilot metrics in custom people queries

*For: Viva Insights analysts · new day-level custom person queries and reports*

Microsoft says key Microsoft 365 Copilot metrics in **new day-level custom person queries and reports** in Viva Advanced Analysis can reflect data from two to three days before the current date. The detailed guidance excludes Copilot for Sales metrics from that freshness statement. This is a reporting delay, not a live feed.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> Analysts can examine more recent adoption trends without assuming yesterday's activity is already complete.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Supported custom reports can use more recent Copilot usage data.</li>
<li><strong>Picture this:</strong> An analyst creates a new day-level query to understand adoption after a training session, allowing time for data to arrive.</li>
<li><strong>My take:</strong> Check the reporting date and the query's scope before comparing results with another dashboard.</li>
</ul>

<!-- IMAGE PENDING: exact official Viva Advanced Analysis custom person query. -->

📖 [Microsoft 365 Copilot release notes: fresh custom person query metrics](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft Learn: person query data freshness](https://learn.microsoft.com/en-us/viva/insights/advanced/analyst/person-query)

### 64. Leaders receive Copilot Dashboard onboarding emails

*For: Leaders with access to the Copilot Dashboard · earlier release included in December notes*

Microsoft's December release notes also describe **role-targeted onboarding emails** that help leaders discover the Copilot Dashboard in Viva Insights. The roadmap lists the feature as launched with May 2026 availability; the December note does not make this a December launch.

This is different from the admin-led Copilot learning experience covered in October. Microsoft says the dashboard requires a business or enterprise Microsoft 365 or Office 365 subscription and an active Exchange Online account; individual access also depends on role and configuration. Available features and metrics depend on the number of assigned Copilot and Viva Insights licences.

<blockquote class="callout callout-tip"><p><strong>Why this matters:</strong> A relevant introduction can help a leader find the dashboard instead of having to discover it independently.</p></blockquote>

<ul class="plain-block">
<li><strong>In plain words:</strong> Leaders can receive an email introducing the Copilot Dashboard.</li>
<li><strong>Picture this:</strong> A leader follows the dashboard link and checks which insights are available to them.</li>
<li><strong>My take:</strong> Pair any adoption metric with context; an onboarding email is not evidence that people have adopted Copilot.</li>
</ul>

<!-- IMAGE PENDING: official Copilot Dashboard leader-onboarding email example. -->

📖 [Microsoft 365 Copilot release notes: leader onboarding](https://learn.microsoft.com/en-us/copilot/improve/release-notes#december-15-2026) · [Microsoft roadmap: onboarding emails for leaders](https://www.microsoft.com/microsoft-365/roadmap?id=511801) · [Microsoft Learn: Copilot Analytics access](https://learn.microsoft.com/en-us/viva/insights/copilot-analytics-introduction)
