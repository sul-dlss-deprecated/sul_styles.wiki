There are four guiding principles of accessibility:
- **Perceivable** – Information and user interface components must be presentable to users in ways they can perceive.
- **Operable** – User interface components and navigation must be operable.
- **Understandable** – Information and the operation of user interface must be understandable.
- **Robust** – Content must be robust enough that it can be interpreted reliably by a wide variety of user agents, including assistive technologies.

Use [[automated tools and manual techniques|Tools for finding accessibility problems]] to identify areas of your application that don't conform to these principles. Below is a list of common accessibility problem areas and the things you should aim for in each area.

**Page Titles**
- Page title is descriptive and unique

**Page Headings**
- Page has reasonable landmarks
- Page has clear heading structure
- Page should at least have an H1
- Heading levels are not skipped
- Sections of content are designated with headings
- Avoid duplicate headings and labels 

**ARIA landmarks and roles**
- Landmarks: banner, complementary (=sidebar), content info (=footer), main, navigation, form, search

**Alt-Text for Images**
- Images have alt text attribute
- Decorative images have alt=""
  - …unless they are also links, which need text

**Color and Contrast**
- Text has contrast ratio of 4.5:1 (to background)
- Links are not distinguished by color alone
- Color is not the sole method of conveying meaning

**Keyboard Accessibility**
- All functionality available via keyboard
- Shortcut keys do not conflict with browser/SR shortcuts
- Keyboard focus is visible
- Keyboard focus is not trapped

**Form Labels**
- Form buttons have text value
- Associate all form elements (`<input>`, `<select>` and `<textarea>`) with a `<label>`
- Form labels are clearly grouped with their associated fields
- Specific input formats, values, etc. are described in label
- `Enter` key can be used to submit the form
- Required form elements are identified 
- Fieldsets have legends
- Validation errors are clearly identified
- Provide guidance for fixing errors
- Forms have instructions and cues in context

**Semantic HTML**
- Semantic markup is used to facility accessibility
- iframes have titles
- Avoid significant HTML parsing errors
- Use tables for tabular data
- Scope table headings to table rows/columns
- Reading and navigation order is logical

**DOM Order**
- Linear order of the page should be logical
- Natural tab order should be predictable 

**Text Size**
- Page is functional when text size is 200%
- No horizontal scrolling when text is 200%
- True text (i.e. no text in images alone)
- Blocks of text no more than 80 characters wide
- Blocks of text are not justified
- Line spacing is at least .5 text height
- Paragraph spacing is at least 1.5 text height

**Links**
- Links are not distinguished by color alone
- Purpose of links can be determined from link text
- No links with the same text that go to different locations
  - For example, "more…" (make this distinguishable with hidden text)
- Avoid redundant image + text links

**Readability**
- HTML `lang` attribute is present
- Language of page content that is different from page is identified
- Provide definitions for ambiguous words/abbreviations/acronyms
- Reading level ~grade 9

**Hidden Content**
- Content hidden with `display:none` is not perceivable to screen reader
- Bootstrap `sr-only` class makes content invisible but perceivable

**Page Refreshing**
- Using `href="#"` causes the page to refresh and screen reader and keyboard focus return to the top

**Dynamic Content**
- `Onfocus` does not trigger disorienting actions
- `Oninput` does not trigger disorienting actions
- Repeated navigation links are consistently ordered
- Repeated functionality is consistently identified
- Substantial changes to the page must be initiated by user
- Automatically moving content can be stopped
- Automatically updating content can be stopped/manually controlled
- Content/functionality has no time limit constraint
- Interruptions can be postponed or suppressed


