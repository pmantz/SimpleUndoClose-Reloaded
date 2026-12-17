# Privacy Policy for SimpleUndoClose Reloaded

_Last updated: December 17, 2026_

SimpleUndoClose Reloaded is a browser extension that lets you see and reopen recently closed tabs. This policy explains what data the extension handles and how.

## Summary

- The extension does **not** collect, transmit, sell or share any of your data.
- Everything it stores stays in your browser, on your device.
- It makes no network requests, and it has no analytics, tracking or advertising.

## What data the extension stores

To show your recently closed tabs, the extension keeps the following in your browser's local extension storage (`chrome.storage.local`):

- **Closed tabs:** the address (URL), page title and time each tab was closed.
- **Open tabs:** the address and title of your open tabs, so they can be added to the closed-tab list when they close or when the browser shuts down.
- **Settings:** your preferences, such as popup width, items per page, theme, and whether your system uses dark mode (used to pick the toolbar icon).

The extension never reads the content of web pages.

Site icons (favicons) shown in the popup come from your browser's own favicon cache. No request is made to Google or any other service to fetch them.

## How the data is used

The data is used only to show the closed-tab list in the extension's popup and to reopen tabs when you ask. It is never used for any other purpose.

## Sharing

No data is sent to the developer or to any third party. The extension has no server.

## Keeping and deleting your data

- The closed-tab list keeps up to the number of tabs set in the options (1000 by default). Older entries are removed automatically.
- You can delete single entries from the popup, or clear the whole list with the **Clear** button or with **Clear saved tabs** on the options page.
- If you turn off **Save closed tabs on browser close**, the list is cleared every time the browser starts.
- Uninstalling the extension removes all of its stored data.

## Permissions

- **tabs:** to read the address and title of tabs and to reopen closed tabs.
- **storage:** to save the closed-tab list and your settings on your device.
- **favicon:** to show site icons from the browser's own favicon cache.

## Changes to this policy

If this policy changes, the updated version will be published at this same address, with a new "Last updated" date.

## Contact

Questions about this policy can be asked through the project's GitHub issues page.
