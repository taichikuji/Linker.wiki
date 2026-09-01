# How to use Linker

Linker lets you create short `go/...` links for websites you use often. Save a
destination once, then open it by typing its shortcut in the address bar or by
clicking it in Linker's shortcut manager.

## Install Linker

Linker works on Chromium-based desktop browsers version 116 or newer, including
Chrome, Brave, Microsoft Edge, Opera, Vivaldi, and compatible Chromium forks.

1. Open your browser's extensions page:
   - Chrome: `chrome://extensions`
   - Brave: `brave://extensions`
   - Edge: `edge://extensions`
2. Turn on **Developer mode**.
3. Choose **Load unpacked** and select the Linker directory.
4. Pin Linker to the browser toolbar from the extensions menu.

Linker does not currently have a Firefox build.

## Create your first shortcut

1. Click the Linker toolbar icon. The shortcut manager opens in the side panel.
2. Open **Add new shortcut**.
3. Enter the website URL in **Destination URL**. When opened from a page, Linker
   pre-fills the active page URL for you.
4. Enter the shortcut name after `go/`. For example, use `gh` for GitHub.
5. Click **Save shortcut**.

You can now type `go/gh` in the address bar and press Enter. Linker redirects it
to the URL you saved. You can also click `go/gh` in the saved-shortcuts list.

Shortcut names are case-insensitive and are stored in lowercase. They may not
contain spaces or URL punctuation. Destination URLs must use `http://` or
`https://`.

## Use a parameterized shortcut

Put `{*}` in a destination URL wherever the value after the shortcut should be
inserted. For example, create a shortcut with:

- **Destination URL:** `https://github.com/taichikuji/Linker/issues/{*}`
- **Default go link to:** `https://github.com/taichikuji/Linker/issues`
- **Shortcut:** `issue`

Now `go/issue/123` opens:

`https://github.com/taichikuji/Linker/issues/123`

The **Default go link to** URL is required for a parameterized shortcut. It is
used when you open `go/issue` without a value, and it is also the URL opened by
the shortcut's button in the manager.

## Manage saved shortcuts

- Use **Search shortcuts** to filter the list by shortcut or destination URL.
- Click a saved shortcut to open it. Parameterized shortcuts open their default
  URL from the manager.
- Use the edit button to change a shortcut, its destination, or its default URL.
- Use the delete button to remove a shortcut. Linker asks you to confirm first.
- Click the Linker toolbar icon again whenever you want to reopen the side panel.

## Back up or move shortcuts

### Export

Click the export button in the shortcut manager. Linker downloads a JSON file
named like `linker-export-YYYY-MM-DD.json`. Keep this file somewhere safe as a
backup or copy it to another computer.

### Import

Click the import button and choose a JSON file. Linker accepts direct shortcuts
in this form:

```json
{
  "gh": "https://github.com/"
}
```

Parameterized shortcuts use an object containing both URLs:

```json
{
  "issue": {
    "url": "https://github.com/taichikuji/Linker/issues/{*}",
    "fallbackUrl": "https://github.com/taichikuji/Linker/issues"
  }
}
```

Importing an existing shortcut replaces it only after you confirm. Invalid
shortcuts are skipped and the manager reports how many were skipped. Linker's
JSON format is compatible with Linkify's shortcut data for supported entries.

## Limits and privacy

Linker stores shortcuts in your browser's sync storage and does not send your
browsing data to an external service. Because the browser applies limits to
sync storage and redirect rules, Linker displays a warning when you approach a
limit and prevents saves or imports that exceed one.

The extension only redirects `http://` and `https://` destinations. It does not
redirect browser-internal pages such as `chrome://` URLs.
