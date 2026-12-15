# Fireworksi Release Gates

This document defines the minimum evidence required before Fireworksi presents a feature as available on the live site.

## Current state

The repository currently contains project documentation, but no application source files are present in the default branch. The live site at https://fireworksi.netlify.app/ must therefore be treated as an external deployment until its source is added to this repository and a reproducible local start command is documented.

## Gate 1: Source and reproducibility

- [ ] Application source is committed to this repository.
- [ ] A package manifest or explicit static-site entrypoint is present.
- [ ] Local setup commands are verified on a clean checkout.
- [ ] The deployment source and target branch are recorded.
- [ ] No secrets, private tokens or production-only URLs are committed.

## Gate 2: Core experience

- [ ] Digital fireworks work without requiring an account.
- [ ] Celebration text is handled locally unless the user explicitly chooses sharing.
- [ ] Sound is opt-in and reduced-motion preferences are respected.
- [ ] Share links are not claimed until creation, loading and expiry behaviour are tested.
- [ ] Unavailable features are labelled as Coming soon rather than shown as dead controls.

## Gate 3: Mobile accessibility

- [ ] Layout works at 320px and 360px widths without horizontal scrolling.
- [ ] Keyboard focus is visible and follows a logical order.
- [ ] TalkBack announces page title, controls, status messages and errors.
- [ ] Icon-only controls have accessible names.
- [ ] The first-visit tutorial can be dismissed and replayed.
- [ ] Touch targets are large enough for phone use.
- [ ] Reduced motion is honoured.

## Gate 4: Safety and privacy

- [ ] Physical fireworks content is educational and safety-focused.
- [ ] No instructions for manufacturing, modifying or combining explosive materials are included.
- [ ] External links are labelled before navigation.
- [ ] Celebration messages are not sent to a server without clear user action.
- [ ] Analytics are documented and can be disabled or limited where configured.
- [ ] A user can delete local celebration data.

## Gate 5: Release evidence

Record the following for each release:

- Commit SHA:
- Date:
- Tested URL:
- Device/browser:
- Widths tested:
- TalkBack result:
- Reduced-motion result:
- Network/offline result:
- Privacy review result:
- Known limitations:
- Deployment status: source-only / deployed / verified live

Do not mark a gate complete from a plan alone. Each completed item needs a reproducible test result or a linked issue explaining the remaining blocker.
