# Email Setup Guide for a Custom Domain

*Working draft v0.1 — December 11, 2026*

## Purpose

A repeatable procedure for setting up a business address such as `service@example.com` so that:

- it receives mail,
- the mail it sends is not filed as spam, and
- nobody else can convincingly send mail in its name.

The guide assumes the mailbox is on **Google Workspace** (Google's paid business Gmail) and that a website may also send automatic emails through **SendGrid**. The concepts are the same for other providers; only the menu paths and record values differ.

It is written for two readers: the domain owner, and an AI agent helping the owner. Section 8 holds the rules specific to the agent.

Throughout, `example.com` stands for the domain being set up.

## 1. The two places you work in

Every step happens in one of two places. Most confusion comes from mixing them up.

| Place | What it is | What you do there |
|---|---|---|
| **DNS host** | The company that holds the domain's DNS (Domain Name System) records: the internet's public directory for the domain. Often the registrar where the domain was bought (Squarespace Domains, Namecheap, Cloudflare, GoDaddy). | Add and edit records. |
| **Sending service's console** | The admin website of each service that sends mail for the domain: `admin.google.com` for Google Workspace, `app.sendgrid.com` for SendGrid. | Generate the values to paste into DNS, then switch the feature on. |

The pattern is always the same: **the sending service generates a value, you publish it at the DNS host, then you return to the sending service to confirm.**

## 2. The four kinds of record

| Record | Full name | Purpose | Affects |
|---|---|---|---|
| **MX** | Mail exchanger | Says which servers accept mail addressed to the domain. | Receiving only |
| **SPF** | Sender Policy Framework | A list of the services allowed to send mail for the domain. | Sending |
| **DKIM** | DomainKeys Identified Mail | A public key. Each sending service signs outgoing mail with a matching private key, and receivers check the signature against the published key. | Sending |
| **DMARC** | Domain-based Message Authentication, Reporting and Conformance | An instruction to receivers: what to do with mail that claims to be from the domain but fails SPF and DKIM. | Sending, and forgery protection |

How they fit together:

- **MX is independent of the other three.** A domain can receive mail with no SPF, DKIM or DMARC at all.
- **SPF and DKIM are checks. DMARC is the policy that uses their results.** A message passes DMARC when at least one of the two checks passes *and* the domain it passed for matches the domain in the visible From address.
- **Each sending service needs its own coverage.** Authenticating the domain in SendGrid does nothing for mail written by hand in Gmail, and the reverse.
- **Why have both SPF and DKIM:** SPF breaks when a recipient forwards the message, because the forwarding server is not on the list. A DKIM signature survives forwarding. Having both leaves a second check to fall back on.

## 3. Which records you need, by scenario

First list every service that sends mail using an address at the domain. That list decides everything.

| Scenario | MX | SPF | DKIM | DMARC |
|---|---|---|---|---|
| **A. The address only receives mail** | Yes | No | No | Optional |
| **B. A website sends through SendGrid; nobody writes from a mailbox** | Only if replies must be received | Not at the main domain (SendGrid's own records cover it) | SendGrid's records | Yes |
| **C. A person sends from a Google Workspace mailbox** | Yes | Yes, naming Google | Google's key | Yes |
| **D. Both B and C** (the usual case for a small product) | Yes | Yes, naming Google | Both Google's key and SendGrid's records | Yes |
| **E. The domain sends no mail at all** (parked or web-only) | No | `v=spf1 -all` | No | `v=DMARC1; p=reject;` |

Notes on the table:

- **Scenario B without Google's records looks like it works.** Website mail passes every check. Hand-written Gmail mail is still delivered, but Google signs it with its own generic domain, not yours, so it fails DMARC. This is easy to miss because nothing bounces; the mail is just more likely to land in spam, above all when the recipient has never heard from you.
- **Scenario E** tells receivers that any mail claiming to be from the domain is forged. It costs two records and protects a domain you are not watching.
- **Large senders:** since February 2024, Gmail and Yahoo require SPF, DKIM and DMARC together from anyone sending about 5,000 or more messages a day to their users. Small senders need at least one of SPF or DKIM, but should set up all three anyway.

## 4. Before you start: facts to collect

- [ ] **The DNS host.** Look up the domain's name servers (section 7); they usually reveal it. A domain can be registered at one company and have its DNS at another: records go where the name servers point.
- [ ] **Every sending service.** People writing from a mailbox, the website's transactional email service, newsletter tools, a help desk, invoicing software. Search the product's code and settings for the From address.
- [ ] **What is already published.** Look up the existing MX, SPF, DKIM and DMARC records (section 7) before adding anything. Records are often already there, added automatically or years ago.
- [ ] **Whether the address is a user, an alias or a group** in Google Workspace. A user is a paid seat with its own inbox. An alias is free and delivers into an existing user's inbox.

## 5. Procedure

Do the parts that apply to your scenario, in this order. Each part says where the step happens.

### Part A. Mailbox and receiving (MX)

- [ ] **Google admin console:** add the domain (Account → Domains → Manage domains) and verify ownership. Google gives a TXT record to publish at the DNS host as proof.
- [ ] **DNS host:** add the MX records that Google's setup wizard shows. Use the wizard's values, not ones copied from an old guide: newer accounts get a single server, `smtp.google.com`, while older accounts use five `aspmx.l.google.com` servers. Both work.
- [ ] **DNS host:** remove MX records left by any previous mail provider.
- [ ] **Google admin console:** create the user or alias, for example `service@example.com`.
- [ ] **Test:** send a message to the new address from an outside account and confirm it arrives.

### Part B. SPF

- [ ] **DNS host:** check whether a TXT record starting with `v=spf1` already exists at the main domain. **A domain may have only one.** If one exists, edit it; a second one makes both invalid.
- [ ] **DNS host:** add or edit the record:
    - Type: `TXT`
    - Host: `@` (means the domain itself; some hosts want this field left empty)
    - Value, Google only: `v=spf1 include:_spf.google.com ~all`
    - Value, Google and SendGrid: `v=spf1 include:_spf.google.com include:sendgrid.net ~all`

How to read the value: `v=spf1` marks it as an SPF record; each `include:` names one allowed service; `~all` says mail from anywhere else is suspicious but may still be accepted (a "soft fail"). `-all` is the strict form, used in scenario E.

`include:sendgrid.net` is usually redundant, because SendGrid's domain authentication (Part D) handles SPF through a subdomain of its own. It does no harm. Keep the list short all the same: SPF allows at most 10 lookups in total, and each `include:` uses at least one.

### Part C. DKIM for Google Workspace

- [ ] **Google admin console:** go to Apps → Google Workspace → Gmail → Authenticate email. Select the domain. With several domains, each one needs its own key.
- [ ] **Google admin console:** click **Generate new record**. Key length `2048`; prefix selector `google` (the default). Do **not** click Start authentication yet.
- [ ] **DNS host:** add the record Google shows:
    - Type: `TXT`
    - Host: `google._domainkey`
    - Value: the whole string starting `v=DKIM1; k=rsa; p=...`, exactly as shown
- [ ] **Wait** about an hour. DNS changes can take up to 48 hours to spread.
- [ ] **Google admin console:** return to Authenticate email and click **Start authentication**. The status should read "Authenticating email with DKIM".

If something goes wrong:

- **The DNS host rejects the value as too long:** generate the key again with length `1024`.
- **Google will not generate a key on a brand-new account:** it can take 24 to 72 hours after Gmail is switched on before key generation is offered.

### Part D. DKIM for SendGrid (website mail)

- [ ] **SendGrid:** go to Settings → Sender Authentication → Authenticate Your Domain and enter the domain.
- [ ] **DNS host:** add the CNAME (alias) records SendGrid lists. There are normally three: two signing keys named `s1._domainkey` and `s2._domainkey`, and one subdomain such as `em1234` that handles SPF for SendGrid's mail.
- [ ] **SendGrid:** click **Verify**. All records must show as valid.

SendGrid uses a separate account and separate keys from Twilio, although Twilio owns it.

### Part E. DMARC

- [ ] **DNS host:** check whether a record already exists at `_dmarc`. Only one is allowed; edit it if present.
- [ ] **DNS host:** add the starting record:
    - Type: `TXT`
    - Host: `_dmarc`
    - Value: `v=DMARC1; p=none;`

`p=none` means "watch only": failing mail is delivered as usual. Start here so that a mistake in Parts B to D cannot send your own mail to spam.

### Part F. Verify

DNS lookups show that records are published. They cannot show that a service is actually signing mail. Only a real message proves that.

- [ ] **Look up each record** from a public DNS server (section 7) and compare with what you entered.
- [ ] **Send one message from each sending service** to a personal Gmail account: one written by hand in the mailbox, one produced by the website (a sign-in link, for instance).
- [ ] **In Gmail, open each message and choose ⋮ → Show original.** All three lines must pass, and the DKIM line must name *your* domain:

```
SPF:    PASS with IP ...
DKIM:   'PASS' with domain example.com
DMARC:  'PASS'
```

| What you see | Likely cause |
|---|---|
| DKIM passes with a domain ending `gappssmtp.com` | Start authentication was never clicked in the Google admin console (Part C). |
| DKIM line missing or failing | The key in DNS does not match: wrong host name, or the value was cut short when pasted. |
| SPF fails or shows "none" | No SPF record, two SPF records, or the sending service is not named in it. |
| SPF and DKIM pass but DMARC fails | They passed for a domain other than the one in the From address. The service is using its own domain; finish its domain authentication. |

### Part G. Tighten DMARC

The `p=` setting has three levels:

| Setting | What receivers do with failing mail |
|---|---|
| `p=none` | Deliver as usual |
| `p=quarantine` | Put it in the spam folder |
| `p=reject` | Refuse it |

At `p=none`, a forger sending mail in your name is not stopped by your domain's settings. Tightening closes that gap. The risk is that the policy applies to your own mail too, so tighten only after every real sender passes.

- [ ] Every sending service has passed the test in Part F.
- [ ] Nothing else sends as the domain (review the list from section 4).
- [ ] **DNS host:** edit the existing `_dmarc` record to `v=DMARC1; p=quarantine;`.
- [ ] Look up the record to confirm, then repeat the Part F test.
- [ ] Optional, after some weeks without trouble: move to `p=reject`.

This step is not urgent. Nothing breaks at `p=none`.

**Reports (optional).** Adding `rua=mailto:reports@example.com` to the DMARC record asks receivers to send daily summaries of who is sending mail as the domain. The summaries are raw data files, hard to read without a tool. For a small domain, the Part F test is the simpler way to know that all is well.

## 6. Common mistakes

- **Two SPF records, or two DMARC records.** Either makes the check fail. Always edit the existing record.
- **Doubled host name.** Many DNS hosts append the domain automatically. Entering `google._domainkey.example.com` then creates `google._domainkey.example.com.example.com`. Enter only `google._domainkey`.
- **Editing DNS at the wrong company.** The registrar and the DNS host can differ. Records belong where the name servers point.
- **Assuming a record is missing.** MX records in particular are often created automatically when the mailbox is first set up.
- **Concluding from "it works" that it is authenticated.** Unauthenticated mail is usually still delivered. The Show original test is the only proof.
- **Authenticating one sender and forgetting the other.** See the note on scenario B in section 3.
- **Tightening DMARC before testing every sender.**
- **Skipping the wait.** A lookup immediately after a change can return the old value.

## 7. How to look up the records

No sign-in is needed; these are public. Asking a public DNS server (here Google's, `8.8.8.8`) shows what the rest of the internet sees.

Windows PowerShell:

```powershell
Resolve-DnsName -Name example.com                   -Type NS  -Server 8.8.8.8   # who hosts the DNS
Resolve-DnsName -Name example.com                   -Type MX  -Server 8.8.8.8   # receiving
Resolve-DnsName -Name example.com                   -Type TXT -Server 8.8.8.8   # SPF is among these
Resolve-DnsName -Name google._domainkey.example.com -Type TXT -Server 8.8.8.8   # Google DKIM
Resolve-DnsName -Name s1._domainkey.example.com     -Type CNAME -Server 8.8.8.8 # SendGrid DKIM
Resolve-DnsName -Name _dmarc.example.com            -Type TXT -Server 8.8.8.8   # DMARC
```

macOS or Linux:

```bash
dig +short NS  example.com @8.8.8.8
dig +short MX  example.com @8.8.8.8
dig +short TXT example.com @8.8.8.8
dig +short TXT google._domainkey.example.com @8.8.8.8
dig +short CNAME s1._domainkey.example.com @8.8.8.8
dig +short TXT _dmarc.example.com @8.8.8.8
```

## 8. Rules for an AI agent helping with this

- **Look before advising.** Run the lookups in section 7 first and report what exists. Do not tell the owner a record is missing without having checked.
- **Find every sender.** Search the product's code and configuration for the From address and for mail services, then ask the owner what else sends as the domain.
- **State which place each step happens in** (DNS host or a named console), with the menu path. Owners get lost between the two.
- **The owner performs the changes.** The agent has no access to the DNS host or the admin consoles and should not ask for it. No password or API key is needed for any step here: verification uses public DNS only. A DKIM value in DNS is a public key, not a secret.
- **Verify after each change** from at least two public DNS servers (for example `8.8.8.8` and `1.1.1.1`) before saying it is done.
- **Say what DNS cannot prove.** Whether a service is signing mail is shown only by the Show original test, which the owner runs. Ask for the three result lines.
- **Recommend the smallest set of records for the scenario** (section 3), and say plainly when a record is optional or redundant.
- **Report status as a table:** one row per record, with what was found and what is still open.

## 9. Worked example: dancersearch.net

The procedure above was worked out on this domain in November and December 2026. It is scenario D: a person writes from `service@dancersearch.net` in Google Workspace, and the website sends sign-in links and notifications from the same address through SendGrid.

| Stage | What was found or done |
|---|---|
| Starting point | MX records and SendGrid's DKIM records were in place, and DMARC was `p=none`. Mail had been sent and received for a long time, so the setup appeared complete. |
| Gap | No SPF record and no Google DKIM key. Website mail was authenticated; hand-written Gmail mail was not. This surfaced only when outreach emails to strangers were being prepared. |
| Fix | Added the SPF record naming Google and SendGrid (Part B), generated and published Google's DKIM key, then started authentication (Part C). |
| Verification | Records confirmed from public DNS. A hand-written message and a website message each showed SPF, DKIM and DMARC passing, with DKIM naming `dancersearch.net` (Part F). |
| Remaining | Tighten DMARC from `p=none` to `p=quarantine` (Part G). |

Lessons from it:

- The MX records had been created automatically when the mailbox was first set up; the owner did not remember adding them. Look up before assuming.
- "It has been working" was true for receiving and for website mail, and hid the gap for hand-written mail.
- The DNS host was not obvious: the domain had moved from Google Domains to Squarespace Domains while keeping the old name servers. The rule of thumb that worked: records go wherever the earlier records were added.
