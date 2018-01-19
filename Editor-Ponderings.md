# 🤔

* How integrated do we want the editor(s) to be with the rest of the admin? The less we take from the Django admin, the more we have to build ourselves, but we also get more control over layout and styles.
* How should we handle splitting and collapsing paragraphs in the editor? If I press "enter" in a paragraph *after* a footnote citation, does the new paragraph begin after the footnote content, or before? Similarly, if I backspace at the beginning of a paragraph which follows a footnote, does the text get merged with the footnote? Does it get merged with the paragraph above?