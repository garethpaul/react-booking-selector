# Security Policy

## Supported Versions

The supported security scope for `react-booking-selector` is the current default branch, `master`. Older commits, tags, branches, forks, demos, and generated artifacts are not actively supported unless the repository explicitly marks them as maintained.

Project summary: React Booking Selector

## Reporting a Vulnerability

Please report suspected vulnerabilities through GitHub's private vulnerability reporting or by opening a draft GitHub Security Advisory for `garethpaul/react-booking-selector` when that option is available. If GitHub does not show a private reporting option for this repository, contact the repository owner through GitHub and avoid posting exploit details publicly until the issue can be assessed.

Do not open a public issue that includes exploit code, secrets, personal data, or detailed reproduction steps for an unpatched vulnerability.

## What to Include

Helpful reports include:

- the affected file, endpoint, permission, dependency, or workflow
- a concise impact statement explaining what an attacker could do
- reproduction steps using test data and accounts you control
- the branch, commit SHA, platform version, device, runtime, or dependency versions used
- logs, screenshots, or proof-of-concept snippets that demonstrate impact without exposing private data

## Project Security Posture

- This repository is a React component library with a static documentation/demo bundle. The active security scope is the code and documentation on the default branch.
- The library should not contain authentication, token, session, server-side request handling, secret storage, or mobile permission code. Changes adding any of those areas should receive security-focused review before merge.
- The demo is static client-side code. Changes that introduce new remote scripts, network calls, analytics, embeds, or deployment credentials should receive security-focused review before merge.
- Interaction code should preserve safe browser behavior, including blocked-cell handling, keyboard access, touch event cleanup, and avoiding denial-of-service-prone input processing.
- Document-level mouseup ownership must migrate with the rendered grid and
  clean up the exact retained owner document after iframe or portal relocation.
- Failed document-listener removals must remain tracked for cleanup retry, and
  orphaned callbacks must be inert after unmount begins.
- Retained listeners on prior documents must not complete a selection after
  iframe or portal relocation transfers ownership to another document.
- Keyboard access includes blocked-aware arrow, `Home`, `End`, `Control+Home`,
  and `Control+End` focus movement without changing selection state.
- The slot grid must keep one available cell in the tab order and move that
  roving tab stop with focus as blocked and rendered boundaries change.
- Dependency manifests detected: package.json, yarn.lock. Dependency updates should preserve lockfiles when present and avoid introducing packages without a clear maintenance reason.
- Hosted verification uses immutable Yarn 4 installs with lifecycle scripts disabled, read-only repository permissions, disabled checkout credential persistence, pinned actions, a recursive dependency audit, and generated-package drift rejection.
- The dependency graph pins `js-yaml 4.2.0` across legacy coverage tooling so
  GHSA-h67p-54hq-rp68 cannot remain hidden behind a transitive 3.x range.
- Native build tooling uses `node-gyp` 13.2 with `tar` 8 to address
  GHSA-343g-5v7x-x325. If a dependency needs a native source build, use a Node
  version supported by `node-gyp` (22.22.2+, 24.15.0+, or 26+).
- The advertised Node 16 runtime floor separately loads both package entry modes
  from a tarball built on Node 20 in a digest-pinned, network-disabled container
  without invoking Yarn 4 or package lifecycle scripts there.
- Package verification enforces a reviewed package size budget alongside the
  exact allowlist and non-executable file modes so expected paths cannot hide
  accidental oversized release payloads.
- Package publication has no deployment lifecycle hook. Documentation
  deployment requires the separate explicit `corepack yarn docs:deploy`
  maintainer action, keeping registry and deployment privileges independent.

## Service and API Notes

This repository does not maintain a backend service, API, socket server, scraping workflow, or account system. If such code is added later, prioritize reports involving authentication bypass, authorization errors, injection, server-side request forgery, unsafe deserialization, credential leakage, data exposure, or denial-of-service conditions. Use test accounts and minimal proof-of-concept traffic only.

## Dependency and Supply Chain Security

Dependency updates should come from trusted package managers and should keep lockfiles in sync when lockfiles exist. Do not commit credentials, private keys, tokens, generated secrets, or machine-local configuration. If a vulnerability depends on a compromised package, typosquatting risk, insecure transitive dependency, or unsafe build step, include the package name, affected version, and the path through which it is used.

## Safe Research Guidelines

Good-faith research is welcome when it stays within these boundaries:

- use only accounts, devices, data, and infrastructure that you own or have explicit permission to test
- avoid destructive actions, persistence, spam, phishing, social engineering, or denial-of-service testing
- minimize access to personal data and stop testing immediately if private data is exposed
- do not exfiltrate secrets or third-party data; report the minimum evidence needed to verify impact
- keep vulnerability details confidential until the maintainer has assessed the report

## Maintainer Response

The maintainer will review complete reports as availability allows, prioritize issues by exploitability and impact, and coordinate a fix or mitigation when the affected code is still maintained. For sample, archived, or educational repositories, the likely remediation may be documentation, dependency updates, or clearly marking unsupported code rather than a production-style patch release.
