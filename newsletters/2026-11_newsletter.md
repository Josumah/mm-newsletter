# James' Curated GitHub Newsletter, November 2026

*[Read this issue online](https://josumah.github.io/mm-newsletter/issues/2026-11.html) or [browse every past issue in the archive](https://josumah.github.io/mm-newsletter/).*

Hey everyone, here's my roundup of the GitHub updates that mattered most from November 3 through December 2. Microsoft Ignite landed in the middle of the month, and the theme was pretty clear: Copilot is showing up in more of the places your teams already work, including Azure DevOps, GitHub Enterprise Server, Visual Studio, and your Microsoft identity stack. There are also a few year-end dates worth getting on the calendar now. Feel free to share this with your team, and if anything catches your eye, let me know and we can dig in.

• **Hear directly from GitHub's CTO on availability.** Two live executive sessions on December 14 and 15 cover recent reliability issues and what GitHub is doing about them. Details and registration are just below.
• **Copilot code review got smarter, and its billing default changes on December 30.** Adaptive effort and secret detection are in `PREVIEW`, and code review for Azure Repos is `GA`.
• **Copilot now works with Azure DevOps and GHES.** The Copilot app supports GHES (`GA`) and Azure DevOps repos (`PREVIEW`), and Enterprise Live Migrations from Azure DevOps is `GA`.
• **GHES admins, please patch.** Two rounds of fixes this month were rated CRITICAL, so getting to the latest patch release should be at the top of the list.

---

# Invitation: GitHub Executive Discussion on Availability

I know a few of you felt the recent availability issues, and I want to make sure you hear about this one. GitHub's CTO **Vladimir Fedorov**, along with engineering VPs **Jakub Oleksy** and **Adam Barr**, are hosting a live, candid conversation about what happened, what GitHub is doing right now to stabilize the platform, and the longer-term investments to make sure GitHub scales reliably with your business. It's the same session twice, so pick whichever time works best:

• **Mon 12/14 at 4:00 PM PT** | [Registration](https://events.zoom.us/ev/AlQcMVOwUSP2tuhRpLbAZjRKENd5sCMDhf9Bft645UCqVgy4m-sw~AptlOnYs46Wq5msbUjI3R3CnTXHSOt1AGqD8NOVpnf2Ydi4A41kXWz8_1Q)
• **Tue 12/15 at 7:00 AM PT** | [Registration](https://events.zoom.us/ev/AlPhACsGV7KSqxqrDDNbvvN7ss8tG5ASQGJoA4k0pX8kXnHz4bQ_~Ap_bqcqEsFwRBaB-49dIBiW4zm2tE7dPNvaWpfi9J2PhBPzB5D5olgJ6qQ)

Recordings won't be shared with attendees, so plan to join live. If you can't make either time, let me know and I'll make sure your questions get to the right people.

---

# Ignite month: Copilot shows up across the rest of your stack

A lot of what shipped this month is about meeting teams where they already are. If you've got repos in Azure DevOps, an Enterprise Server instance, or developers who live in Visual Studio, Copilot got a lot more useful for you.

## **Copilot code review: Adaptive effort, secret detection, and a billing date**

Copilot code review picked up a bunch of updates at Ignite. **Adaptive** (`PREVIEW`) looks at each pull request's complexity and risk and picks Lite, Balanced, or Max for you, and it never goes above the maximum effort level you've set at the enterprise, org, or repo level. **Secret detection in reviews** (`PREVIEW`) flags exposed credentials in review comments, using both the 500+ partner patterns and GitHub's AI model for secrets without a known format. **Copilot code review for Azure Repos** is now `GA`, so teams still on Azure DevOps can get reviews through a branch policy or on request. To see whether any of this is paying off, the new **Repository insights** page shows how often Copilot's comments get addressed, and code review settings can now be managed through the REST and GraphQL APIs.

The commercial piece: if your org hasn't picked how to bill code review for members with a Copilot license, **those reviews start billing to the organization on December 30, 2026**. If you'd rather keep using each member's Copilot entitlement, select **Member** before then. This is a quick one we should look at together. [Ignite changelog](https://github.blog/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more) | [Billing default change](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization) | [Repository insights](https://github.blog/changelog/2026-11-17-track-copilot-code-review-outcomes-in-repository-insights) | [Configure docs](https://docs.github.com/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review) | [Azure Repos docs](https://learn.microsoft.com/azure/devops/repos/git/copilot-code-reviews)

## **Copilot works with Azure DevOps and GitHub Enterprise Server**

The **GitHub Copilot app** can now work with **GHES** accounts (`GA`, app version 1.2.0 or later) and **Azure DevOps repositories** (`PREVIEW`). On Azure DevOps, an agent can create a branch, make changes, open a pull request, fix review comments, and see it through your existing checks and policies. Cloud sessions aren't available for GHES or Azure DevOps yet, so this is local work for now. If you're planning a move off Azure DevOps, **Enterprise Live Migrations** is now `GA` for moving to GitHub Enterprise Cloud with data residency. It keeps syncing while your developers keep working, brings over history and pull requests, turns branch policies into rulesets, and lets you keep Azure Boards and Pipelines connected. [Copilot app Ignite releases](https://github.blog/changelog/2026-11-17-github-copilot-app-microsoft-ignite-releases) | [Azure DevOps docs](https://docs.github.com/copilot/how-tos/github-copilot-app/manage-azure-devops-work) | [GHES docs](https://docs.github.com/enterprise-server@latest/copilot/copilot-on-ghes/sign-in-on-copilot-app) | [Live Migrations changelog](https://github.blog/changelog/2026-11-19-enterprise-live-migrations-from-azure-devops-generally-available) | [Live Migrations docs](https://learn.microsoft.com/azure/devops/repos/enterprise-live-migrations/overview)

## **Microsoft identity and oversight for agents**

Two updates for teams on Enterprise Managed Users. **Copilot CLI now supports Microsoft Entra sign-in** (`PREVIEW`), so developers on EMU with OIDC get silent sign-on to their GitHub account from the terminal (Windows and macOS, CLI 1.0.113 or later). And you can now **stream Copilot agent activity into Microsoft Agent 365**, covering cloud agents, the CLI, VS Code, Visual Studio, JetBrains, and Eclipse, with prompts, responses, and tool calls available for review and risk signals in Purview and Defender. If your security team has been asking how we keep an eye on agents, this is a good answer. [Entra sign-in](https://github.blog/changelog/2026-11-17-github-copilot-cli-adds-microsoft-entra-sign-in-as-a-preview) | [CLI auth docs](https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli) | [Agent 365](https://github.blog/changelog/2026-11-17-monitor-github-copilot-activity-through-microsoft-agent-365) | [Audit log streaming docs](https://docs.github.com/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise)

---

# Copilot & AI

• **New models** (`GA`): **GPT-6.2 Sol** and **GPT-6.2 Astra** (in GitHub's early testing, Sol caught nearly twice as many real issues in code review as GPT-6.1 Sol), **Claude Fable 5.2** for complex multistep work, **Gemini 4 Carbon**, **Gemini 4 Neon** (close to Carbon at a lower token cost, per Google), **Gemini 4 Hydrogen** for fast agentic work, and Microsoft's **MAI Code 2** and **MAI Code 2 Flash**. All of them are billed under usage-based billing, so it's worth checking them against your model policy. One heads-up: **Claude Fable 5.2's policy is off by default** and it requires data retention by default for Anthropic's safety classifiers, with zero data retention available for certain eligible enterprise customers. [GPT-6.2](https://github.blog/changelog/2026-11-17-openais-gpt-6-2-astra-and-gpt-6-2-sol-now-available) | [Claude Fable 5.2](https://github.blog/changelog/2026-11-09-claude-fable-5-2-in-github-copilot) | [Gemini 4 Carbon](https://github.blog/changelog/2026-11-10-gemini-4-carbon-in-github-copilot) | [Gemini 4 Neon](https://github.blog/changelog/2026-11-18-gemini-4-neon-in-github-copilot) | [Gemini 4 Hydrogen](https://github.blog/changelog/2026-11-13-gemini-4-hydrogen-in-github-copilot) | [MAI Code 2](https://github.blog/changelog/2026-11-17-mai-code-2-and-mai-code-2-flash-in-github-copilot) | [Models and pricing](https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing)

• **Copilot Fusion is in more places:** You can now pick Fusion on github.com, in Visual Studio, and in the GitHub Mobile beta apps. Fusion also added Claude Sonnet 5.5 to Max, GPT-6.1 Terra to High, and MAI Code 2 to Standard. GitHub reports Fusion Max scored 71.2% on the public Terminal-Bench 4.1 leaderboard, ahead of Opus 5.5 and Fable 5.2 while costing 57% and 88% less than each. [Changelog](https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models) | [Fusion docs](https://docs.github.com/copilot/concepts/models/copilot-fusion)

• **@GitHub in Slack and Teams** (`GA`): Ask @GitHub to investigate a bug, open an issue, or ship a pull request without leaving the conversation. Teams also gets **Canvas**, so you can review plans, code changes, and previews right in the channel. [Changelog](https://github.blog/changelog/2026-11-06-github-copilot-in-slack-and-teams-is-generally-available)

• **Team customizations** (`GA`): Team maintainers and org owners can pick approved plugins as defaults for a team, so new folks get the same Copilot setup without a checklist. Enterprise and org policies still win. Available for Copilot Business and Copilot Enterprise. [Changelog](https://github.blog/changelog/2026-11-18-customize-github-copilot-for-your-team) | [Plugins docs](https://docs.github.com/copilot/concepts/customizations/plugins)

• **Browser use** (`PREVIEW`): With the Copilot Chrome extension, Copilot can fill out forms, pull info from web pages, and test the web app you're building, in the CLI, the Copilot app, VS Code, and JetBrains. It's off by default, and admins can turn it off for everyone through the `features.browserUse` managed setting. [Changelog](https://github.blog/changelog/2026-11-17-let-github-copilot-interact-with-your-browser) | [CLI admin setting](https://github.com/github/copilot-cli/releases/tag/v1.0.113)

• **Copilot Evals** (`PREVIEW`): Build repeatable tests for your team's skills, custom agents, and MCP tools, then rerun them after a change to catch regressions. Handy for platform teams maintaining shared customizations. [Changelog](https://github.blog/changelog/2026-11-17-github-copilot-evals-is-now-in-public-preview) | [Install guide](https://github.com/github/evals#install)

• **Eight more connectors** (`PREVIEW`): Box, Buildkite, Calendly, ClickUp, Mixpanel, Supabase, Webflow, and Wix join the list, still governed by your enterprise MCP allowlist. [Changelog](https://github.blog/changelog/2026-11-18-connect-supabase-box-calendly-and-more-to-copilot) | [Allowlist docs](https://docs.github.com/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist#allowing-copilot-connectors)

---

# IDE Updates

• **VS Code** (1.145 through 1.149): A lot of admin controls this month. Managed MCP allowlists now take precedence over registry-only access, org-required plugins can't be uninstalled, Copilot sessions follow your VS Code proxy setup (including PAC and Kerberos), and the new `vscode.allowedHarnesses` setting lets you allow the Claude and Codex harnesses alongside managed settings. Managed shell permission rules also accept regular expressions now. [1.145](https://code.visualstudio.com/updates/v1_145#_managed-mcp-allowlists-take-precedence-over-registry-only-access) | [1.146 proxies](https://code.visualstudio.com/updates/v1_146#_copilot-sessions-behind-enterprise-proxies) | [1.147 harnesses](https://code.visualstudio.com/updates/v1_147#_permit-claude-and-codex-alongside-managed-settings) | [1.149 notes](https://code.visualstudio.com/updates/v1_149)

• **Visual Studio** (18.12, November 10): The new Copilot Chat, built on the same SDK as the CLI and Copilot app, is now the default. It honors your org's custom instructions and repo `AGENTS.md`, and trusted paths can be managed by policy. **Bring Your Own Model** is `GA` and works with local or internally hosted models without a GitHub sign-in, which matters for air-gapped teams. If you need a slower update cadence, **LTSC 18.11** is now supported through November 2028. [Copilot upgrade](https://devblogs.microsoft.com/visualstudio/copilot-in-visual-studio-just-got-a-major-upgrade/) | [BYOM announcement](https://devblogs.microsoft.com/visualstudio/bring-your-own-model-is-now-generally-available-in-visual-studio/) | [LTSC 18.11](https://devblogs.microsoft.com/visualstudio/announcing-visual-studio-2026-ltsc-1811/) | [Release notes](https://learn.microsoft.com/visualstudio/releases/2026/release-notes)

• **JetBrains** (plugin 1.21 and 1.22): Cloud sandbox, remote access, and browser use landed in `PREVIEW`, and Automation (`PREVIEW`) lets you run tasks on a schedule. Admins get more control too: enterprise-managed settings now turn off the Claude and Codex providers unless your policy allows them, and Fusion follows your enterprise tier defaults. Copilot is also available in **JetBrains Air**, and Air Teams cloud tasks run on your Copilot plan, not JetBrains AI credits. [Ignite releases](https://github.blog/changelog/2026-11-17-github-copilot-in-jetbrains-ignite-releases) | [Automation and more](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains) | [JetBrains Air](https://github.blog/changelog/2026-11-03-github-copilot-is-now-available-in-jetbrains-air)

• **Xcode:** Copilot now works inside Xcode's built-in coding assistant (`PREVIEW`, starting with Xcode 27.3 beta). The existing Copilot for Xcode extension is still an option. [Changelog](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant)

• **Copilot CLI** (v1.0.106 through v1.0.119): Mostly admin and security hardening. Highlights are custom CA certificates for TLS-inspecting proxies, CIDR ranges in sandbox network rules, and Assisted Permissions no longer auto-approving anything that matches an enterprise `ask` rule. [v1.0.119](https://github.com/github/copilot-cli/releases/tag/v1.0.119) | [v1.0.117](https://github.com/github/copilot-cli/releases/tag/v1.0.117) | [All releases](https://github.com/github/copilot-cli/releases)

---

# Security & Compliance (GHAS)

• **Dependabot alerts pause on inactive repos starting December 8.** Repos with no activity in the past year (no pushes, and alerts not recently turned on) will have Dependabot alerts turned off and archived (not deleted), and any push turns them back on. If you need alerts on every repo regardless of activity, an **enforced security configuration** that enables Dependabot alerts keeps them on. This applies to github.com and GHE.com, not GHES. [Changelog](https://github.blog/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories) | [Security configurations](https://docs.github.com/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/create-custom-configuration)

• **Secret scanning where agents work:** Copilot's security review can now run GitHub secret scanning on demand in the CLI, the Copilot app, SDK integrations, and code review (`PREVIEW`). Secret scanning also covers **Actions workflow logs** (`PREVIEW`) for Enterprise Cloud customers with Secret Protection or GHAS. It's an enterprise policy that's off by default and only scans runs after you turn it on. On cost, the AI-based detection in VS Code's `/security-review` consumes Secret Protection AI credits. [On-demand scanning](https://github.blog/changelog/2026-11-17-secret-scanning-on-demand-for-developers-and-agents) | [Actions logs](https://github.blog/changelog/2026-11-09-secret-scanning-detects-secrets-in-github-actions-workflow-logs) | [Docs](https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/secret-security/secret-scanning#secrets-detected-in-github-actions-workflow-logs) | [VS Code 1.149](https://code.visualstudio.com/updates/v1_149#_detect-secrets-with-security-review-preview)

• **AI Scan for repositories at scale** (`PREVIEW`): You can now turn it on or off through the REST API and start scans for up to 20 repos at once. No Copilot license required. [REST API](https://github.blog/changelog/2026-11-13-manage-ai-scan-for-repositories-using-the-rest-api) | [Bulk start](https://github.blog/changelog/2026-11-16-bulk-start-ai-scan-for-repositories) | [Docs](https://docs.github.com/code-security/concepts/code-scanning/ai-scan-for-repositories)

• **Security advisory permissions** (`GA`): Custom repository roles can now include permissions to view, manage, and publish security advisories, so you don't have to make someone a repo admin or security manager just to handle vulnerability reports. [Changelog](https://github.blog/changelog/2026-11-20-security-advisory-permissions-are-now-generally-available) | [Docs](https://docs.github.com/code-security/reference/permissions/repository-security-advisory)

• **Code Quality billing check:** GitHub fixed bugs where org-level Code Quality settings didn't always take effect, which could leave it running (and charging) after being turned off, or not running where it was turned on. Affected repos were corrected in late September to match your settings, and impacted admins got an email. Worth a quick look at your Code Quality settings and charges. [Changelog](https://github.blog/changelog/2026-11-30-github-code-quality-enablement-and-disablement-fixes) | [Billing docs](https://docs.github.com/enterprise-cloud@latest/billing/concepts/product-billing/github-code-quality)

• **Update your Git clients:** Git fixed six vulnerabilities, including one that allows code execution when cloning a malicious repo. Get developer machines and self-hosted runners onto Git 2.56.1 or a patched backport. [Blog post](https://github.blog/open-source/git/git-security-vulnerabilities-announced-7/)

• **Smaller updates:** CodeQL 2.27.3 and 2.27.4 shipped Python 3.15 support and accuracy improvements, and Dependabot can now keep Agent Package Manager dependencies (shared skills, prompts, and instructions) up to date. [CodeQL 2.27.4](https://github.blog/changelog/2026-11-04-codeql-2-27-4-improves-accuracy-and-query-metadata) | [CodeQL 2.27.3](https://github.blog/changelog/2026-11-03-codeql-2-27-3-adds-python-3-15-features-and-json-data-extensions) | [Dependabot APM](https://github.blog/changelog/2026-11-03-dependabot-version-updates-support-agent-package-manager)

---

# Enterprise Administration (GHE)

• **GHES: please patch.** Four rounds of GHES patches shipped in November. The **November 10** release fixed a CRITICAL remote code execution issue (CVE-2026-66066), **November 17** fixed the Git vulnerabilities plus several HIGH issues (including an SSH certificate bypass and a Pages command injection), and **November 22** shipped a CRITICAL Ruby update. The latest patches are **3.22.6, 3.21.11, 3.20.13, and 3.19.17**. Separately, the **GHES 3.23 release candidate** is out for test environments, with on-appliance AI secret detection that works in air-gapped setups (`PREVIEW`) and Copilot CLI support for disconnected GHES. [GHES 3.22 release notes](https://docs.github.com/en/enterprise-server@3.22/admin/release-notes) | [3.23 RC](https://github.blog/changelog/2026-11-20-github-enterprise-server-3-23-release-candidate)

• **Control where Copilot customizations come from:** The new `strictPluginOnlyCustomization` managed setting requires skills, custom agents, hooks, MCP servers, and extensions to come from plugins or managed settings instead of ad-hoc user or project config. Pair it with marketplace restrictions and you've got one approved library to manage. [Changelog](https://github.blog/changelog/2026-11-16-control-where-github-copilot-customizations-come-from) | [Docs](https://docs.github.com/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/manage-plugin-marketplaces-and-plugins)

• **Cleaner usage data:** The usage metrics API now separates bring-your-own-key and enterprise custom model usage from Copilot-hosted usage, and it flags which users are missing telemetry or running IDE versions too old to report. That second one is a quick way to explain gaps in your dashboards. The impact dashboard also now includes Chat, and "Passive users" is now "Chat-first users". [BYOK usage](https://github.blog/changelog/2026-11-03-byok-and-enterprise-custom-models-in-the-copilot-usage-api) | [Telemetry gaps](https://github.blog/changelog/2026-11-05-usage-metrics-api-flags-telemetry-and-version-gaps) | [Impact dashboard](https://github.blog/changelog/2026-11-06-copilot-impact-dashboard-adds-chat-and-vs-code-agent-usage)

• **Billing and reporting changes:** Usage reports gained a `user_id` column on December 1, which shifted every column after username, so any script that reads by column position needs to read by header instead. Starting **January 1, 2027**, the billing usage report API only returns the past 24 months, so export anything older before then. Also new: a cost center lookup API, room for 40,000 budgets, and GitHub Apps that can manage enterprise Copilot seats. [User ID column](https://github.blog/changelog/2026-12-02-usage-reports-now-include-a-user-id-column) | [24-month limit](https://github.blog/changelog/2026-12-02-billing-usage-report-api-limited-to-the-past-24-months) | [Cost center lookup](https://github.blog/changelog/2026-11-03-look-up-a-resources-cost-center-with-the-github-rest-api) | [Seat management Apps](https://github.blog/changelog/2026-11-10-github-app-support-for-enterprise-copilot-seat-management)

• **Platform limits from January 5, 2027:** GitHub is adding soft and hard limits on users, teams, and orgs per enterprise (for example, a 50,000-user soft limit per enterprise). These are well above where most of you are, so this is a heads-up, not an action item. [Changelog](https://github.blog/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience)

---

# Platform & DevEx

• **Issue statuses and repository boards** (`PREVIEW`): Issues can now carry a status (Backlog, Todo, In progress, In review, Done, and more) that updates automatically as pull requests and agents get linked, and repository views can show a board. If a project uses a matching status, the two stay in sync. [Changelog](https://github.blog/changelog/2026-11-23-issue-statuses-and-repository-boards-are-in-public-preview) | [Docs](https://docs.github.com/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields)

• **New pull request Overview page** (`PREVIEW`): Merge status and next steps now sit at the top of the pull request in a compact summary, so reviewers don't have to scroll to the merge box. [Changelog](https://github.blog/changelog/2026-11-05-new-pull-request-overview-page-in-public-preview) | [Improvements](https://github.blog/changelog/2026-11-19-improvements-on-the-pull-request-overview-in-public-preview)

• **GitHub Event Streams** (`PREVIEW`, waitlist): Agents and scripts can subscribe to pull request events over an open connection instead of polling, with no public webhook endpoint required. `gh event listen` in GitHub CLI 2.105.0 makes it a single command. [Changelog](https://github.blog/changelog/2026-11-17-github-event-streams-is-now-in-preview) | [Docs](https://docs.github.com/integrations/how-tos/using-github-event-streams) | [GitHub CLI](https://github.blog/changelog/2026-11-18-wait-for-pull-request-events-with-github-cli)

• **Runners and tooling:** RHEL 9 and RHEL 10 images for larger runners are `GA`, so you can build on the same OS you deploy to. GitHub Desktop 3.7.0 also supports multiple accounts on the same host, which helps anyone juggling an EMU and a personal account. [RHEL images](https://github.blog/changelog/2026-11-19-red-hat-enterprise-linux-runner-images-now-generally-available) | [GitHub Desktop](https://github.blog/changelog/2026-11-19-github-desktop-now-supports-multiple-accounts-per-host)

• **Notifications are changing:** Starting December 1, github.com is rolling out more predictable notification subscriptions over about a week. For example, commenting on a thread you've unsubscribed from no longer re-subscribes you. No action needed. [Changelog](https://github.blog/changelog/2026-11-24-more-predictable-notifications-on-github-com)

• **Reliability:** GitHub's October availability report covers eight incidents and an update on the Azure migration. November had several critical incidents, including Git operations and pull requests on November 10, Actions and Copilot on November 11, and code completions on November 25. If you want to hear it straight from GitHub's engineering leadership, see the executive availability sessions at the top of this issue. [October availability report](https://github.blog/news-insights/company-news/github-availability-report-october-2026/) | [Status history](https://www.githubstatus.com/history)

---

# Resources & Training

• **Build once, run on any agent:** A practical guide to writing agent skills your team can share across agents, from a Universe session with Procore. [Guide](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/)

• **Application modernization, one safe step at a time:** How to modernize legacy apps by locking in what already works first, then encoding the process as a Copilot skill. [Guide](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/)

• **Inside Copilot code review:** How the review tiers combine multiple models, and how long each tier typically takes. Good background if you're picking an effort level. [Blog post](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)

• **A developer's guide to agentic engineering:** Plan, build, verify, and observe with Copilot, plus a useful stat on why review becomes the bottleneck as AI adoption grows. [Guide](https://github.blog/ai-and-ml/github-copilot/beyond-code-generation-a-developers-guide-to-agentic-engineering/)

| Learning path | Best for | Link |
|---|---|---|
| GitHub Copilot Fundamentals, Part 1 and 2 | Teams starting an enablement program | [Part 1](https://learn.microsoft.com/en-us/training/paths/copilot/) \| [Part 2](https://learn.microsoft.com/en-us/training/paths/gh-copilot-2/) |
| Developing in Agentic AI Systems, Part 1 and 2 | Engineers moving into agent workflows (GH-600 prep) | [Part 1](https://learn.microsoft.com/en-us/training/paths/gh-developing-agentic-systems-1/) \| [Part 2](https://learn.microsoft.com/en-us/training/paths/github-agentic-systems-part-two/github-agentic-systems-part-two/) |
| AZ-401: Build and validate with governed AI assistance (new) | Platform teams setting guardrails for Copilot code review | [Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/az-401-build-validate-governed-ai/) |
| AZ-401: Deploy safely with AI-assisted automation (new) | DevOps leads on GitHub and Azure DevOps | [Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/az-401-deploy-safely-ai-automation/) |
| GitHub Advanced Security, Part 1 and 2 | Security and platform engineering teams | [Part 1](https://learn.microsoft.com/en-us/training/paths/github-advanced-security/) \| [Part 2](https://learn.microsoft.com/en-us/training/paths/github-advanced-security-2/) |
| GitHub Administration, Part 1 and 2 | Enterprise and org admins | [Part 1](https://learn.microsoft.com/en-us/training/paths/github-administration-products/) \| [Part 2](https://learn.microsoft.com/en-us/training/paths/github-admin-2/github-admin-2/) |

---

# Events

## Virtual Events

| Date | Event | Topics |
|---|---|---|
| On demand | [Universe: Under the Hood (EMEA recording)](https://github.registration.goldcast.io/events/95cffdad-240a-4ac0-8234-3ff8be703f87) | Universe recap, Copilot, agents |
| December 9, 2026 | [Universe: Under the Hood (APAC)](https://github.registration.goldcast.io/webinar/c6e95a38-19c6-4dfd-bf75-a9636a09761f) | Universe recap, Copilot, agents |
| December 10, 2026 | [VS Code Live: Release Recap](https://developer.microsoft.com/en-us/reactor/events/27794/) | VS Code, Copilot |
| December 14, 2026 | [GitHub Executive Discussion on Availability (Session 1, 4:00 PM PT)](https://events.zoom.us/ev/AlQcMVOwUSP2tuhRpLbAZjRKENd5sCMDhf9Bft645UCqVgy4m-sw~AptlOnYs46Wq5msbUjI3R3CnTXHSOt1AGqD8NOVpnf2Ydi4A41kXWz8_1Q) | Reliability, platform stability, executive briefing |
| December 15, 2026 | [GitHub Executive Discussion on Availability (Session 2, 7:00 AM PT)](https://events.zoom.us/ev/AlPhACsGV7KSqxqrDDNbvvN7ss8tG5ASQGJoA4k0pX8kXnHz4bQ_~Ap_bqcqEsFwRBaB-49dIBiW4zm2tE7dPNvaWpfi9J2PhBPzB5D5olgJ6qQ) | Reliability, platform stability, executive briefing |
| December 15, 2026 | [GitHub Copilot Day](https://developer.microsoft.com/en-us/reactor/events/27853/) | Copilot, Fusion, agentic workflows |
| December 15, 2026 | [Universe: Under the Hood](https://github.registration.goldcast.io/webinar/c79cde8d-04f5-4019-bda5-a618a7d281c4) | Universe recap, Copilot, agents |
| December 15, 2026 | [AI-Assisted Linux Operations on Azure](https://developer.microsoft.com/en-us/reactor/events/27670/) | Copilot, operations, Azure |
| December 16, 2026 | [Building the Agentic SDLC](https://github.registration.goldcast.io/webinar/95e59dea-505d-4d12-901d-5ede93d2df9d) | Agentic SDLC, Copilot, enterprise |
| December 17, 2026 | [Building for the Frontier Firm: What's Next for GitHub + AI](https://github.registration.goldcast.io/events/dfdf494e-ecfb-4a87-b8f4-554b3cd8bf3f) | Agents, roadmap, security, enterprise |
| January 6, 2027 | [Building the Agentic SDLC (repeat session)](https://github.registration.goldcast.io/webinar/999cafa0-095e-444e-8521-de22c760b476) | Agentic SDLC, Copilot, enterprise |
| January 19, 2027 | [GitHub Copilot App Hands-On: From Sessions to Pull Requests](https://developer.microsoft.com/en-us/reactor/events/27812/) | Copilot app, pull requests |
| January 19, 2027 | [Your Next User Is an AI Agent](https://developer.microsoft.com/en-us/reactor/events/27850/) | Agents, MCP, Copilot |
| January 27, 2027 | [Get More Done with GitHub Copilot in JetBrains IDEs](https://developer.microsoft.com/en-us/reactor/events/27844/) | JetBrains, agents, policies, cost tracking |
| February 3, 2027 | [Better Together: The GitHub Copilot App and IntelliJ IDEA](https://developer.microsoft.com/en-us/reactor/events/27852/) | Copilot app, IntelliJ, Java |
| February 10, 2027 | [Bicep 102: Scaling Your Infrastructure as Code with Bicep](https://developer.microsoft.com/en-us/reactor/events/27836/) | Actions, Copilot, infrastructure as code |

## In-Person Events

| Date | Event | Location |
|---|---|---|
| December 8, 2026 | [GitHub Agentic Day: Philadelphia](https://github.registration.goldcast.io/events/9977e35e-5b40-42c2-acf5-c3e522296b15) | Malvern, PA |
| December 8, 2026 | [GitHub Universe on the Road: London](https://github.registration.goldcast.io/events/5350e059-cd62-4980-96ea-3a957b981344) (apply to attend) | London, UK |
| December 10, 2026 | [GitHub Universe on the Road: Munich](https://github.registration.goldcast.io/events/bcf4afd7-acee-4c5b-aaf9-480612de389d) (apply to attend) | Munich, Germany |

If your team is in the Philly area, the Agentic Day on December 8 is a hands-on look at the Copilot app, CLI, and coding agents with GitHub and Microsoft folks in the room. The JetBrains session on January 27 is a good one for Java shops.

---

# Deprecations & Migration Notices

• **More Copilot models retire on December 14.** **Claude Fable 5** moves to Fable 5.2, **Claude Haiku 4.5** to Haiku 5.5, **Gemini 3.8 Flash** to Gemini 4 Hydrogen, **Gemini 4 Argon** to Gemini 4 Carbon, **Grok 4.6** to Grok 4.7, and **Kimi K3** is also retiring (no replacement named yet). **MAI-Code-1.1-Flash** follows on **December 18**, and **Claude Opus 4.8 (fast)** was retired November 30. If a workflow, automation, or instruction file pins one of these, switch it now. Keep in mind Fable 5.2's policy is off by default, so turn it on first if that's your replacement. [December 14 notice](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december) | [MAI-Code-1.1-Flash](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december) | [Opus 4.8 (fast)](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026) | [Supported models](https://docs.github.com/copilot/reference/ai-models/supported-models)

• **Targeted organization model rules close on January 12, 2027.** If you used this preview to enable models for specific orgs, GitHub will migrate the rules into per-org model settings and then remove the feature. You can also migrate yourself before then. [Changelog](https://github.blog/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview) | [Docs](https://docs.github.com/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-availability-of-default-models#granting-access-to-enterprise-teams-opt-in-preview)

• **VS Code's Local harness goes away in February 2027.** The Copilot harness has been the default for new sessions since 1.143. If your managed settings still force the Local harness, plan the switch. [Changelog](https://github.blog/changelog/2026-11-16-vs-code-retires-the-local-harness-in-february-2027) | [VS Code 1.146 notes](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness)

• **`pull_request_target` is blocked by default in public repos as of December 2.** Private and internal repos aren't affected. If you maintain public repos that take fork pull requests, check Policy insights for blocked runs. [Changelog](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo) | [Docs](https://docs.github.com/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target)

• **Actions ARM32 support ends December 8.** GitHub-hosted runners stop running ARM32 jobs on Linux and Windows. [Changelog](https://github.blog/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement)

• **OAuth redirect URIs with fragments are rejected starting February 1, 2027.** If an internal GitHub App or OAuth app has a `#` in its callback URL, remove it. [Changelog](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps) | [Docs](https://docs.github.com/enterprise-cloud@latest/apps/creating-github-apps/registering-a-github-app/about-the-user-authorization-callback-url)

---

That's the roundup for November. If you only do one thing before the holidays, take a look at your Copilot code review billing setting before December 30, and if you're on GHES, get to the latest patch. Send me a few times that work and I'll get something on the calendar to walk through either one. Let me know if you have any questions.
