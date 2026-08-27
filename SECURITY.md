# Security Policy

This is the default security policy for the Lumi (LumiCorp) organization. Where
a repository provides its own `SECURITY.md`, that policy takes precedence for
that repository; otherwise this policy applies.

## Reporting a vulnerability

If you believe you have found a security vulnerability in a Lumi system or
repository, please report it responsibly. **Do not open a public issue** and do
not disclose the details publicly until we have had a reasonable opportunity to
investigate and respond.

Report security concerns through the contact path at
[lumicorp.ai](https://lumicorp.ai). Please include:

- A description of the issue and its potential impact
- Steps to reproduce, or a proof of concept
- Affected repository, component, or version if known
- Any relevant logs, transcripts, or requests

## What to expect

- We will acknowledge your report as we review it.
- We will keep you informed as we investigate and work toward a fix.
- We ask that you give us a reasonable window to remediate before any public
  disclosure.

## Scope

This policy covers Lumi-operated services and the repositories in this
organization. Agent systems execute untrusted task input by design; reports
that demonstrate a boundary failure — unapproved system access, escape from an
allowlisted command or workspace, or leakage of a scoped credential — are
especially valuable. Third-party services and models Lumi integrates with are
governed by their own security policies.

## Good-faith research

We will not pursue action against researchers who report vulnerabilities in
good faith, avoid privacy violations and service disruption, and do not access
or modify data beyond what is necessary to demonstrate the issue.
