# Amy Platform Technology

Amy is a consumer web platform built to connect account activity, rewards, access routes and learning flows into one clearer user experience.

This repository outlines the public technical approach behind Amy's platform structure. For deeper documentation of the operating systems that power the platform, see [data-flows](https://github.com/amyonbera/data-flows) and [engagement-automation](https://github.com/amyonbera/engagement-automation).

## Platform approach

Amy is designed around a simple principle:

Users should be able to connect, see, understand and act without needing to move across disconnected tools.

The platform is structured to support:

- account dashboards
- activity tracking
- points and rewards
- badges and progress
- partner access routes
- educational flows
- community participation
- clear account connections

## Key platform areas

### Accounts and verification

Amy uses account connections to help users manage their activity, rewards and participation from one place.

This can include wallet connections, verified contact details and optional social connections depending on the user flow.

### Dashboards

Dashboards give users clearer views of their account, activity, positions and available options.

The aim is to reduce friction and make useful information easier to understand.

### Rewards and progress

Amy supports points, badges and progress systems that help users see what they have earned and why it matters.

Rewards should be visible, understandable and connected to real activity.

### Access routes

Amy can support curated routes into partner products, programmes and opportunities.

The goal is to make access clearer without forcing users to dig through scattered information.

### Guidance and education

Amy includes educational and guidance flows to help users understand products before they act.

The focus is practical context, not unnecessary complexity.

## Integration principles

Amy's platform integrations should be:

- useful to the user
- clearly explained
- privacy-conscious
- reliable enough for consumer-facing flows
- designed around visible user benefit

## Technical approach

Amy's technical approach is based on building a practical consumer web product first.

The platform may use third-party services, APIs and automation where they improve the user experience, but the product should remain clear, understandable and controlled from the user's perspective.

Internally, Amy's systems follow several patterns that support reliability and data quality:

- **Staged processing** — data moves through collection, qualification, curation and output stages rather than being published raw.
- **Single-writer discipline** — where a score or status field is used downstream, a single writer produces it and later stages read from the curated output.
- **Scheduled refreshes and incremental updates** — some flows support both full scheduled refreshes and incremental updates for new data.
- **Separated public and internal outputs** — public-facing outputs are distinct from fuller internal review layers.

These patterns are documented in more detail in [data-flows](https://github.com/amyonbera/data-flows) and [engagement-automation](https://github.com/amyonbera/engagement-automation).

## Repository purpose

This repository documents Amy's public platform technology direction, integration approach and system design principles. It does not contain private application code, credentials, internal infrastructure details or sensitive user data.
