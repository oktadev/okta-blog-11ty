---
title: "Prepare for Post-Quantum Identity: Move from SAML to OIDC"
author: alisa-duncan
by: advocate
communities: [security]
description: "Quantum computing puts today's signature algorithms at risk. Compare SAML and OIDC, and learn how to migrate your apps from SAML to OIDC."
tags: [saml, oidc, sso, identity, authentication, security]
type: awareness
---

Quantum computers capable of breaking today's public key cryptography don't exist yet. That hasn't stopped governments from setting deadlines. In early December 2026, the US National Security Agency (NSA) [told operators of national security systems to speed up their move to post-quantum cryptography](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html). In the same breath, the NSA, the Office of the National Cyber Director, and the Cybersecurity and Infrastructure Security Agency (CISA) said the recent advances "do not present an immediate and widespread threat." So there's no need to panic. There is every reason to plan, though, because your sign-in flows lean on digital signatures, and changing signing keys across every app you run takes a long time.

A tweet that made the rounds captured the mood:

https://twitter.com/i/status/2128566343259828613

Nobody's holding you to Friday, but the joke lands because the hard part isn't picking an algorithm. It's changing keys in every place that holds a copy.

In this post, we'll look at why post-quantum cryptography (PQC) matters for authentication and identity, how Security Assertion Markup Language (SAML) and OpenID Connect (OIDC) compare, and why OIDC leaves you in a better position. Then we'll walk through migrating a SAML app to OIDC and close with what to do next, based on whether you build apps, publish apps for other companies to use, or configure single sign-on (SSO) for your organization.

[[toc]]

## Why quantum computing matters for authentication and identity

Public key cryptography, such as Rivest-Shamir-Adleman (RSA) and the Elliptic Curve Digital Signature Algorithm (ECDSA), relies on math problems that are hard for classical computers. A large enough quantum computer would solve them quickly. The National Institute of Standards and Technology (NIST) finalized replacement algorithms in August 2024. The Federal Information Processing Standards (FIPS) include [FIPS 203 (ML-KEM)](https://csrc.nist.gov/projects/post-quantum-cryptography) for key establishment, plus FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) for digital signatures. Those names stand for Module-Lattice-Based Key-Encapsulation Mechanism, Module-Lattice-Based Digital Signature Algorithm, and Stateless Hash-Based Digital Signature Algorithm, in case you want to impress someone at a party.

The deadlines are already on the calendar. NIST's [transition report (IR 8547)](https://csrc.nist.gov/pubs/ir/8547/final) deprecates quantum-vulnerable algorithms and removes them from NIST standards by 2035, with high-risk systems moving much earlier. For US national security systems, the schedule is tighter: [new commercial systems must support quantum-resistant algorithms starting in 2027, and the NSA phases out legacy systems that can't by 2030](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html).

You may have heard of "harvest now, decrypt later," where attackers store encrypted traffic today and decrypt it once they can. That's an encryption problem. Authentication has a different one. An assertion or ID token expires quickly, so there's nothing worth harvesting. The risk is forgery. Your identity provider (IdP) publishes its public signing key by design, in SAML metadata or an OIDC JSON Web Key Set (JWKS). If a quantum computer can derive the private key from the public one, an attacker can mint tokens that every app trusting your IdP accepts.

So what do we do today? The NSA's guidance boils down to two things: [inventory where you rely on public key cryptography, and design systems so you can swap algorithms later](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html). That second idea has a name, crypto agility, and it's where the SAML versus OIDC conversation gets interesting.

## SAML and OIDC at a glance

Most apps authenticate users with one of two protocols. Let's meet them.

**SAML** is an XML-based standard that [OASIS approved in 2005](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html). In the common web browser flow, the app (the service provider, or SP) redirects the user to the IdP. After the user signs in, the IdP sends a signed XML assertion back through the user's browser to the app's assertion consumer service (ACS) URL. The app verifies the signature using the certificate from the IdP's metadata and signs the user in.

