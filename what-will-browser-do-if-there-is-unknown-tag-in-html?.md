Interesting question I find during work. what will browser do if there is unknown tag in html?

Actually, it will ignore it and try to render the content of the tag. Why?

reference: https://www.w3.org/TR/html401/appendix/notes.html#notes-invalid-docs

**However, to facilitate experimentation and interoperability between implementations of various versions of HTML, we recommend the following behavior:**

**If a user agent encounters an element it does not recognize, it should try to render the element's content.**
**If a user agent encounters an attribute it does not recognize, it should ignore the entire attribute specification (i.e., the attribute and its value).**
**If a user agent encounters an attribute value it doesn't recognize, it should use the default attribute value.**
**If it encounters an undeclared entity, the entity should be treated as character data.**
**We also recommend that user agents provide support for notifying the user of such errors.**


Then I find it is very interesting in this page. It will tell us something helpful.

1. line breaks
   a line break immediately following a start tag must be ignored
2. 


waiting to update...
