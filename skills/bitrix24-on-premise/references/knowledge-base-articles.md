# Knowledge base articles

First identify the editor. The built-in Bitrix24 knowledge base and a Marketplace wiki can expose different commands, article links, storage and permissions. Read the target portal's author guide and inspect the actual folder, editor and publication controls. A documentation MCP describes APIs. It cannot establish that an installed application provides an article API.

## Write for the employee doing the work

- Put a searchable action and an identifying code, when one exists, in the title. Open with the trigger, the person who acts and the result the recipient can check. For each step give the action, the control or record involved and the expected outcome.
- Use second-level headings for stages, short numbered lists for ordered actions and a small table for roles or decisions. In a long article use the editor's contents panel. Check that headings survive import. Use a disclosure for optional background only when the actual editor supports it.
- Use bold for a button label, a decision threshold or an exception that changes the next action. Keep mandatory stop conditions visible. Use meaningful labels and text in addition to color. Check lists and tables in reading view.
- Add relevant search terms in the separate **Tags** field for every article. Reuse the portal's vocabulary, select or create each tag, then reopen and verify the selected chips. Hashtags in body text do not populate this field. If the editor lacks article tags, record the limitation.
- Capture the actual UI for a step that is difficult to find. Crop to the relevant controls, retain enough context to orient the reader, and obscure unrelated people, identifiers, links containing credentials and account details. Point to one control with an arrow, outline or numbered marker. Caption the action and its visible result. Provide alt text where available.
- For a long conceptual article, a generated illustration can explain a sequence or relationship. Use an original neutral brief without private screenshots or production data. Label the image as an illustration. Use a real screenshot for factual interface details. Upload media to the approved internal store and reopen to check rendering and reader access.
- Describe what to do when a check fails, who receives the exception, and what permits work to resume. Preserve approved wording, conditions, names and edition when adapting an existing controlled document.

## Check tables after transfer into WikiAir

- After saving and reopening the draft in the visual editor, compare table row counts and cell contents against the source. A table element with only its header can still exist while body cells and standalone vertical bars appear as paragraphs.
- If that happens, use the editor's **Разметка Markdown** mode. Rebuild only the affected table blocks using the [YFM multiline table syntax](https://diplodoc.com/docs/en/syntax/tables/multiline). Keep each simple row on a single line, surrounded by double vertical bars, with a single vertical bar between cells. Check both columns and every row in preview before saving. Preserve article text, links, images, captions, and settings.
- Reopen in the visual editor and confirm every table row and cell survived, no standalone separators remain, and the draft is still unpublished when publication is outside the task.

## Check HTML blocks and images in WikiAir

- Use the editor's HTML block for layout. In markup mode the block starts with `::: html` and ends with `:::`. Check supported styles and rendering in the installed editor. [WikiAir editor features](https://a1ert.ru/app/wikiair/) and [HTML block syntax](https://yandex.com.tr/support/tracker/en/wysiwyg/html-block).
- Insert internal attachments with the editor's Image control beside the HTML blocks. If an attachment URL works in a native image but fails inside HTML, keep the native image and its caption in the article. Keep the editable HTML and source images for future changes. Avoid copying temporary authenticated download URLs from the rendered page into the source.
- If browser automation cannot use the file chooser, try dropping the local file onto the intended paragraph in the visual editor. Check that WikiAir created an attachment and that the image is in the right place before saving.
- Save and reopen the draft. Check the layout and confirm that every expected image finishes loading beside its matching step and caption. In browser checks, use a positive image width after loading as evidence, then check the displayed size and order. Repeat in the reader view when available.

## Save, approve and publish

1. Search for the code and title before creation, check the folder path and inspect any existing draft. After a timeout, look up the same object before retrying.
2. Save the article in the editor. Record its stable link or ID, edition and destination. Reopen the saved object, check the beginning and end, headings, meaningful emphasis, tags, illustrations and links. For a full-text transfer, compare the normalized contents with the source.
3. Follow the installation's approval mechanism, if applicable. Match the decision to the exact article and edition. A disabled publish button means the current session cannot perform that action. Keep the draft and identify the required role or decision. Applying a status to another system does not release the article.
4. After authorized publication, reopen ordinary reading view, verify the published status, the containing folder and the actual edition. When the task includes employee access, check under the intended reader permissions and report which role was tested.

The local CLI can inspect a DOCX or Markdown source and the proposed tags before transfer. It reports a digest and external link counts. The editor and the receiving identity determine the actual portal state.

Public Bitrix24 documentation for the native editor: [interface and capabilities](https://helpdesk.bitrix24.ru/open/29021358/) and [article formatting](https://helpdesk.bitrix24.ru/open/28991716/).
