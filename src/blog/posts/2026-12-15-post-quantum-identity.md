---
title: "Future-Proof Your Apps Now for Post-Quantum Identity with OIDC"
author: alisa-duncan
by: advocate
communities: [security]
description: "Compare SAML vs OIDC for post-quantum crypto agility, and follow our guide to migrate your apps before quantum threats arrive."
tags: [saml, oidc, sso, identity, authentication, security]
type: awareness
image: post-quantum-identity/social.jpg
---

Quantum computers that can break today's public key cryptography don't exist yet. Governments are planning anyway. In early December 2026, the US National Security Agency (NSA) [told operators of national security systems to accelerate their transition to post-quantum cryptography](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html). In a joint statement, the NSA and two partner agencies said the recent advances "do not present an immediate and widespread threat." So there's no need to panic. There's every reason to plan, though, because your sign-in flow leans on digital signatures, and changing signing keys across every app you run takes a long time.

A tweet about unrotated API keys and a "post-quantum by Friday" deadline captured the mood:

https://twitter.com/i/status/2128566343259828613

Is that this upcoming Friday or last Friday? Are you done yet? ⏳😱 

Jokes aside, the hard part isn't picking an algorithm. It's changing keys in every place that holds a copy. The good news is you can take actionable steps now to prepare for a post-quantum world.

Moving from Security Assertion Markup Language (SAML) to OpenID Connect (OIDC) isn't new advice. We've recommended using OIDC when you can, and [SAML when you must](/blog/2019/07/30/saml-whats-behind-sso/). Now there's a big new reason to migrate, so maybe this is the nudge to make it happen. 

In this post, we'll look at why post-quantum cryptography (PQC) matters for identity, how SAML and OIDC compare, and why we recommend moving to OIDC. Then we'll walk through a migration and close with next steps for app builders, software vendors, and IT admins who configure single sign-on (SSO).

[[toc]]

## Why post-quantum cryptography matters for authentication and identity

