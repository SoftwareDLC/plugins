# Security policy

SoftwareDLC is in Beta. This policy covers the plugins in this repository,
the `@software-dlc/*` npm packages, and the SoftwareDLC service at
<https://www.softwaredlc.com>.

## Report a vulnerability

Report a security vulnerability privately by email to
support@softwaredlc.com, with "Security" in the subject. Never report one in a
public GitHub issue, discussion or pull request.

Include what you can:

- the product and version (`sdlc --version`, the plugin version, or the page
  or API route);
- the steps that show the problem, and what an attacker could do with it;
- whether you have told anyone else.

Leave out other people's personal data and any secret you found; describe
where you found it instead. Please give us time to fix the problem before you
disclose it.

## Supported versions

Fixes ship in new versions. Use the latest version of each npm package
(`npm install -g @software-dlc/cli@latest`) and of the plugin
(`/plugin marketplace update softwaredlc`). The hosted service always runs the
current version.

## Licensing

The plugins and packages are licensed under the Functional Source License,
Version 1.1, with Apache 2.0 as the future license (FSL-1.1-ALv2); see
`LICENSE`. To ask about a commercial licence, email support@softwaredlc.com.
