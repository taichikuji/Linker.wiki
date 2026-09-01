# How to use Linker

## Description

At this time ( it will update ) it does the following:

### Functionality

#### Add, Search, Delete, Edit _go/link_ shortcuts

You can add, delete, overwrite _go/link_ based URLs! As expected.

There's a search bar at the top, which you can use to search existing entries.

#### Using _go/links_

You can both click on the extension's saved entries to go to the bookmark /
shortcut, or type on your browser `go/<value>` to go whichever entry contains
`<value>`.

For example:

> go/gh --> redirects to --> https://github.com/

#### Dynamic syntax ( cool stuff! )

You can use variables or parameterized values on your go/links! Let me explain;

For example, if the destination URL for `gh` is
`https://github.com/{*}`:

> go/gh/taichikuji/linker --> redirects to --> github.com/**taichikuji/linker**

You can use `{*}` within a destination URL to redirect dynamically to said URL.
This can help speed up a lot your browsing experience!

Another example:

> go/issue/linker --> redirects to --> github.com/taichikuji/issues/**linker**

For the `issue` shortcut, the destination URL would be
`https://github.com/taichikuji/issues/{*}`.

The **Default go link to** URL is required for a parameterized shortcut. It is
used when you open `go/issue` without a value, and it is also the URL opened by
the shortcut's button in the manager.

There's a lot that you can do purely based on this! And none is hardcoded, so
you can customize this behaviour to your liking!

### Import and export

You can export your database for sharing with another computer, or if you are
going to reset your PC... Whatever you want to do. This allows you to
essentially make a backup of your current state of the Linker Database.

It follows the same JSON nomenclature for exporting/importing as
[Linkify](https://chromewebstore.google.com/detail/linkify/gojgbkejhelijlkgpmlbbkklljgmfljj),
hence it is directly compatible ( for now! ) and you can migrate easily to
Linker if you want.

The export button downloads a JSON file named like
`linker-export-YYYY-MM-DD.json`. When importing, existing shortcuts are only
replaced after you confirm. Invalid shortcuts are skipped and the manager
reports how many were skipped.

### Permissions and privacy

Linker stores shortcuts in browser sync storage and does not send browsing data
to an external service. The all-sites permission lets its local redirect rules
recognize `go/<shortcut>` when the browser turns that text into a web request or
search query.

Because the browser applies limits to sync storage and redirect rules, Linker
displays a warning when you approach a limit and prevents saves or imports that
exceed one.

The extension only redirects `http://` and `https://` destinations. It does not
redirect browser-internal pages such as `chrome://` URLs.

---

That's it for now. As you can see it is minimal, but I will continue to work on
it as it goes on. This is by design, just like
[Stasher](https://github.com/taichikuji/Stasher/).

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
