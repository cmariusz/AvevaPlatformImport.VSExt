# Privacy Policy

**Product:** CMsoft Import for AVEVA System Platform — Visual Studio Code extension (`MariuszCzyrnek.aveva-platform-import`)
**Controller:** Mariusz Czyrnek CM-SOFT, trading as CMsoft, Kornatka 23, 32-410 Dobczyce, Poland, NIP (VAT-ID) PL 894-253-07-59 — `office@cmsoft.com.pl`
**Version:** 1.1 — 2026-12-13 (applies to extension version 1.1.0 and later)

---

## 1. Summary

| Question | Answer |
| --- | --- |
| Does the extension collect telemetry or usage analytics? | **No.** |
| Does it send your Galaxies, templates, instances, scripts, graphics or Galaxy credentials to the Licensor? | **No.** The extension itself keeps everything on your machine. |
| Can project data reach an AI provider? | **Yes, if you connect an AI Assistant** (for example GitHub Copilot or an MCP client). The assistant receives the results of the tools it calls and forwards them to its model provider — see Section 2a. |
| Does it phone home on start-up? | **Not for Free Features.** When a license is stored on the computer, the extension confirms it with the license server at every start, every two hours while it runs and once when VS Code closes (license check-in); it also contacts the server when a purchase started in the license panel has not reached the computer yet (Section 3). The license panel — which opens by itself on the first start of a new major version and, at most once a day, when a license is about to expire or has expired — loads the current plans from the license server; this request carries no personal data. |
| What leaves your machine? | Only what you submit when you start a trial, buy, activate, refresh, move or cancel a license (Section 3), the license checks described in Section 3, data forwarded by AI Assistants you connect (Section 2a), and requests the Visual Studio Code Marketplace / Open VSX make to deliver updates (Section 5). |

## 2. Data processed locally only

The extension reads and writes files inside your workspace (the import folder,
`AvevaImport/` by default, and `.aveva/`), reads and writes the objects of the
Galaxy you open through the programming interfaces of your System Platform
installation (GRAccess, GraphicAccess), reads the Galaxy Repository database
with your Windows account, reads the state of the OI servers through their DAS
agent, writes the configuration files of OI servers (keeping the previous file
as `.bak` next to it), and writes diagnostic messages to the *CMsoft Import
for AVEVA System Platform* output channel. This processing happens **entirely
on your computer** or on the Galaxy Repository node you connect to. The
Licensor has no access to it.

To connect to a Galaxy with security, the extension uses the Galaxy user name
from the settings (`avevaPlatformImport.galaxy.userName`) and the password you
enter; the password is kept in Visual Studio Code SecretStorage (the credential
store of the operating system), never in `settings.json` or in a log. A Galaxy
can contain personal data — for example user names in its security
configuration, operator names in descriptions or scripts, or contact data in
alarm texts. The extension does not import the security configuration of the
Galaxy.

The optional CLI bridge (`avevaPlatformImport.cli.enabled`, disabled by default)
starts a listener bound to `127.0.0.1` only, protected by a per-session token
stored in `.aveva/cli.json`. It is not reachable from outside your machine.

