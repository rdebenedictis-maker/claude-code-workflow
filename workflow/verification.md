# Verification

Default behaviour, not a procedure for special occasions: every result is checked as if someone else had produced it.

## Re-derive, don't reread

A number is confirmed by computing it a **different** way. Rereading the script that produced it only confirms that the script does what it does. Count words from the library and from the raw XML; count PDF pages from the page objects and from the page tree; check an EPUB against its source word by word, not by opening it and looking.

## When two methods disagree, find out why

Never pick the convenient result. A disagreement is information. Two examples from book production:

- A word count disagreed by a fraction of a percent between two methods. The cause: Word splits words across formatting runs, and one method was joining them differently. That became the known error margin, stated instead of hidden.
- On a test document, one counting method came out two words short. The cause: it ignored manual line breaks, so two words became one. The method was fixed, and the test document now covers the case.

## A check that found nothing is still a claim

Scrutinise a clean result as hard as a failing one:

- A layout check once printed "all markers match" while it had compared **zero** rows: a variable name collided with a reserved word and the loop never ran. Since then, a check that verifies fewer items than it was asked to is an error, not a pass.
- Four apparent mismatches between a table of contents and a PDF turned out to be false: the search was matching narrative bridges, not headings. Reporting them would have created work for nothing.

## Regression against a known result

When rewriting a tool (porting, translating, refactoring), run the old and the new version on the same input and compare the outputs file by file. The only differences allowed are the ones that are expected and explained, such as a generated identifier or a renamed class. Anything else is a bug until proven otherwise.

## Sources

- "Primary source" means the original document was opened and read. A summary of it is a secondary source, and is labelled as such.
- A claim about what AI models can do is only as current as the models tested. A careful study on models three generations old says little about today.
- Numbers, dates, names and lists are where errors live. Check those first.

## Say what changed

When a check finds an error in something already delivered, say so explicitly: what was there before and what is true now. The person needs to know which parts of earlier work to trust.
