# Novel Tools Wiki

This guide explains how to use Novel Tools from start to finish. It focuses on
the WebOnly workflow and provides detailed steps for reading, editing,
converting, creating, and exporting EPUB/TXT novels.

## 1. What Novel Tools Provides

Novel Tools is an offline-first application for EPUB and TXT workflows. The
available modules are:

| Module | Main use |
| --- | --- |
| EReader | Read books and manage reading progress |
| MDT Editor | Edit EPUB/TXT content |
| Converter | Parse and convert novel layouts |
| EPUB Creation | Build an EPUB from structured book data |
| Story Creator | Manage book metadata and worldbuilding data |
| Info Editor | Edit common EPUB metadata |

Reader settings are stored in browser storage. Story Creator books are stored in
the browser's IndexedDB database. Data remains local to the browser unless you
explicitly export or share a generated file.

## 2. WebOnly Setup

Do not open the application with a `file://` URL. Browsers may block module
imports, locale files, EPUB resources, or other local requests. Start a static
server from the project root and open the HTTP URL instead.

### 2.1 Start a server with Python

1. Open a terminal or command prompt.
2. Change to the directory that contains the project files.
3. Start the server:

   ```bash
   python -m http.server 8080
   ```

4. If `python` is not available on Windows, use:

   ```bash
   py -m http.server 8080
   ```

5. Open `http://localhost:8080/` in a browser.
6. Select the required module from the application home page.
7. Keep the terminal window running while using the application.

To stop the server, return to the terminal and stop the running process.

### 2.2 Use a phone or another local static server

On Android, use SHTTPS, KSWEB, or another static file server:

1. Copy the complete project directory to the device.
2. Set the server root to the directory containing `index.html`.
3. Make sure the server can serve subdirectories such as `app/`, `libs/`,
   `converter/`, and `creator/`.
4. Start the server on its displayed port.
5. Open the displayed localhost URL in the device browser.
6. To access the server from another device, bind it to the local network
   interface and open the host device's LAN IP and port.
7. Keep the directory structure unchanged.

If a page is blank, verify that the server is running, the URL uses `http://`,
and the browser console does not report missing files.

## 3. General Usage Rules

1. Start the WebOnly server before opening the application.
2. Use the language selector to choose the interface language.
3. Import source files through the relevant module instead of editing generated
   files manually.
4. Save changes before switching books or modules.
5. Review the generated output in the EReader before distributing it.
6. Keep backups of important EPUB, TXT, and Creator export files.

## 4. EReader

### 4.1 Open or import a book

1. Open the EReader from the home page.
2. Use the library import/open action.
3. Select an EPUB or TXT file.
4. Wait for parsing to finish.
5. Select the book from the library to open it.

For an EPUB, the reader uses the embedded table of contents when available.
For TXT files, navigation depends on the detected chapter structure.

### 4.2 Navigate a book

1. Open the table of contents.
2. Select a chapter or nested sub-section.
3. Use the previous/next controls to move between chapters or pages.
4. Use single-page or double-page mode when available.
5. Return to the library through the reader navigation control.

### 4.3 Search

1. Open the search control.
2. Enter a word or phrase.
3. Review the result list.
4. Select a result to jump to its location.
5. Clear the search field to return to normal navigation.

### 4.4 Bookmarks and highlights

1. Navigate to the text you want to keep.
2. Use the bookmark action to save the current location.
3. Select text and use the highlight action when text selection is supported.
4. Open the bookmark or highlight list to review saved entries.
5. Remove an entry from the same list when it is no longer needed.

### 4.5 Reading progress

1. Read or navigate until the desired position is saved.
2. Use the progress export action to save reading state.
3. Store the exported progress file safely.
4. On another browser or installation, use progress import.
5. Select the saved progress file and confirm the imported book.

### 4.6 Reader preferences

Use the reader controls to change:

- Theme
- Font or layout settings exposed by the reader
- Single-page or double-page mode
- Responsive/mobile layout
- Basic text-to-speech

Changes are kept in browser storage for the current browser profile.

## 5. MDT Editor

### 5.1 Open content

1. Open MDT Editor.
2. Choose an EPUB or TXT source.
3. Wait for the editor to load the content.
4. Select the chapter or document section to edit.
5. Review the rendered preview before saving.

### 5.2 Edit text

1. Place the cursor in the editor.
2. Add, remove, or revise text.
3. Preserve chapter boundaries and required metadata.
4. Use the preview to verify paragraph and line rendering.
5. Save or export after completing the changes.

### 5.3 Find and replace

1. Open the find/replace panel.
2. Enter the text to find.
3. Enter replacement text when needed.
4. Choose whether to replace the current match or all matches.
5. Review the result before saving.

