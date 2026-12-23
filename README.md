<p align="center"><a href="https://redactic.eu/"><img src="docs/redactic-logo.svg" alt="Redactic" height="56"></a></p>

# Redactic

[Redactic](https://redactic.eu/) is a European document redaction tool. It detects personal data in PDF, Word, Excel, images and scanned documents, and lets you either **mask it reversibly** before working with AI or **black it out permanently** before sharing. Comments, tracked changes, hidden sheets, document properties and photo location data are cleaned as well. The [features page](https://redactic.eu/features/) shows the review console at work.

- Processed in the EU, held only in encrypted memory and deleted within 120 minutes at most, never stored
- Never used to train AI models
- Reversible masking with restoration in your browser: the mapping never reaches the server
- Permanent black-out on the page, including OCR for scans, plus metadata removal
- Redaction certificate with document hashes for every operation
- DPA signed automatically on subscription

This repository holds the public overview page published at **https://egesia1.github.io/redactic-docs/** and is the place to request support for new identifier types. The product itself runs at [redactic.eu](https://redactic.eu/).

## National identifiers validated by check digit

| Country | Identifiers |
|---|---|
| France | NIR, SIREN, SIRET, numéro fiscal, RIB, TVA, passport |
| Germany | Steuer-IdNr, USt-IdNr, Sozialversicherungsnummer |
| Italy | Codice Fiscale, Partita IVA, Tessera Sanitaria |
| Spain | DNI, NIE, NSS |
| All | IBAN in any country format, payment card numbers |

Formats for the Netherlands, Switzerland, Austria, Belgium, Ireland, the United Kingdom, the United States, Canada, India, Singapore and South Africa are also recognised.

## Request an identifier type

Missing a document type or a national identifier your work depends on? [Open an issue](https://github.com/egesia1/redactic-docs/issues/new) with the country, the identifier name and a link to its official format specification. Please never paste real personal data in an issue.

## Use Redactic from an AI assistant

Redactic has a remote MCP server (`https://redactic.eu/mcp`). Setup: [AI assistants page](https://redactic.eu/ai-assistants/). Official MCP Registry: `eu.redactic/mcp`. Source: [redactic-mcp](https://github.com/redactic/redactic-mcp), npm [@redactic/mcp](https://www.npmjs.com/package/@redactic/mcp).

## Listed on

- [Redactic on Product Hunt](https://www.producthunt.com/products/redactic)
- [Redactic on GoodFirms](https://www.goodfirms.co/software/redactic)
- [Redactic on LaunchIgniter](https://launchigniter.com/product/redactic)
- [Redactic on Startup Fame](https://startupfa.me/s/redactic)
- [Redactic on The One Startup](https://theonestartup.com/item/redactic)
- [Redactic on StartupTrusted](https://startuptrusted.com/startup/redactic)
- [Redactic on SaaSGrow](https://saasgrow.app/saas/redactic/timeline)
- [Redactic on Trustiner](https://trustiner.com/product/redactic)
- [Redactic on Twelve Tools](https://twelve.tools/redactic-eu)
- [Redactic on F6S](https://www.f6s.com/software/redactic)
- [Redactic on G2](https://www.g2.com/products/redactic/reviews)
- [Redactic on Capterra](https://www.capterra.com/p/10281595/Redactic/)
- [Redactic on GetApp](https://www.getapp.com/all-software/a/redactic/)
- [Redactic on Software Advice](https://www.softwareadvice.com/product/788916-Redactic/)
- [Redactic on Trustpilot](https://www.trustpilot.com/review/redactic.eu)
- [Redactic on Startup Benchmarks](https://startupbenchmarks.com/product/redactic)
- [Redactic on Legaltech Hub](https://www.legaltechnologyhub.com/vendors/redactic-by-ks-agents/)
- [Redactic on Mapa LegalTech Polska](https://legaltechmap.pl/narzedzie/redactic)
- [Redactic in the Legal Tech Verband Deutschland Toolfinder](https://www.legaltechverband.de/toolfinder/redactic/)
- [Redactic on PromoteProject](https://www.promoteproject.com/startup/205607/redactic)
- [Redactic in the Village de la Justice LegalTech guide](https://www.village-justice.com/articles/guide-observatoire-legaltech?societe=Redactic)
- [Redactic in the LawNext Legal Technology Directory](https://directory.lawnext.com/products/redactic/)
- [Redactic on AIMAPER](https://aimaper.com/tool/redactic/)
- [Redactic in the Bizoforce business directory](https://bizoforce.com/business-directory/redactic)
- [Redactic on Web Directory Link](https://www.webdirectorylink.com/listing-detail/redactic-document-redaction-and-ai-pseudonymisation/)
- [Redactic on AICavo](https://aicavo.com/tools/redactic)
- [Redactic on Caimpare](https://caimpare.ai/tool/88139)
- [Redactic on The Org](https://theorg.com/org/redactic-1)
- [Redactic on Buyersprove](https://buyersprove.com/review/redactic.eu/)
- [Redactic on Best-AI.org](https://best-ai.org/tool/redactic)
- [Redactic on AIDiveForge](https://aidiveforge.com/listing/redactic/)
- [Redactic on Picari](https://picari.ai/directory/redactic)
- [Redactic on SaaSHub](https://www.saashub.com/redactic-eu)
- [Redactic on IndieHunt](https://indiehunt.io/project/redactic)
- [Redactic on Launch](https://trylaunch.ai/launch/redactic)
- [The personal data a Word or Excel file keeps after you delete it from the page](https://redacticnotes.wordpress.com/2026/11/11/the-personal-data-a-word-or-excel-file-keeps-after-you-delete-it-from-the-page/) (WordPress.com)
- [Why a black box drawn on a PDF does not remove the text under it](https://redactic.hashnode.dev/why-a-black-box-drawn-on-a-pdf-does-not-remove-the-text-under-it) (Hashnode)
- [Redaction checklist for outgoing documents](https://redactic-checklist.netlify.app/) (Netlify)
- [Mask or black out: choosing how to protect a document](https://telegra.ph/Mask-or-black-out-choosing-how-to-protect-a-document-11-11) (Telegraph)
- [Scanned documents are where redaction usually fails](https://www.tumblr.com/redacticeu/833007873823014912/scanned-documents-are-where-redaction-usually) (Tumblr)
- [Sharing payslips and HR files without the personal data the recipient does not need](https://redaction-notes.netlify.app/) (Netlify)
- [How label masking works before an AI task](https://north-minute-cc4.notion.site/How-label-masking-works-before-an-AI-task-415cc0aec03f80f1b3f2c64ce8546e56) (Notion)
- [Mask or black out: choosing how to protect a document](https://issuu.com/redactic/docs/mask_or_black_out_choosing_how_to_protect_a_docum) (Issuu)
- [Redacting personal data before you share a document](https://sites.google.com/connect.ks-agents.com/redactic-guide) (Google Sites)
- [Redactic on Pinterest](https://www.pinterest.com/redactic/document-redaction/)
- [Redactic on LinkedIn](https://www.linkedin.com/products/ks-agents-redactic/)
- [Redactic on Fazier](https://fazier.com/launches/redactic)
- [Redactic on AI Tech Viral](https://aitechviral.com/ai/redactic)
- [Redactic on Bio Site](https://bio.site/redactic)
- [Redactic on OMR Reviews](https://omr.com/en/reviews/product/redactic)
- [Redactic on Brandfetch](https://brandfetch.com/redactic.eu)
- [Redactic on DevHunt](https://devhunt.org/tool/redactic)
- [Redactic on PeerPush](https://peerpush.com/p/redactic)
- [Redactic on ScamAdviser](https://www.scamadviser.com/check-website/redactic.eu)
- [Redactic on launched.tools](https://launched.tools/tools/redactic)
- [@redactic/mcp on npm.io](https://npm.io/package/@redactic/mcp)
- [Redactic on Nav AI](https://nav-ai.net/ai/redactic)
- [Redactic on INITE Atlas](https://inite.ai/en/atlas/redactic.eu)
- [Redactic on MCP Marketplace](https://mcp-marketplace.io/server/eu-redactic-mcp)
- [Redactic on MCPHub](https://www.mcphub.app/registry/eu-redactic/mcp)
- [Redactic on allMCPservers](https://www.allmcpservers.com/servers/redactic-91d22477)
- [Redactic on Claude MCP](https://www.claudemcp.org/mcp/registry/eu-redactic-mcp-91d22477477b.html)
- [Redactic on SkillsRegistry](https://skillsregistry.net/skills/eu-redactic-mcp)
- [Redactic on claudecode.directory](https://claudecode.directory/mcp/eu.redactic/mcp)
- [Redactic on DataRidge](https://dataridge.org/vendors/redactic)
- [Redactic on Acid Tools](https://acidtools.com/ai/redactic)
- [Redactic on Grok Bot Directory](https://grok-bot.directory/apps/redactic)
- [Redactic on AskAIforIt](https://askaiforit.com/tools/redactic)
- [Redactic on Buyerprove](https://buyerprove.com/review/redactic.eu/)
- [Redactic on DNSai](https://dnsai.com/vendor-directory/vendor/redactic.eu/)
- [Redactic on IABOXTOOL](https://iaboxtool.es/redactic-anonimiza-documentos-y-protege-datos-sensibles-para-la-ia/)
- [Redactic on AI Drips](https://www.aidrips.com/tool/redactic)
- [Redactic on Hau AI](https://hau.xyz/products/redactic)
- [Redactic on The Legal Wire's Legal Tech Map](https://thelegalwire.ai/legal-tech-map/)
- [Redactic on the Chrome Web Store](https://chromewebstore.google.com/detail/redactic-anonymize-person/ckdbdoglimdkinddlgckfjgccjnljagl)
- [Redactic on the App Store](https://apps.apple.com/it/app/redactic/id6841485886)
- [Redactic on European Tech Map](https://europeantechmap.eu/company/redactic)
- [Redactic on meid.media](https://meid.media/ki-links/automatisierung)
- [Redactic on WebCatalog](https://webcatalog.io/en/apps/redactic)
- [Redactic on AI Agents Directory](https://aiagentsdirectory.com/agent/redactic)
- [Redactic on mcpservers.org](https://mcpservers.org/servers/redactic-eu-ai-assistants)
- [Redactic on mcptry](https://mcptry.com/servers/eu.redactic/mcp)
- [Redactic on European Purpose](https://europeanpurpose.com/tool/redactic)
- [Redactic on Steady](https://steady.page/it/redactic/about)
- [Redactic on Trustburn](https://trustburn.com/reviews/redactic-eu)
- [Redactic on Crunchbase](https://www.crunchbase.com/organization/redactic)
- [Redactic review console on Flickr](https://www.flickr.com/photos/205149577@N06/albums/72177720336999424)
- [Redactic on Facebook](https://www.facebook.com/redactic.eu)
- [Redactic on Storeboard](https://www.storeboard.com/redactic)
- [Redactic on AISO Tools](https://aisotools.com/tool/redactic)
- [Redactic on AI Jet](https://aijet.cc/item/redactic)
- [Redactic on HyperStore](https://store.hypergpt.ai/redactic)
- [Redactic on AppRater](https://apprater.net/a/redactic)
- [Redactic on LinkCentre](https://www.linkcentre.com/review/1736469/redactic-eu)
- [Redactic on Logcla](https://logcla.com/pages/redactic)
- [Redactic on Viesearch](https://viesearch.com/2agta/redactic-document-redaction-for-gdpr-and-ai)

## Further reading

- [Redaction before the prompt: how legal teams can use AI on client files](https://aijourn.com/redaction-before-the-prompt-how-legal-teams-can-use-ai-on-client-files/), guest article in The AI Journal

## Cited in

- [Platzi course "Ciberseguridad e IA en el trabajo": data and risks in Latin America](https://platzi.com/cursos/ciberseguridad-ia-trabajo/datos-riesgo-latam/), citing the Redactic shadow AI statistics
- [Hanademi: ChatGPT explained (Spanish)](https://hanademi.com/explain/chatgpt/es/), citing the Redactic shadow AI statistics

---

Redactic is a product by [KS-Agents](https://ks-agents.com/).
