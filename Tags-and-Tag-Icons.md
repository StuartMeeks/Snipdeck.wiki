# Tags and Tag Icons

**Tags** label your Snips so you can filter them; **tag icons** give those labels a
glyph in the navigation.

## Tagging a Snip

Add tags in the Snip editor's **Tags** field as a comma-separated list (see
[[Creating and Editing Snips]]). Tags are trimmed, de-duplicated, and matched
case-insensitively, so `Ops`, `ops` and ` ops ` are the same tag.

## Filtering by tag

The left pane lists the tags in the current scope — the selected CLI's tags, or every
tag when you're on Home (the **All** scope). Selecting a tag filters the Snip list to
Snips carrying it. Filtering is **one tag at a time**; the **All** entry at the top
clears the filter. Tag selection combines with the title-bar search box.

## Tag icons

By default a tag shows a generic glyph in the navigation. You can assign each tag a
[Segoe Fluent Icon](https://learn.microsoft.com/windows/apps/design/style/segoe-fluent-icons-font)
so it's recognisable at a glance.

![Tags view with the glyph picker](images/tags-icons.png)

Open the **Tags** entry in the left pane footer. For each tag you can:

- click **Choose…** to open the **glyph picker** — a searchable grid of icons; search by
  name (e.g. "Settings") or by code point, and pick one; or
- type an icon **name or code** directly into the field (leave it blank to use the
  default glyph).

Click **Save** to apply. The chosen glyph then appears beside the tag in the left
navigation.

> The glyph picker reads from an editable catalogue (`icon-catalogue.json`) in your data
> folder; you can curate it. See [[Data Storage and Backups]].