For patterned replacements, enable regex mode and test the expression on a
small set of matches before applying it globally.

The documented keyboard shortcut for the editor is `Alt + H`.

## 6. Converter

### 6.1 Convert a source file

1. Open Converter.
2. Select the input EPUB or TXT file.
3. Choose the parser or layout version.
4. Configure chapter detection or delimiters.
5. Configure regex rules when the source requires normalization.
6. Start parsing.
7. Review detected chapter titles and content.
8. Correct parser settings and run again if chapter boundaries are wrong.
9. Export to the required EPUB or TXT format.
10. Open the result in EReader and verify the table of contents.

### 6.2 Choose a layout

Use the MDT layout for the corresponding MDT workflow and the public layout
when the target format requires it. Do not change layouts after parsing without
reviewing the complete output, because layout rules affect chapter boundaries,
metadata, and formatting.

### 6.3 Use delimiters and regex

1. Identify a stable delimiter in the source text.
2. Enter the delimiter in the converter configuration.
3. Use regex rules only for patterns that are consistent throughout the source.
4. Preview several early, middle, and late chapters.
5. Export only after checking that no content was removed or duplicated.

## 7. Info Editor

1. Open Info Editor.
2. Select the EPUB file.
3. Edit the available metadata fields:
   - Title
   - Author
   - Category
   - Genre
   - Description
4. Review the values for spelling and formatting.
5. Save or export the updated EPUB.
6. Open the file in EReader to verify the displayed metadata.

## 8. Story Creator

Story Creator is used to build structured books and worldbuilding data before
EPUB export.

### 8.1 Create a book

1. Open Story Creator.
2. Select the create-book action.
3. Enter the title.
4. Enter the author, genres, and description.
5. Add a cover image if required.
6. Save the book.
7. Select the saved book from the Creator library.

### 8.2 Edit book metadata

1. Open the book editor.
2. Change the title, author, genres, description, or cover.
3. Save the changes.
4. Reopen the book to confirm that the values persisted.

### 8.3 Add structured entities

Open the appropriate Creator section and add entities as needed:

- Chapters
- Characters
- Factions
- Realms
- Items
- Item sets
- Abilities
- Skill sets
- Definitions
- Arcs
- Timeline entries
- Relations
- Stats
- Resources
- Currencies
- Effects
- Quests
- Combat stats

For each entity:

1. Enter its name and available metadata.
2. Enter a stable ID when the form supports one.
3. Add tags and description.
4. Add images or formulas only when they belong to the entity.
5. Save the entity.
6. Reopen it and verify the saved values.

### 8.4 Create relationships

1. Create the entities that will be referenced first.
2. Use their stored IDs in item-set, skill-set, relation, definition, stat,
   chapter, or arc selectors.
3. Save the referencing entity.
4. Reopen it and verify that the selected entity name is shown.
5. Resolve missing or duplicate IDs before exporting.

IDs are internal reference keys. Appendix pages resolve them to names and do not
display raw IDs when the referenced entity exists.

### 8.5 Import existing Creator data

1. Use the Creator import action.
2. Select the supported data file.
3. Wait for import and normalization to finish.
4. Open the imported book.
5. Check the book metadata.
6. Check relationships, item sets, skill sets, definitions, and timeline data.
7. Save a backup export before making extensive edits.

Do not edit IndexedDB manually unless you understand the stored schema and have a
backup.

## 9. EPUB Creation and Configuration

### 9.1 Configure an EPUB

1. Select the book to export.
2. Open the EPUB creation configuration.
3. Select the chapters and metadata to include.
4. Enable or disable Appendix sections.
5. Review display settings for system sections.
6. Review Appendix paths.
7. Review grouped item/item-set and ability/skill-set settings.
8. Review custom TOC settings.
9. Save the configuration.

The export pipeline is:

```text
IndexedDB book
  -> normalized book
  -> creation configuration
  -> Appendix/index XHTML
  -> EPUB package
```

Do not rename configured paths after creating custom TOC mappings unless all
affected mappings are updated as well.

### 9.2 Export and verify

1. Start the EPUB export action.
2. Wait until the file is generated.
3. Save the EPUB outside the temporary download location.
4. Open it in EReader.
5. Check the main table of contents.
6. Open `appendix-toc.xhtml` through the Appendix navigation.
7. Test one flat entity, one grouped entity, one group page, and one relation or
   timeline page when those sections exist.
8. Verify images, descriptions, formulas, links, and back-links.

## 10. Wiki-style Appendix

Appendix pages are generated as self-contained XHTML reference pages. They use
semantic HTML and do not require JavaScript in an EPUB reader.

### 10.1 Entity page contents

An entity page may include:

1. Header and entity title
2. Icon or portrait figure
3. Semantic tag list
4. Dynamic information box
5. Paragraph-formatted description
6. Type-specific data
7. Members or abilities
8. Relations and references
9. Optional changes/history
10. Back navigation

Empty sections are omitted.

### 10.2 Items and item sets

For an item:

1. Confirm the item name and description.
2. Add item-set membership using existing item-set references.
3. Add metadata and stat/value fields.
4. Export and open the item page.
5. Confirm that item-set names are shown and links resolve.

For an item set:

1. Create or edit the item set.
2. Assign one or more items.
3. Export the EPUB.
4. Open the item-set page.
5. Confirm that the Members section lists item names as links.

### 10.3 Abilities and skill sets

For an ability:

1. Add the ability name and description.
2. Assign one or more skill sets.
3. Add type, status, effect, or formula fields when available.
4. Export and verify the skill-set names.

For a skill set:

1. Assign abilities to the skill set.
2. Export the EPUB.
3. Confirm that the Abilities section lists linked ability pages.

### 10.4 Characters, factions, and realms

1. Add metadata, tags, images, and descriptions.
2. Create related characters or factions first.
3. Add relations using the stored entity references.
4. Export the EPUB.
5. Open the relation page.
6. Confirm that the related entity name, relation type, intensity, scope, state,
   and description are shown.

### 10.5 Definitions and system data

Definitions preserve codes, formulas, and available references. Formulas are
shown as code rather than ordinary paragraph text.

System Appendix sections can contain:

- Stats
- Resources
- Currencies
- Effects/statuses
- Quests/missions
- Combat stats

System sections are generated only when data exists and the corresponding
display setting is not hidden.

### 10.6 Timeline and change history

Timeline entries are shown as an ordered list. Arc and chapter references are
resolved to stored titles or chapter numbers.

The Changes/History section is shown only when the entity contains a supported
`changes` or `history` array. No change history is generated from timestamps or
invented when no history data exists.

Entity creation and update timestamps are not displayed in Appendix pages.

## 11. Appendix Navigation Guarantees

The export keeps the existing:

- `appendix-toc.xhtml`
- Section index XHTML files
- Grouped Appendix structure
- Item-set and skill-set grouping
- Custom TOC mappings
- Back-links
- Relative path resolution
- `configuration.json`
- Display and hidden-section settings

Reference IDs are resolved to names using the stored entity collections. Missing
references are not replaced with invented names or raw identifiers.

## 12. Localization

Use the language selector before editing or exporting if localized labels are
required. Supported locale resources include Vietnamese, English, Japanese,
Korean, Simplified Chinese, Traditional Chinese, Thai, Indonesian, German,
French, Spanish, Latin, Russian, Dutch, Turkish, and Hindi.

Appendix labels use the `creator.appendix.wiki.*` translation namespace.
Metadata labels use `creator.appendix.wiki.field.*`; unknown fields use a safe
humanized fallback instead of being silently dropped.

## 13. Troubleshooting

### The application is blank

1. Confirm that the server is running.
2. Confirm that the URL begins with `http://` rather than `file://`.
3. Confirm that the server root contains `index.html`.
4. Confirm that `app/` and `libs/` are reachable from the browser.
5. Reload after correcting the server root or URL.

### A book does not appear

1. Confirm that the import operation finished.
2. Refresh the library.
3. Check that the browser is using the same profile where the book was saved.
4. Re-import the source file if the local data was cleared.

### An Appendix link is missing

1. Confirm that the referenced entity exists.
2. Confirm that its stored ID exactly matches the reference.
3. Confirm that the target Appendix section is enabled.
4. Confirm that the configured path was not changed.
5. Export again after correcting the reference.

### A system section is absent

1. Confirm that the relevant system collection contains data.
2. Check `displaySettings`.
3. Make sure the section is not set to hidden.
4. Export again.

### EPUB output is incomplete

1. Reopen the source book in Creator.
2. Check metadata and chapter data.
3. Check Appendix render settings.
4. Check custom TOC mappings.
5. Export again.
6. Verify the EPUB in EReader.

## 14. Recommended Backup Routine

1. Keep the original EPUB/TXT source files.
2. Export important reading progress.
3. Keep a backup of Creator data before large edits.
4. Save generated EPUB files with a versioned filename.
5. Test the exported EPUB before replacing an older copy.

## 15. Quick Workflow

```text
Start a local WebOnly server
  -> Open the application in a browser
  -> Import or create a book
  -> Edit or convert the content
  -> Add structured Creator data
  -> Configure chapters, metadata, and Appendix
  -> Export EPUB/TXT
  -> Open the result in EReader
  -> Verify ToC, links, images, and Appendix pages
```
