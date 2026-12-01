# Fireworksi launch checklist

This checklist is the release gate for the public Fireworksi site. It keeps the product useful, lightweight and honest while the interactive celebration features are still being built.

## Product truth

- [ ] Every visible control works, or is labelled **Coming soon**.
- [ ] Digital fireworks are clearly separated from physical-fireworks education.
- [ ] No page claims that accounts, sharing, analytics, stores or games are live unless they have been tested.
- [ ] First-visit guidance can be replayed and skipped.
- [ ] Sound is opt-in and never starts automatically.

## Safety and content

- [ ] Safety articles use reputable sources and show the publication or review date.
- [ ] Content does not explain how to manufacture, modify or combine explosive materials.
- [ ] Emergency guidance points users to local emergency services and qualified professionals.
- [ ] Images and videos have permission, attribution or a documented licence.
- [ ] Any vendor or directory listing has a review date and a removal contact.

## Privacy

- [ ] Celebration messages are not sent to a server unless the user explicitly chooses sharing.
- [ ] Shared-link data has an expiry or deletion path.
- [ ] No access tokens, private keys or personal contact lists are stored in the repository.
- [ ] Analytics, if added, are documented and can be declined where required.
- [ ] Forms have clear purpose, retention and deletion language.

## Accessibility

- [ ] The page has one clear main heading and logical heading order.
- [ ] All controls have visible labels and usable focus states.
- [ ] The site works with keyboard navigation and Android TalkBack.
- [ ] Reduced motion is respected.
- [ ] Text remains readable with large-text settings and 200% zoom.
- [ ] Fireworks have a non-visual alternative, such as a text summary or static message.

## Performance

- [ ] The first screen works on a lower-powered Android phone over a slow connection.
- [ ] Heavy effects are lazy-loaded and can be disabled.
- [ ] Images are compressed and have width/height attributes.
- [ ] The page remains usable when JavaScript is unavailable or delayed.
- [ ] A production build has no console errors and no broken internal links.

## Release evidence

Record the date, device, browser, connection type and tester initials for each release candidate. Do not mark a checkbox complete from code inspection alone when it requires real device or accessibility testing.