Most sign-in security relies on public-key cryptography, such as Rivest-Shamir-Adleman (RSA) and elliptic-curve cryptography. A large enough quantum computer would break both. The National Institute of Standards and Technology (NIST) finalized the first three post-quantum standards in 2024, using algorithms designed to resist quantum computers. You can learn all about [NIST's post-quantum cryptography standards](https://csrc.nist.gov/projects/post-quantum-cryptography) if you want to impress someone at a party. NIST plans to [retire the vulnerable algorithms by 2035](https://csrc.nist.gov/pubs/ir/8547/final), and US national security systems have tighter deadlines.

You may have heard of "harvest now, decrypt later," in which attackers store encrypted traffic today to decrypt it later. That's an encryption problem. Identity has a different one. A sign-in token expires quickly, so there's nothing worth harvesting. The risk is forgery. Your identity provider (IdP) intentionally publishes its public signing key. If a quantum computer can work backward from that public key to the private one, an attacker could mint tokens that every app trusting your IdP accepts.

So what do we do today? The NSA's advice boils down to [knowing where you rely on public key cryptography and being able to swap algorithms later](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html). We call that second part crypto agility, and it's where SAML and OIDC start to look different.

## How SAML and OIDC work for single sign-on (SSO)

Most apps sign users in with one of two protocols. Let's go over them at a high level.

**SAML** is an [XML-based standard from 2005](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html). Your app (the service provider, or SP) sends the user to the IdP. After sign-in, the IdP sends a signed XML assertion back through the user's browser, and the app checks the signature using the IdP's certificate.

**OIDC** is an identity layer on top of OAuth 2.0, and its [core specification finalized in 2014](https://openid.net/specs/openid-connect-core-1_0.html). Your app sends the user to the provider to sign in, then retrieves the signed ID token by calling the provider directly rather than receiving it via a browser redirect. The provider publishes its public keys at a standard URL so that apps can look them up on their own.

Both end with a signed statement about the user. How that statement travels is what matters for PQC.

## The pros and cons of SAML versus OIDC

There are no villains in this protocol story, but there are trade-offs in implementation and in security posture. Okta supports both, and plenty of production systems run on SAML today. Here's the honest scoop.

<!-- omit from toc -->
### SAML pros and cons {.no_toc}

**Pros**: Mature, widely supported across enterprise SaaS, well understood by IT admins, and sometimes the only option for older apps

**Cons**: XML signature handling is tricky to get right, the protocol centers on browser redirects so it's awkward for mobile apps, browser-based apps, and APIs, and each app usually keeps its own copy of your IdP's certificate

<!-- omit from toc -->
### OIDC pros and cons {.no_toc}

**Pros**: Lighter JSON tokens, one protocol for all apps, sign-in and API access on one stack, keys published at a URL, and [certified libraries](https://openid.net/developers/certified-openid-connect-implementations/) for nearly every language

**Cons**: Plenty of options means it's possible to wire things together incorrectly when done manually (always use a vetted and well-maintained library to mitigate this problem), some enterprise apps only offer SAML, and token handling becomes your job

## Why OIDC is the better path to post-quantum identity

Let's be upfront: neither protocol is quantum-safe today. Both typically sign with RSA or elliptic curve keys, and we're all waiting on identity providers, libraries, and apps to support PQC signatures. So the case for OIDC isn't "it's already safe." It's that OIDC gives you more ways to get there with less rework.

--- 

**You may not need PQC signatures for ID tokens** 

When your app gets the ID token directly from the provider, the OIDC spec says Transport Layer Security (TLS) server validation "MAY be used to validate the issuer in place of checking the token signature" ([section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation)). 

[Aaron Parecki](/blog/authors/aaron-parecki) explains what that means for PQC:

{% linkedin "7534695379401891840-5obm" %}

The takeaway: upgrade your TLS to post-quantum algorithms, which you need to do anyway, and you don't have to wait for every token library to learn new signature algorithms. Most SAML deployments can't do this, because the assertion travels through the browser and the signature is the only thing vouching for it.

---

**Key rotation is built in** 

OIDC apps re-fetch the provider's public keys from a published URL. In SAML, someone usually updates each app's certificate manually, unless the app polls the IdP's metadata. When PQC signatures arrive, that's the difference between apps quietly picking up new keys and a scavenger hunt through every admin console.

---

**The algorithm is a setting**

OIDC apps choose their signing algorithm when they register with the provider. Once your provider and library support PQC algorithms, switching is mostly a matter of configuration. The spec's default is RSA-based, so it's worth checking what your apps use today.

You shouldn't treat signing algorithms as one and done; treat them as a setting. Even if you move to a NIST-recommended algorithm today, you might have to change it again. Anthropic recently published research on the math behind two of the NIST algorithms. [Independent cryptographers who reviewed it](https://cirg.org/statements/1/) say it doesn't threaten the standards today, but they still recommend "designing agile systems so that individual schemes can be replaced quickly if the need arises." 

For SAML connections, that means doing the certificate update dance in every app each time guidelines update. We must remain agile, crypto agile that is, to keep up with the latest PQC advances. The algorithm isn't what's future-proof; the protocol is. Algorithms will keep changing, but with OIDC, swapping is a settings change and not a larger-scale implementation process.

---

**Know the fine print** 

The TLS shortcut only covers ID tokens your app fetches directly. Tokens passed through the browser or on to other services still need signature checks, and APIs that verify access tokens on their own still rely on signatures. TLS also has to be post-quantum-safe for server certificates, not just for key exchange.

---

## How to migrate from SAML to OIDC

Good news: nobody's holding you to having this done by last Friday. Here's a path for a typical web app, and you can adapt it to your tech stack.

### Inventory your SAML apps and signing certificates

Start where the NSA suggests: know what you have. For each SAML app, note its owner, its signing certificate and expiration date, and whether it supports OIDC. Then sort the list into apps to migrate now, apps that need a vendor conversation, and apps that stay on SAML for now.

### Map SAML concepts to OIDC terms

Most SAML ideas have an OIDC counterpart. This table helps when you translate configuration:

| SAML | OIDC |
|------|------|
| Identity provider (IdP) | OpenID provider |
| Service provider (SP) | Client (relying party) |
| Metadata XML | Discovery document |
| Signed assertion | ID token |
| Attribute statements | Claims |
| Assertion consumer service URL | Redirect URI |
| Signing certificate | Published public keys |

### Register your OIDC app and replace SAML sign-in

[Register your app as an OIDC client](https://developer.okta.com/docs/guides/create-an-app-integration/openidconnect/main/) in your IdP. The settings are the same across providers: a web application type, the authorization code grant, and your redirect URIs. Redirect URIs are where the provider sends users after sign-in; they replace your SAML assertion consumer service URL.

Then swap the sign-in code in your app. These steps apply to any tech stack:

1. Add a vetted, certified OIDC client library for your language, since it handles the subtle security details for you
2. Point the library at your provider's discovery URL, which replaces importing SAML metadata
3. Replace the route that starts SAML sign-in with one that sends the user to the provider
4. Replace the route that receives the SAML assertion with a callback that requests the ID token directly from the provider
5. Validate the token, then create the user's session the same way you did after a SAML sign-in

Here's how the pieces fit together:

{% img {src: "post-quantum-identity/oidc-sign-in-sequence.svg", alt: "The OIDC authorization code flow: the provider sends the user back to your app with a short-lived code, and your app exchanges it directly with the provider for a signed ID token.", header: "800"} %}

{#
Tweak the diagram on https://mermaid.live/ with the following content
sequenceDiagram
    participant U as User
    participant A as Your app
    participant P as OIDC provider
    U->>A: Opens the app
    A->>U: Redirects to the provider to sign in
    U->>P: Signs in
    P->>U: Redirects back to the app with a short-lived code
    U->>A: Arrives at the callback route with the code
    A->>P: Requests the ID token directly, sending the code
    P->>A: Returns the signed ID token
    A->>U: Signs the user in
#}

Start a sign-in from your app. You should land on your IdP's sign-in page and come back signed in. That's your checkpoint. If you see a redirect URI error, compare the redirect URIs registered with your IdP against the callback route in your app.

### Migrate SAML attributes to OIDC claims

Your SAML attribute statements need homes in OIDC claims. Check that everything your app reads from the old assertion is available in OIDC, and [configure any custom claims](https://support.okta.com/help/s/article/How-to-add-custom-attributes-of-user-profile-as-claims-in-token) in your IdP. Keep the ID token lean, though. Put the essentials, like the user ID and email, in the token, and fetch the rest from your provider's [UserInfo endpoint](/blog/2017/08/01/oidc-primer-part-3/) instead of stuffing every SAML attribute in.

### Cut over from SAML to OIDC in stages

Don't flip everything at once. Put the OIDC login behind a feature flag, test with a small group while keeping SAML active, and migrate users in stages. After a stable stretch, decommission the SAML configuration and delete the old certificate.

Before you ship, confirm these basics:

* Use TLS 1.3 and turn on the post-quantum hybrid key exchange your stack offers, per the [NSA's interim guidance](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
* [Validate the issuer, audience, expiration, and nonce claims](https://developer.okta.com/docs/guides/validate-id-tokens/main/) on every ID token
* Keep your OIDC library up to date so you pick up new algorithms when your IdP supports them

## Next steps for post-quantum identity: builders, vendors, and IT admins

The threat isn't here today, but the migration lead time is. OIDC doesn't make you quantum-safe on its own, but it leaves you with fewer keys to chase and a smoother switch when PQC signatures arrive. Here's where to start, depending on your role:

<table>
<tr>
    <td>Application builders</td>
    <td markdown="span">
      **Migrate the apps you control to OIDC** <br/>
      Start with the walkthrough above, and check which signing algorithm your clients use.
    </td>
</tr>
<tr>
    <td>SaaS vendors</td>
    <td markdown="span">
    **Ship OIDC support in your Okta Integration Network (OIN) listing**<br/>
    You can list apps with OIDC, SAML, or both. With SAML, each customer typically copies their IdP's signing certificate into your app, so when algorithms change, every customer has to update it, and your validation code follows. With OIDC, your app finds each customer's keys on its own, as long as your code refreshes them. This guide to [building and publishing a Cross App Access app in the OIN](/blog/2026/07/06/submit-oin-xaa) covers both paths.
    </td>
</tr>
<tr>
    <td>IT admins and identity teams</td>
    <td markdown="span">
    **Choose OIDC when an app offers both**<br/>
    For SAML-only apps, practice rotating certificates on a schedule to gauge how long it takes, and ask vendors about their PQC roadmap.
    </td>
</tr>
</table>

> **Apply these key takeaways**
> 1. Inventory your SAML apps, including certificates and owners
> 2. Prefer OIDC when you build, publish, or configure apps
> 3. Check which signing algorithm your OIDC clients use
> 4. Upgrade to TLS 1.3 and enable post-quantum hybrid key exchange where available
> 5. Practice key and certificate rotation, and ask your vendors about their PQC plans

If you want a place to try this out, sign up for the [Okta Integrator Free Plan](https://developer.okta.com/signup/) and migrate a sample app first.

## Learn more about post-quantum identity, OIDC, and SAML

I hope you feel ready to start your SAML-to-OIDC plan. If you enjoyed this post, you may like the following:

 * [Okta's path to post-quantum cryptography readiness](https://www.okta.com/blog/identity-security/post-quantum-cryptography-readiness/)
 * [It's Time to Evolve Authentication Security](/blog/2025/08/06/authentication-identity-security)
 * [How Authentication and Authorization Work for SPAs](/blog/2023/04/04/spa-auth-tokens)
 * [Enabling Cross App Access for SAML-Based Resource Apps](/blog/2026/07/03/cross-app-access-saml)
 * [Why Public Key Cryptography Matters](/blog/2019/09/12/why-public-key-cryptography-matters)

Remember to follow us on [LinkedIn](https://www.linkedin.com/company/okta-inc-) and subscribe to our [YouTube](https://www.youtube.com/c/oktadev) for more exciting content. Are you planning for post-quantum identity? Tell us how it's going and what you'd like to see next in the comments below!