The MCP server (`avevaPlatformImport.mcp.enabled`, enabled by default — set it
to `false` to stop it) likewise binds to `127.0.0.1` only and is protected by a
per-session token stored in `.aveva/mcp.json` (in workspaces used for System
Platform work; otherwise in the extension's own storage). It is not reachable from
outside your machine. AI agents that you explicitly connect to it (for example
Copilot, Claude Code or other MCP clients) can invoke the extension's System
Platform tools through it; no data is transmitted to the Licensor.

## 2a. Data forwarded by AI Assistants you connect

When you use the extension's Language Model Tools (`aveva_*`), the `@aveva`
chat participant or the MCP server, the AI Assistant you chose calls the
extension's tools and receives their results — for example template and
instance definitions, attributes, alarm, history and I/O settings,
QuickScripts, graphics, OI server configurations, the structure of the Galaxy,
compile and deploy messages. The AI
Assistant usually sends this content, together with your prompts, to its model
provider (for example Microsoft/GitHub, Anthropic, OpenAI, Google, or a local
model you run yourself).

- This transfer is performed by the AI Assistant, under the provider's terms
  and privacy policy. The Licensor does not receive, see or store this data and
  is neither controller nor processor for it.
- You decide whether an AI Assistant may access a project. Check your
  confidentiality obligations and your customer's requirements before doing so,
  in particular for Galaxies containing personal data (for example user names in
  descriptions or scripts) or know-how of third parties.

The extension does not send automatic error reports. Diagnostic logs leave your
machine only if you attach them yourself, for example to a support e-mail or an
issue.

## 3. Data processed for trials and licenses

Free Features need no license and send nothing to the Licensor. A trial, a
purchase, the activation, refresh, move or cancellation of a license happen
only when you request them in the license panel or with a license command; the
panel asks for your consent before an order. The following data may then be
transmitted to the Licensor (its license server) or to the payment provider
acting as merchant of record.

**Activation token.** An order, a free trial, moving a license to another
computer and fetching a license bought for this computer send an encrypted
activation token. It carries the e-mail address you enter, the company and
country of the order form (when you enter them), the derived hardware
identifier and the one-way hashes of the four machine characteristics it is
made of, the operating-system version, the identifier and version of the
extension, the product, the version and time of the license terms you
accepted, a random number and the time it was made.

| Data | Purpose | Legal basis (GDPR) |
| --- | --- | --- |
| E-mail address you enter | Issuing and delivering the license key, license support | Art. 6(1)(b) — performance of a contract |
| Company name and country you enter in the order form | Identifying the licensee on the license (the company also appears in the license key), license administration and support | Art. 6(1)(b) |
| Billing data (entered at the payment provider) | Invoicing, tax obligations | Art. 6(1)(b) and 6(1)(c) |
| Derived hardware identifier (a one-way hash of machine characteristics — never the raw serial numbers) and the one-way hashes of the four characteristics it is made of | Binding each Seat of a license to the workstation it covers, preventing abuse | Art. 6(1)(b) and 6(1)(f) — legitimate interest in protecting against unlicensed use |
| Product name, extension identifier and version, operating-system version (the version of System Platform is not sent) | Issuing a compatible key, technical support | Art. 6(1)(b) |
| Version of the license terms you accepted and the time of acceptance | Proof that the license terms were accepted before the license was issued | Art. 6(1)(b) and 6(1)(f) — legitimate interest in documenting the contract |
| License status, activation and deactivation events | Seat management, revocation | Art. 6(1)(b) |
| E-mail address and hardware identifier sent when the extension fetches a license bought for this computer — *Refresh license status*, and a purchase whose license panel was closed before the payment was confirmed (checked at start-up and when the panel opens, for at most 7 days) | Delivering the purchased license to the computer it was bought for: it is handed out only to a computer holding a Seat of the license and only for an e-mail address the license belongs to; recording that the key reached the extension | Art. 6(1)(b) |
| License check-in: the license key (license identifier, e-mail address, company, hardware identifier, validity), the derived hardware identifier of the computer at that moment with the one-way hashes of its four parts, an identifier of the VS Code window (a one-way hash of the session identifier VS Code generates at random for each window — it does not identify you) and the extension version — at every start of the extension, every two hours while it runs, when VS Code closes, when you deactivate the license on this computer (the last check-in of this window, without the hardware identifier), when the license panel opens, on *Refresh license status* and once after you enter a key; the license key also when you cancel a subscription, release the license or change its number of Seats (the license server then asks Paddle to change the quantity of your subscription) | Confirming that the license is still valid (renewing its 30-day offline period), delivering renewed keys, showing the plan and renewal status, cancelling the subscription, releasing the license or changing its number of Seats at your request, removing moved or revoked licenses from the computer, detecting the use of one license on more workstations at the same time than it has Seats | Art. 6(1)(b) and 6(1)(f) — legitimate interest in protecting against unlicensed use |
| Country of the network connection of each check-in, derived on the license server from the IP address (the IP address itself is not stored) | Evidence when a license is used in several places at the same time | Art. 6(1)(f) |
| Moving a license to another computer (*I already have a license*): the activation token with the e-mail address, company and country you enter, and the confirmation code sent to the e-mail address of the license | Confirming that you own the license before it is activated on another computer | Art. 6(1)(b) |
| For a free trial (*Try for free*): the activation token with the derived hardware identifier and the e-mail address, company and country you enter | Granting one free trial per product, computer and e-mail address | Art. 6(1)(f) — legitimate interest in preventing repeated trials |

*Buy online* sends the activation token to the license server and opens its
pricing page in your browser; the address of that page carries your e-mail
address and the number the license server gave the order request, so the
payment page can be filled in and the license delivered to this computer.
*Order by e-mail* opens a message in your own e-mail program, addressed to the
Licensor, with your e-mail address, company, country, hardware identifier,
extension version and the activation token; it is transmitted only if you send
it. *Copy HWID* and **Generate Activation Token** only copy the token to the
clipboard. *Deactivate on this computer* removes the key from this computer and
sends one last check-in of it (the license key, the identifier of the VS Code
window, the extension version), which ends this window's check-ins; the Seat
stays with this computer until you release the license.

**Automated block.** If more workstations use one license at the same time than
it has Seats, the license server blocks the license automatically (Article 22
GDPR): the extension shows the license number and a button to contact us
(*Contact CMsoft*, a message in your own e-mail program). You may ask for the
decision to be reviewed by a person, to express your point of view and to
contest it; we answer within two business days.

**No project content is ever transmitted** — no templates, instances, scripts,
graphics, Galaxy names, Galaxy credentials or file contents.

## 4. Retention

- Order and invoicing data: for the period required by tax and accounting law
  (in Poland, 5 years from the end of the tax year).
- Activation and license records (e-mail, company, country, hardware
  identifier hash, license status, when the license key reached the
  extension): for the duration of the license plus 12 months, for renewal and
  dispute handling.
- Check-in records (time, hardware identifier of the computer, window
  identifier, extension version, country of the connection): 90 days; the
  evidence of a block stays with the license's activation records.
- Codes for moving a license: 30 days (only a one-way hash of the code).
- Free-trial records (hardware identifier hash, e-mail address, product, dates):
  as long as the product offers a free trial, so that each computer and e-mail
  address gets one trial.
- On your computer, a purchase started in the license panel is noted (e-mail
  address, start time) until its license arrives, for at most 7 days.
- Support correspondence: up to 24 months from the last message.

## 5. Recipients and third parties

- **Payment provider / merchant of record (Paddle.com)** — processes your
  payment and billing data as an independent controller under its own privacy
  policy; identified on the purchase page.
- **Microsoft Corporation (Visual Studio Marketplace)** and **Eclipse Foundation
  AISBL (Open VSX Registry)** — distribute the extension package and process
  download/update requests under their own privacy policies. The Licensor
  receives only aggregated, anonymous install and rating statistics from them.
- **E-mail provider** — used to deliver license keys, confirmation codes and
  support replies.

The current list of service providers that process personal data on the
Licensor's behalf (for example hosting of the license service, e-mail delivery)
is published on the product purchase page and is available on request.
Business Customers are informed by e-mail at least 30 days before a new
processor is added; if they raise a justified objection that cannot be
resolved, they may terminate the affected subscription with a pro-rata refund.

**Data processing agreement.** Where the Licensor processes personal data on
behalf of a Business Customer (for example the names and e-mail addresses of
users to whom the customer assigns Seats), it does so as a processor under
Article 28 GDPR, only for license administration. A data processing agreement
with the content required by Article 28(3) GDPR is available on request at
`office@cmsoft.com.pl`.

The Licensor does not sell personal data and does not use it for advertising or
profiling.

## 6. International transfers

Data is processed within the European Economic Area wherever possible. If a
processor operates outside the EEA, transfers are based on the European
Commission's Standard Contractual Clauses or an adequacy decision.

## 7. Your rights

You have the right to access, rectify, erase and port your data, to restrict or
object to processing, and to lodge a complaint with a supervisory authority (in
Poland: Prezes Urzędu Ochrony Danych Osobowych, ul. Stawki 2, 00-193 Warszawa).
To exercise any of these rights, write to `office@cmsoft.com.pl`.

Erasing your activation record will deactivate the corresponding license key.

On request, sent from the e-mail address registered with your license, you
receive a copy of your account and license data in a structured,
machine-readable format (JSON) within one month (Articles 15 and 20 GDPR).
Erasure does not cover data that must be retained under tax and accounting law
(Section 4).

## 8. Security

License data is stored encrypted at rest on the Licensor's side. On your
machine, the license key is stored using Visual Studio Code SecretStorage and
the Windows Data Protection API (DPAPI); it is not written to `settings.json`
and is not included in Settings Sync. The extension also keeps, in Visual
Studio Code's local extension storage (not included in Settings Sync), the
history of your acceptances of the license terms, the last renewal and
check-in status of each license and, until its license arrives, the e-mail
address of a purchase in progress; the numbers of licenses the license server
blocked are kept encrypted next to the license key until the block is lifted.

The MCP server and CLI bridge tokens in `.aveva/` are regenerated for every
session; do not commit them to version control. How to report a security
vulnerability is described in [`SECURITY.md`](SECURITY.md).

## 9. Children

The Software is a professional engineering tool and is not directed at persons
under 16 years of age.

## 10. Changes

This policy may be updated for future versions of the Software. The version and
date at the top of this document indicate the applicable revision. Material
changes will be announced in the [`CHANGELOG.md`](CHANGELOG.md).

## 11. Contact

**Mariusz Czyrnek CM-SOFT**
Kornatka 23, 32-410 Dobczyce, Poland
NIP (VAT-ID): PL 894-253-07-59
E-mail: `office@cmsoft.com.pl`
Web: <https://shop.cmsoft.com.pl>
