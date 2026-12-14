# Gamer Email Project

A project exploring custom email addresses for gamers, creators, and online communities.

The goal is to make memorable addresses such as `you@your-gaming-domain.example` possible, while keeping email reliable, private, and easy to manage.

## Project goals

- Create a recognizable gaming-themed email identity.
- Support real email inboxes, not just decorative addresses.
- Explore custom-domain email hosting and DNS configuration.
- Make it possible to expand to more users if the project grows.
- Document setup, security, and maintenance clearly.

## Planned setup

The project is currently in the planning stage. A possible setup includes:

1. **Domain and DNS:** Register or obtain a domain, then manage its DNS records.
2. **Email hosting:** Choose an email provider that supports the domain and the required number of mailboxes.
3. **Domain verification:** Add the provider's verification records.
4. **Mail delivery:** Configure the exact MX, SPF, DKIM, and DMARC records supplied by the provider.
5. **Testing:** Test sending, receiving, spam handling, and account recovery before inviting other users.

Cloudflare can manage DNS and provide DNS-related security features, but it does not itself provide hosted mailboxes. An email hosting provider is still required.

## Important distinction: inboxes vs. aliases

- **Mailbox:** A separate account with its own login and inbox.
- **Alias or forwarding address:** An additional address that routes messages to another inbox. It may not provide a separate login or independent mailbox.

If this project eventually supports multiple people, the hosting plan must explicitly allow the required number of individual mailboxes.

## Current status

- [x] GitHub repository created
- [x] Initial project documentation added
- [ ] Choose and verify a domain
- [ ] Select an email hosting provider
- [ ] Configure DNS records
- [ ] Test a working mailbox
- [ ] Evaluate multi-user support

## Security and privacy

- Never publish passwords, recovery codes, API keys, or DNS-provider secrets in this repository.
- Use strong, unique passwords and enable multi-factor authentication where available.
- Publish only the DNS records required by the chosen provider.
- Review provider pricing, age requirements, terms, data handling, and mailbox limits before signing up.
- Do not promise users a working inbox until sending and receiving have been tested.

## Contributions

This is an early-stage project. Ideas, documentation improvements, and practical setup notes are welcome.

---

**Status:** Planning  
**Focus:** Custom-domain email for gaming communities
