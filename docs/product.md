# Product rules

What paliturka does for its users. `CLAUDE.md` links here; read this file before planning or building a product feature.

## Product

- **Sign up / sign in:** registration is open to anyone, with a storage quota per user. Email and password (at least 8 characters); sign up requires accepting the terms and privacy policy. Google sign-in comes later.
- **Links in emails:** the verification link is valid for 24 hours, the password reset link for 1 hour; each works once and can be resent after 60 seconds. The reset request does not reveal whether an account exists. After setting a new password the user is signed in.
- **Account:** email must be verified before uploading books; until then the user can read and browse the library. Users can delete their account, which removes their books, annotations, bookmarks and progress. Deletion asks for the password and a confirmation, happens immediately and sends a confirmation email. Privacy policy and terms are public pages.
- **Access:** books are visible only to their owner. Files cannot be shared.
- **Home (`/`):** a public landing page. It briefly says what paliturka is and who it is for, shows contact details and links to sign up, sign in, the privacy policy and the terms. A signed-in user who opens `/` is redirected to the library page.
- **Library page:** where the user goes after signing in. A new user with no books sees an empty state inviting them to add a book.
- **Upload:** one book at a time.
- **Library:** search by title and author, sort (recently opened, recently added, title, author), filter by status with counts, a storage meter, delete a book (removes the file, annotations and progress; asks for confirmation, no undo) and download the original EPUB. Covers come from the EPUB; a generated cover is shown when the EPUB has none. Editing book metadata is not in v1.
- **Duplicates:** checked during upload, before the book is saved. If the file content matches a book already in that user's library (compared by hash), a message explains this and offers two buttons: cancel, which does not upload the book, and continue, which uploads the duplicate.
- **Book page:** short summary (or a message that none was found), reading status (`unread`, `reading` with %, `read`), a button to continue reading, the list of annotations and the user's comments.
- **Book comments:** the user can add, edit and delete their own comments on a book, up to 5,000 characters each. Formatting: bold, italic, list, quote, link. They are stored as Markdown and are visible only to that user.
- **Deleting notes:** deleting an annotation or a comment asks for confirmation and can be undone for 5 seconds.
- **Summaries:** taken from the EPUB metadata first, then from Open Library or Google Books. A summary may be missing, especially for Ukrainian books. No LLM generation.
- **Reader:** books are read inside paliturka. Progress and the reading position are saved automatically, and the book opens where the user stopped. Reader settings are saved in the account: text size, font, spacing, column width, page (light, sepia or dark), pages or scroll mode, and reset.
- **Status:** changes with progress (`reading` once opened, `read` once progress reaches 98%). At the end the reader shows a card that sets `read` and lets the user undo it. The user can also set the status by hand.
- **Bookmarks:** added and removed from the selection toolbar in the reader, listed there with chapter, approximate page and date. A bookmark is a place to jump to, not the reading position.
- **Annotations:** created by selecting text in the reader. Each one is a quote from the book and links to its location there. The quote text cannot be edited, but the user can move the annotation to another type, which changes its color, and add one comment to it: their own thought, remark or review. The comment has the same formatting as book comments, is stored as Markdown and can be edited and deleted. Users can delete annotations, filter them by color and export them to a Markdown file (`<title-slug>-notes.md`), which includes all annotations grouped by type, their comments and the book comments.
- **Languages:** English and Ukrainian. Locale codes are `en` and `uk` (`uk` is the language code for Ukrainian; `UA` is the country). The default comes from the browser.
- **Themes:** light and dark, switchable by the user. The default comes from the system. Sepia exists only as a reader page setting.
- **Preferences:** the chosen language, theme and reader settings are saved in the account and apply on all devices.
- **Future plans, not in development:** reading without internet, uploading several books at once, custom annotation types (users add their own types with a description and a color), editing book metadata, and a Content Security Policy (CSP) to block scripts inside uploaded EPUBs.

## Annotation colors

These four standard types are always available. Users cannot delete them or change their colors or descriptions. In the future, users will be able to add their own types alongside them.

| Color    | Meaning                                         |
| -------- | ----------------------------------------------- |
| `pink`   | Interesting thoughts, quotes, emotional moments |
| `green`  | New ideas, useful information, conclusions      |
| `orange` | Unclear points, questions, contradictions       |
| `yellow` | Important fragments to reread                   |

## Supported formats

EPUB only for now. It best fits the responsive layout, the themes and selecting text for annotations.

- Other formats and EPUBs with DRM are rejected on upload with a clear message.
- There is no server-side conversion.
- EPUB has no fixed pages, so annotations link to a location in the text. Any page number shown is approximate.

Formats we want to support in the future: PDF, FB2, MOBI/AZW3/AZW, DJVU, TXT, DOC/DOCX. They are out of scope until the user decides otherwise. Scans and complex layouts will not convert well to EPUB, so they may need another approach.

## Limits

- **Limits:** 50 MB per file, 500 MB quota per user.
- Uploads are validated on the server (real EPUB, no DRM, within limits). The browser also runs checks, only for convenience: it can say at once that a file is over 50 MB or is not an `.epub`, without waiting for the upload. These checks are not protection, so the server still validates everything itself. Book files are private and served only to their owner.