**OIDC** is an identity layer on top of OAuth 2.0, and its [core specification became final in 2014](https://openid.net/specs/openid-connect-core-1_0.html). The app (the client, also called the relying party) redirects the user to the OpenID provider. With the authorization code flow and Proof Key for Code Exchange (PKCE), the provider sends the browser back with a short-lived code. The app then exchanges that code at the provider's token endpoint, over a direct server-to-server connection, for an ID token and an access token. The ID token is a signed JSON Web Token (JWT). The app finds everything it needs, including the JWKS location, in a discovery document at `/.well-known/openid-configuration`.

Both protocols have the same shape: redirect, authenticate, return a signed statement about the user. The differences in how that statement travels matter a lot for PQC.

## Pros and cons of SAML and OIDC

Neither protocol is a villain. Okta supports both, and plenty of production systems run happily on SAML today. Let's look at the tradeoffs honestly.

<!-- omit from toc -->
### SAML {.no_toc}

**Pros**: Mature and widely supported across enterprise SaaS, well understood by IT admins, and often the only option for older apps

**Cons**: XML parsing and signature validation are tricky to implement correctly. The protocol centers on browser redirects, so it's awkward for mobile apps, single-page apps, and APIs. There's no standard story for API access tokens. Each SP holds its own copy of your IdP's signing certificate, usually uploaded by hand.

<!-- omit from toc -->
### OIDC {.no_toc}

**Pros**: JSON and JWTs are lighter than XML, one protocol covers web, mobile, single-page, and server apps, and it sits on OAuth 2.0 so authentication and API authorization share one stack. Discovery and JWKS automate key distribution. Mature, [certified libraries](https://openid.net/developers/certified-openid-connect-implementations/) exist for nearly every language.

**Cons**: The specs leave room for options, so it's possible to wire things together incorrectly. That's the reason we recommend a vetted client library. Some enterprise apps only offer SAML, and token handling, such as storage and lifetimes, becomes your job.

## Why OIDC is better positioned for post-quantum

I want to be upfront about one thing. Today, neither protocol is quantum-safe. SAML assertions and OIDC ID tokens are both typically signed with RSA or ECDSA. Waiting on your IdP, your libraries, and every app to support PQC signatures is the norm for both. So the case for OIDC isn't "it's already safe." It's "it gives you more ways to get safe, with less rework."

**You may not need PQC signatures for ID tokens at all.** The OIDC Core spec, in [section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation), says that when a client receives the ID token directly from the token endpoint, TLS server validation "MAY be used to validate the issuer in place of checking the token signature." The same section says the client "MUST validate the signature of all other ID Tokens." [Aaron Parecki points out](https://www.linkedin.com/posts/aaronparecki_how-do-we-make-our-id-tokens-post-quantum-share-7534695379401891840-5obm/) what that means for PQC. Use the authorization code flow with PKCE, update your Transport Layer Security (TLS) stack to PQC algorithms – which you need to do anyway – and your ID token's protection can ride on TLS. You don't have to wait for every JWT library to learn new signature algorithms. Most SAML deployments don't have this option. They use the HTTP POST binding, where the assertion travels through the browser and the signature is the only thing vouching for it. SAML does define an artifact binding that resolves the assertion over a back channel, but it's far less common.

**Key rotation comes with the protocol.** When a SAML IdP rotates its signing certificate, someone usually updates every SP, unless the SP polls the IdP's metadata. When an OIDC provider rotates keys, clients re-fetch the JWKS. Moving to PQC signatures eventually means changing keys everywhere, and that's far less painful when apps pick up new keys on their own.

**The ecosystem is moving.** OIDC lets each client choose its ID token signing algorithm when it registers, using the `id_token_signed_response_alg` parameter. The spec's default is RS256, which is quantum-vulnerable, so moving to a PQC algorithm becomes a configuration and library question, not a protocol redesign. The OpenID Connect working group has also published an [implementer's guide for token hash algorithms](https://self-issued.info/?p=2889) that covers hash choices for ML-DSA signatures.

**OAuth keeps adding layers.** OIDC sits on OAuth 2.0, where identity security hardening keeps shipping. [DPoP](/blog/2024/09/05/dpop-oauth) (Demonstrating Proof of Possession) limits the value of a stolen access token, [step-up authentication](/blog/2024/03/12/stepup-authentication) lets an API demand a stronger sign-in, [CIBA](/blog/2025/07/31/okta-ciba) (Client-Initiated Backchannel Authentication) starts authentication on a separate device the user holds, and Pushed Authorization Requests (PAR) send request details over TLS instead of through the browser. None of these are quantum fixes. They close attack classes that stay open after quantum computers arrive, and PAR leans on the TLS layer you're already upgrading. SAML 2.0 can request a stronger sign-in, but it has nothing equivalent for API calls, and it has been stable since 2005.

This isn't a free pass, so let's be fair about the caveats:

* The shortcut only covers ID tokens received from the token endpoint. Tokens that pass through the browser, or that you validate offline, still need signature checks.
* Access tokens issued as JWTs, which your APIs validate on their own, still rely on signatures, unless your APIs ask the authorization server through [token introspection](https://www.rfc-editor.org/rfc/rfc7662), which moves that trust onto TLS too
* TLS has to be post-quantum safe for server authentication too, not only for key exchange, which depends on certificate chains catching up
* You still validate `iss`, `aud`, `exp`, and `nonce`. Skipping a signature check doesn't mean skipping the claims.

## Migrate from SAML to OIDC

Ready to move? Here's a path that works for a typical web app. You'll adapt the details to your stack.

### Inventory your SAML apps

NSA's first recommendation is also your first task. List every app that federates with your IdP and capture, for each one:

* The protocol and the entity ID
* The ACS URL, NameID format, and attribute mappings
* The signing certificate and its expiration date
* The app owner
* Whether the app or its library supports OIDC

Sort the list into apps you'll migrate now, apps that need a vendor conversation, and apps that must stay on SAML for the time being.

### Map SAML concepts to OIDC

Most SAML ideas have a direct OIDC counterpart. This table helps when you translate configuration:

| SAML | OIDC |
|------|------|
| Identity provider (IdP) | OpenID provider |
| Service provider (SP) | Client (relying party) |
| Metadata XML | Discovery document |
| Signed assertion | ID token (JWT) |
| NameID | `sub` claim |
| Attribute statements | Claims |
| ACS URL | Redirect URI |
| Signing certificate | JWKS |
| Single Logout | RP-initiated logout |

### Create an OIDC app integration

Next, register your app as an OIDC client in your IdP. The settings are the same across providers: a web (confidential) application type, the authorization code grant with PKCE, and your redirect URIs. In our sketch, the sign-in redirect URI is `http://localhost:3000/auth/callback` and the sign-out redirect URI is `http://localhost:3000`.

Keep the client ID, client secret, and issuer handy. Add them to a `.env` file in your app:

```shell
ISSUER=https://idp.example.com
CLIENT_ID=<your-client-id>
CLIENT_SECRET=<your-client-secret>
SESSION_SECRET=<a-long-random-string>
```

### Replace the SAML handler with an OIDC login

In your app, you probably have a SAML library and a route that receives the POSTed assertion at the ACS URL. We'll replace that with two routes. The `/login` route sends the user to the IdP, and the `/auth/callback` route handles the code exchange. Use a vetted, certified OIDC client library for your language, since it handles the subtle parts, like PKCE and claim validation, so you don't have to write them yourself. The snippets below use JavaScript with Express and openid-client purely as an illustration. Your stack differs, but the shape stays the same: discover the provider, redirect with PKCE, exchange the code, and validate the claims.

First, set up the app and read the provider's discovery document. This replaces importing SAML metadata:

```javascript
import express from 'express';
import session from 'express-session';
import * as client from 'openid-client';

const BASE_URL = 'http://localhost:3000';
const REDIRECT_URI = `${BASE_URL}/auth/callback`;

const app = express();
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
}));

const config = await client.discovery(
  new URL(process.env.ISSUER),
  process.env.CLIENT_ID,
  process.env.CLIENT_SECRET,
);
```

Next, add the login route. It generates a PKCE verifier, `state`, and `nonce`, saves them in the session, and redirects the user:

```javascript
app.get('/login', async (req, res) => {
  const verifier = client.randomPKCECodeVerifier();
  req.session.pkceVerifier = verifier;
  req.session.state = client.randomState();
  req.session.nonce = client.randomNonce();

  const url = client.buildAuthorizationUrl(config, {
    redirect_uri: REDIRECT_URI,
    scope: 'openid email profile',
    state: req.session.state,
    nonce: req.session.nonce,
    code_challenge: await client.calculatePKCECodeChallenge(verifier),
    code_challenge_method: 'S256',
  });

  res.redirect(url.href);
});
```

Finally, add the callback route. It trades the code for tokens over the back channel and checks `state` and `nonce` along the way:

```javascript
app.get('/auth/callback', async (req, res) => {
  const tokens = await client.authorizationCodeGrant(
    config,
    new URL(req.originalUrl, BASE_URL),
    {
      pkceCodeVerifier: req.session.pkceVerifier,
      expectedState: req.session.state,
      expectedNonce: req.session.nonce,
    },
  );

  const claims = tokens.claims();
  req.session.user = { id: claims.sub, email: claims.email };
  res.redirect('/');
});

app.listen(3000);
```

Run your app and start the login route (`http://localhost:3000/login` in our sketch). You should land on your IdP's sign-in page and come back to your app with a signed-in user. That's your checkpoint. If you see a redirect URI error, compare the redirect URIs registered with your IdP against `REDIRECT_URI`.

### Map attributes to claims

Your SAML attribute statements need homes in OIDC claims. Standard claims like `email` and `name` come with the `email` and `profile` scopes. For anything custom, such as group membership, configure a claim in your IdP and request the matching scope. Compare what your app reads from the old assertion with the claims in the ID token and close any gaps before you cut over.

### Run both, then cut over

Don't flip everything at once. Put the OIDC login behind a feature flag or a separate route, and test with a small group while SAML stays active. Once the results match, move users over in stages, and watch your IdP logs for failed sign-ins. After a stable period, decommission the SAML configuration and delete the old certificate from the app.

Before you ship, confirm these hardening basics:

* Use TLS 1.3 and turn on the post-quantum hybrid key exchange your TLS stack offers, per the [NSA's interim guidance](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
* Validate `iss`, `aud`, `exp`, and `nonce` on every ID token
* Check which signing algorithm each client registers, since RS256 is the default
* Keep your OIDC library up to date, so you pick up new algorithms when your IdP supports them

## What if you can't move yet?

Some apps, especially third-party SaaS, only speak SAML. For those, practice certificate rotation before you need it by rotating on a schedule and measuring how long it takes. Ask vendors about their PQC roadmap and write the answer into renewals. Then migrate everything else, so the SAML list that needs attention is short.

## Start preparing for post-quantum identity

The threat isn't here today, but the migration lead time is. OIDC doesn't make you quantum-safe on its own, and it won't remove the work of upgrading TLS and tracking your IdP's PQC support. It does give you a route that depends less on every app updating its signature code, plus built-in key rotation that makes the eventual switch less painful. What you do next depends on where you sit.

### If you build apps for your workforce or business customers

Migrate the apps you control. Start with the walkthrough above, and check which signing algorithm each of your OIDC clients uses.

### If you publish apps to the Okta Integration Network

Independent software vendors (ISVs) can list apps in the Okta Integration Network (OIN) with OIDC, SAML, or both. Ship OIDC. With SAML, each customer typically copies their IdP's signing certificate into your app, so when algorithms change, every customer has to update it and your validation code has to follow. With OIDC, your app discovers each customer's keys through their JWKS and refreshes them, as long as your code handles key rotation by key ID. This guide to [building and publishing a Cross App Access app in the OIN](/blog/2026/07/06/submit-oin-xaa) shows the OIDC and SAML paths side by side.

### If you configure SSO for your organization

When an app offers both protocols, choose OIDC. For SAML-only apps, follow the advice in the previous section.

> **Apply these key takeaways**
> 1. Inventory every SAML app, including its signing certificate and owner
> 2. Prefer OIDC with the authorization code flow and PKCE when you build, publish, or configure apps
> 3. Check which signing algorithm each OIDC client uses, since RS256 is the spec default
> 4. Upgrade to TLS 1.3 and enable post-quantum hybrid key exchange where available
> 5. Practice key and certificate rotation so your team is ready when PQC signatures arrive
> 6. Ask your IdP and SaaS vendors about their PQC plans

If you want a place to try this out, sign up for the [Okta Integrator Free Plan](https://developer.okta.com/signup/) and migrate a sample app first.

## Learn more about OIDC, SAML, and identity security

I hope you feel ready to start your SAML-to-OIDC plan. If you enjoyed this post, you may like the following:

 * [It's Time to Evolve Authentication Security](/blog/2025/08/06/authentication-identity-security)
 * [How Authentication and Authorization Work for SPAs](/blog/2023/04/04/spa-auth-tokens)
 * [Enabling Cross App Access for SAML-Based Resource Apps](/blog/2026/07/03/cross-app-access-saml)
 * [Why Public Key Cryptography Matters](/blog/2019/09/12/why-public-key-cryptography-matters)

Remember to follow us on [LinkedIn](https://www.linkedin.com/company/oktadev) and subscribe to our [YouTube](https://www.youtube.com/c/oktadev) for more exciting content. Are you planning for post-quantum identity? Tell us how it's going and what you'd like to see next in the comments below!
