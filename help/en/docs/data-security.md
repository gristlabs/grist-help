---
title: Data security
---

# Data Security

Grist is available as a hosted service ("Grist SaaS") running
on infrastructure managed by Grist Labs. It can also be installed
on your own infrastructure ("Self-Managed Grist"). In either case,
we take measures to secure your data that you should know about.

## Grist SaaS

Our general privacy policy and terms are at
<https://www.getgrist.com/privacy> and
<https://www.getgrist.com/terms>. In addition, here is a summary of
specific measures that relate to Grist documents that we host on
your behalf.

Grist SaaS is available in two regions. _(For dedicated server: see below.)_

  * **getgrist.com, in the United States:**
      * **Servers:** Grist servers operate in the Amazon Web Services
        (AWS) cloud infrastructure, in the United States.
      * **Storage:** [AWS S3](https://aws.amazon.com/s3/) is used for
        long-term storage, and stores documents in encrypted form. Data
        is stored in the United States.
      * **AI Assistant:** Grist includes an optional AI-powered
        [Assistant](assistant.md). Your data is not accessed by any AI
        system unless the Assistant is actively used on your documents.
        Details on the Assistant's data use policy can be found
        [here](assistant.md#data-use-policy).
  * **getgrist.eu, in the European Union:**
      * **Servers:** Grist servers operate in the Scaleway cloud
        infrastructure, in the European Union.
      * **Storage:** [Scaleway](https://www.scaleway.com/) is used for
        long-term storage, and stores documents in encrypted form. Data
        is stored in the European Union.
      * **Other data:** server logs, usage analytics and telemetry are
        stored in the EU. Sign-in accounts, payment processing and
        support conversations are handled in the US.
      * **AI Assistant:** not available in early access.

In both regions:

  * Grist employees never look at and cannot open your documents,
    except if you choose to share a document with customer support
    in order to get help with an issue. Only select key employees can
    otherwise access a document's contents, and only for security
    incidents, service availability, or legal obligations.
  * When being operated on, your data will by necessity exist in
    unencrypted form in some of Grist's internal systems, and
    fragments of your data may appear in operational logs, which are
    kept for up to two months. Only select key employees have full
    access to these systems and logs, and policy prohibits them from
    looking inside documents except in the cases and for the purposes
    above.
  * Secure HTTPS is used for all access to Grist via public internet
    (both website and API calls).
  * Authentication is via email and password, with optional
    MFA, or via Google Sign-in. _(For dedicated server: see below.)_
  * Regular [automatic backups](automatic-backups.md) (or snapshots)
    of Grist documents are made, and are stored in
    encrypted form. Grist retains more frequent snapshots of recent
    changes, and less frequent ones as you go back in time.
  * If you delete a document, it will persist for 30 days in a Trash
    folder under your control. At any time a "Delete forever" option
    can be used to immediately purge a document in this folder. All
    of its automatic backups (snapshots) are purged along with the
    document.

The hosted Grist product has not at this time gone through
certification or auditing for SOC 2, ISO 27001, or HIPAA.
If you need specific documentation, please contact
customer support. You can also nudge us to prioritize certification
over feature development at [this issue](https://github.com/gristlabs/grist-core/issues/47).

For how we handle personal data under the GDPR and similar laws, see
our [privacy policy](https://www.getgrist.com/privacy).

### Dedicated Server

All of the above applies to Dedicated Server customers, with the following differences and additions:

  * Your Dedicated Server operates in a single-tenant environment.
    Your instance is not shared with any other customer.
  * Your server and data are hosted in an AWS region of your choice.
  * Authentication is configured to integrate with the customer's
    choice of identity provider, with support for OIDC and SAML.
  * The AI Assistant can be configured to use an AI provider and model
    of your choice, subject to [API compatibility](install/assistant.md).
  * Software updates and maintenance are carried out by Grist Labs on a schedule coordinated with the customer.

## Self-Managed Grist

For Self-Managed Grist, you are in complete control of where servers
operate and where data is stored. Here are some security
considerations to bear in mind:

 * Grist Labs has no access to your servers or your data. For
   self-hosted installations, Grist Labs is not a data processor
   under GDPR; it provides software and support only.
 * Grist software is distributed via the `gristlabs` organization
   on [github](https://github.com/gristlabs) and
   [docker hub](https://hub.docker.com/u/gristlabs). Please
   exercise diligence if accessing software elsewhere,
   since the software you install will have full access to your
   data.
 * It is important to [keep your Grist installation up to date](self-managed.md#how-do-i-upgrade-my-installation)
   to receive security fixes. _(For Enterprise plan: see below.)_
 * Grist documents support powerful Python formulas. Please
   pay attention to instructions for [configuring sandboxing](self-managed.md#how-do-i-sandbox-documents)
   if your team may be working with untrusted documents.
 * Grist by default is welcoming to anonymous users, allowing
   them to create and edit their own documents. You may wish to
   [configure a stricter arrangement](self-managed.md#how-do-i-set-up-authentication).
 * Grist does not make external services mandatory, since that would
   introduce unnecessary obstacles in some scenarios. For example,
   an individual editing a Grist document offline on their own
   desktop shouldn't need to install a PostgreSQL database first.
   But it is important to evaluate what you need in your situation rather than
   simply sticking with the defaults. Please
   read about [the data Grist stores](self-managed.md#what-files-does-grist-store)
   and your options for where to store it.

### Full Grist

The full edition of Grist, enabled with an
[activation key](self-managed.md#how-do-i-enable-the-full-edition-of-grist),
provides additional security capabilities for self-hosted installations:

  * Single sign-on with [OIDC](install/oidc.md) or [SAML](install/saml.md).
  * [Audit log streaming](install/audit-log-overview.md) allows
    security events to be forwarded to your own monitoring
    infrastructure.
  * [Admin controls](admin-controls.md) provide advanced user and site
    management tools to support access governance requirements.
  * [OAuth apps](oauth-apps.md) let tools and integrations connect
    with limited scopes and user-approved resources. Authorization
    happens on the server you control.
  * The [MCP server](mcp.md), when enabled, lets AI tools such as
    Claude or ChatGPT work with your documents, within the access of
    the user who connects them.
  * The AI Assistant can be configured to use an AI provider and model
    of your choice, subject to [API compatibility](install/assistant.md).

### Enterprise plan

The Enterprise plan is the full edition of Grist together with
services from Grist Labs:

  * Grist Labs engineers are available to advise on security-conscious
    installation and configuration.
  * Enterprise customers have full access to the Grist source code,
    including paid features. You can audit it and build from source.
  * Enterprise customers receive advance security advisories and
    patches prior to public disclosure.
  * Direct access to the Grist engineering team is included for support
    and incident response.
  * [Grist Fleet](install/fleet.md) can be enabled, to run several
    Grist servers as one installation for high availability.
