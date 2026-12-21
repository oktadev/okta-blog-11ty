---
title: "Okta Developer Connect Bengaluru 2026 Recap"
author: akanksha-bhasin
by: advocate
communities: [security, javascript]
description: "A recap of Okta Developer Connect Bengaluru 2026, where developers explored why identity is the missing control plane for AI agents."
tags: [ai, agentic-ai, xaa, mcp, oauth, identity]
image: okta-developer-connect-bengaluru-2026-recap/social.jpg
type: awareness
---

"A key that never expires is a breach with a delayed start date."

That line from the opening keynote captured why more than 120 developers, architects, AI engineers, and security practitioners spent an afternoon with us at **[Okta Developer Connect Bengaluru](https://luma.com/2mgw9sne)** on November 4. Okta Developer Connect is our in-person event series for people who build with identity, and this second Bengaluru edition drew more than 1,000 registrations. AI was already part of the job for most of the room: more than nine in ten attendees we surveyed told us they use it in their work. They came with the same question: how do you give AI agents the access they need without losing control of what they do? The theme of the day, **Identity as the Control Plane for AI Agents**, was our answer.

## Security is the new bottleneck for AI agents

The keynote opened by asking the room to keep their hands up as each line applied to them: an agent, script, or copilot running right now, with an API key sitting in an environment file, that never expires, and whose owner no one is sure of. It's a familiar picture for anyone shipping AI today. Agents now write code, call APIs, and connect to Model Context Protocol (MCP) servers faster than teams can review and secure them. The bottleneck has moved from building to securing, and most teams have no single place to see which agents exist, what they can reach, or what they're doing.

The argument that ran through the day was that identity is that missing control plane. An agent that acts with credentials is an identity, and, like any identity, it needs an owner, short-lived and scoped access, and an auditable record of every action, built on open standards such as OAuth and OpenID Connect (OIDC). The **[Blueprint for the Secure Agentic Enterprise](https://blueprintalliance.ai)**, an open, vendor-neutral reference architecture, turns that into four questions every team should be able to answer about its agents: where are they, what can they do, what are they doing, and how do I respond? Those questions became the thread connecting every session that followed.

## Building the identity control plane for AI agents

The technical sessions moved from the problem to the protocols that address it. The first showed why agents can't safely run on borrowed authority, from human credentials and shared service accounts to long-lived API keys, and how **[registering each agent as its own principal](/docs/guides/xaa-agent-to-app/main/)**, with an owner and access that never exceeds the owner's, keeps every action traceable to both the agent and the user.

The next focused on access between applications. Today, most connections an agent makes depend on a user clicking "Allow" on a consent screen, which leaves behind approvals people don't fully understand and connections IT can't see or revoke. **[Cross App Access (XAA)](/blog/2025/06/23/enterprise-ai)** moves that decision to the enterprise identity provider (IdP): after the user signs in with single sign-on (SSO), the requesting app asks the IdP for an Identity Assertion JWT Authorization Grant (ID-JAG), a short-lived signed JSON Web Token (JWT) that the IdP issues only if admin policy allows the connection. The result is no consent screens, no static keys, and a delegation chain that records the user, the agent, and the approved scopes.

From there, the sessions brought the same pattern to MCP, where the problem multiplies, because every remote MCP server is its own OAuth protected resource. With the **[Enterprise-Managed Authorization](https://github.com/modelcontextprotocol/ext-auth)** extension, a user signs in once, and the MCP client gets a scoped token for each server through the IdP. We walked through the **[TypeScript MCP SDK tutorial](/blog/2026/10/09/typescript-mcp-sdk-cross-app-access)** end-to-end, and attendees then ran the complete flow themselves on **[xaa.dev](/blog/2026/01/20/xaa-dev-playground)**, exchanging a token for an ID-JAG and calling an API and an MCP server from their own laptops.

<div style="max-width: 800px; margin: 0 auto;">{% img {src: "okta-developer-connect-bengaluru-2026-recap/sessions-collage-odc-blr.jpg", alt: "A collage of sessions from Okta Developer Connect Bengaluru 2026, including the keynote, technical talks, live demos, and the closing panel", widths: [800, 1600], sizes: "(max-width: 800px) 100vw, 800px"} %}</div>

The afternoon also covered what happens after an agent connects. The team behind the **[Okta Managed MCP Server](/docs/concepts/mcp-server/)** shared a lesson every MCP builder can use: MCP is not REST with a new name, because the tool list is part of the model's prompt on every turn. A server designed for a language model needs fewer, better-scoped tools than one designed for a REST client. Independent software vendors (ISVs) learned how to bring XAA integrations to customers through the **[Okta Integration Network](/blog/2026/07/06/submit-oin-xaa)**. The final technical session introduced **[Agent Gateway](https://www.okta.com/products/govern-ai-agent-identity/)** in Okta for AI Agents, which closes the loop at runtime by checking every agent tool call against policy and recording which agent acted, on whose behalf, and under what authority.

## Taking AI agents to production: insights from the closing panel

A closing panel of Okta leaders brought the technical thread back to the decisions teams face as agents move into production. Coding agents are already there, while agent identity and security remain problems the industry is solving together. The panel's view was that AI hasn't changed what matters most: enterprise-ready fundamentals such as SSO, lifecycle management, and the ability to detect and shut down threats. When the audience asked whether centralizing authorization creates a single point of compromise, the panel answered that governed, auditable policies reduce risk compared with thousands of individual consent decisions. Strong defaults, like phishing-resistant multi-factor authentication (MFA) for administrator access, reduce that risk further.

<div style="max-width: 800px; margin: 0 auto;">{% img {src: "okta-developer-connect-bengaluru-2026-recap/panel-odc-blr.jpg", alt: "The closing AI agents panel at Okta Developer Connect Bengaluru 2026, with panelists seated in front of the audience", widths: [800, 1600], sizes: "(max-width: 800px) 100vw, 800px"} %}</div>

## What attendees told us

Throughout the event, attendees shared how they work through a short, conversational AI Interview and contributed insights through hands-on Design and Research activities. AI agents and Cross App Access were the most popular starting point for what developers plan to build with Okta next. Their biggest friction points matched the day's agenda closely: delegated (on-behalf-of) access, authorization for sub-agents, and fine-grained permissions. They also asked for governance built in from the start, including least privilege, human-in-the-loop approvals, complete audit trails, and a reliable way to stop an agent. Above all, they asked for more ways to learn by building, through hands-on labs, runnable samples, and sandboxes, and that feedback is already shaping what we build and publish next.

<div style="max-width: 800px; margin: 0 auto;">{% img {src: "okta-developer-connect-bengaluru-2026-recap/feedback-odc-blr.jpg", alt: "The hosts invite attendees to share feedback through the AI Interview at feedback.okta.dev", widths: [800, 1600], sizes: "(max-width: 800px) 100vw, 800px"} %}</div>

## Key takeaways and resources to keep building

Attendees left with more than slides. They had a framework for reviewing any agent design in the Blueprint's four questions, a standards-based way to replace consent screens and static keys with Cross App Access, design principles for MCP servers that language models can use well, and hands-on experience running the full flow themselves. Many stayed well after the closing remarks to work through their own use cases with Okta engineers, product managers, designers, researchers, and developer advocates. The questions we heard had moved from "what does AI mean for identity?" to "how do I put agent identity, delegated authorization, and runtime governance into production?"

<div style="max-width: 800px; margin: 0 auto;">{% img {src: "okta-developer-connect-bengaluru-2026-recap/audience-odc-blr.jpg", alt: "A full room of attendees at Okta Developer Connect Bengaluru 2026", widths: [800, 1600], sizes: "(max-width: 800px) 100vw, 800px"} %}</div>

If you missed the event, here's how to follow the same path:

- Learn the concepts in the **[Cross App Access documentation](https://help.okta.com/oie/en-us/content/topics/apps/apps-cross-app-access.htm)**
- Run the complete flow in the **[xaa.dev](https://xaa.dev)** playground
- Register an agent with the **[agent-to-app guide](/docs/guides/xaa-agent-to-app/main/)**
- Build it yourself with the **[TypeScript MCP SDK tutorial](/blog/2026/10/09/typescript-mcp-sdk-cross-app-access)**
- Explore **[Okta for AI Agents](https://www.okta.com/products/govern-ai-agent-identity/)** and its **[documentation](https://help.okta.com/oie/en-us/content/topics/ai-agents/ai-agents-home.htm)**
- Sign up for an **[Okta Integrator Free Plan](https://developer.okta.com/signup/)** org to build and test your own integrations

Thank you to our speakers, our volunteers, and everyone who joined us in Bengaluru.

How is your team approaching identity for AI agents? Share your questions and experiences in the comments below, and follow us on [LinkedIn](https://www.linkedin.com/company/okta-inc-/) and [YouTube](https://www.youtube.com/c/OktaDev/) for new tutorials, videos, and upcoming events.