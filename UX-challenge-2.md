### Redesign the "delegation portal" page in Snapshot X UI.

Delegating governance tokens to reliable community contributors is a very common pattern to eliminate “voter apathy”. Snapshot should facilitate this by allowing delegate discovery and bringing delegation activity directly to our platform, either by integrating with other frameworks or eventually building our own.

The goal of this challenge is to create a clear, user-friendly, and visually appealing
page that allows users to discover potential delegates and delegate their voting power directly from a Snapshot space.

### Before you start

- Familiarize yourself with Snapshot X by reading the documentation at [https://docs.snapshotx.xyz/](https://docs.snapshotx.xyz/)
- Explore the current Snapshot X UI at: [https://snapshotx.xyz/](https://snapshotx.xyz/)
- Try the current delegation page: [https://snapshotx.xyz/#/gor:0x5acb7858d0441f618fa25cd81dd1b22d1ed90876/delegates)

### Deliverables

- A high-fidelity wireframe or mockup of the redesigned delegation portal page
- A brief explanation of your design decisions and how they address the goals of the challenge

### Requirements

- The design should be visually appealing and consistent with the overall look and feel of the interface.
- The portal page should be easy to understand and use, with clear instructions and error messages.
- The page should be mobile-friendly and responsive to different screen sizes.
- Portal style: it should look like a discovery page showing the top delegates in card components.
- Delegate cards: delegate data to be shown in cards, similar to what boardroom is using [https://boardroom.io/ens/delegates](https://boardroom.io/ens/delegates) (please don't use their design as a reference, as it is not our target). Data to include in the card:
    - Delegate statement
    - Profile picture
    - ENS/address
    - Voting power (VP)
    - Total delegators from that space
    - Total votes submitted in that space
    - Total proposals raised in that space
    - % of VP w.r.t. total available VP
    - Local button to delegate directly
- Other elements:
    - Search bar to find specific delegates
    - Ability to sort cards, according to e.g.:
        - “Most voting power”
        - “Most delegators”
        - “Most proposals”
        - “Most votes”
    - Global-scope button, where user can click any time to go into the delegate modal with empty forms.
    - Delegation modal: accessible through either the local or global delegate buttons
        - if accessed through local button, then form is pre-filled with delegates address/ENS and space
        - if accessed through global button, address is empty in the form and space filled.

Note: You can use existing design elements from the platform, but feel free to make changes and improvements as needed to meet the requirements of the challenge.

### Resources

Here are the fonts that we are using on the interface:

- Calibre: [Calibre.zip](https://github.com/snapshot-labs/guidebook/files/10731864/Calibre.zip)
- Space Mono: [https://fonts.google.com/specimen/Space+Mono](https://fonts.google.com/specimen/Space+Mono)

Good luck!