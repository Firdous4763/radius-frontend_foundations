Task 5: Accessibility, Validation and Debugging Challenge

1. Accessibility Improvements

The following improvements were made to the four website pages:

1. Added a skip link as the first focusable element on every page.
2. Added "id="main"" to each main element.
3. Used meaningful text for navigation links.
4. Used real anchor elements for navigation.
5. Used buttons for form actions.
6. Added descriptive alternative text to informative images.
7. Used "alt=""" for a decorative image.
8. Added "aria-hidden="true"" to decorative symbols.
9. Added an accessible label to the icon-only Back to Top link.
10. Connected form labels to their input fields.
11. Used semantic elements such as header, nav, main, section, and footer.

2. Keyboard Accessibility Testing

The website was tested using keyboard navigation.

Key| Purpose
Tab| Move to the next focusable element
Shift + Tab| Move to the previous focusable element
Enter| Activate links and buttons
Space| Activate buttons and checkboxes
Arrow keys| Navigate radio buttons and select options

Keyboard Testing Notes

[Write down the actual results of your keyboard testing.]

3. HTML Validation

The following pages were checked using the W3C HTML Validator:

- index.html
- about.html
- schedule.html
- register.html
- fixed.html

Validator website: https://validator.w3.org/

Validation Results

[Record the actual number of errors and warnings after validating each file.]

4. Lighthouse Accessibility Testing

Lighthouse was used in Google Chrome to evaluate accessibility.

Page| Accessibility Score
Home| [Enter score]
About| [Enter score]
Schedule| [Enter score]
Register| [Enter score]

5. Debugging Challenge

The original broken HTML file is saved as "broken.html".

The corrected version is saved as "fixed.html".

Problems Identified and Fixes

No.| Problem| Why It Is a Problem| Fix
1| Missing doctype| The browser may use quirks mode.| Added "<!DOCTYPE html>".
2| Missing language attribute| Assistive technology may not identify the page language.| Added "lang="en"".
3| Missing character encoding| Characters may display incorrectly.| Added UTF-8 charset.
4| Missing viewport| The page may not display properly on mobile devices.| Added viewport metadata.
5| Missing page title| The browser tab has no meaningful title.| Added a descriptive title.
6| Missing main landmark| Main content is harder to identify.| Added "<main>".
7| Missing heading structure| Content hierarchy is unclear.| Added appropriate headings.
8| Image missing alternative text| Screen reader users may miss image information.| Added descriptive alt text.
9| Missing image caption| Image context is not clearly provided.| Added "figure" and "figcaption".
10| Incorrect table structure| Table relationships are unclear.| Added caption, thead, tbody, and scoped headers.
11| Missing form label| The input purpose is unclear to assistive technology.| Added a connected label.
12| Missing required validation| Users can submit an empty email field.| Added "required" and "type="email"".
13| Unclear link text| Users may not understand the link destination.| Added descriptive link text.
14| Missing skip link| Keyboard users must move through repeated navigation.| Added a skip link to main content.
15| Missing semantic structure| Page sections are difficult to understand.| Used semantic HTML elements.

6. What Automated Tools Cannot Judge

Automated tools can identify many HTML and accessibility problems, but they cannot fully determine whether all content is understandable or whether alternative text accurately communicates an image's purpose.

Manual testing is also important.

7. Why No ARIA Is Better Than Bad ARIA

Native HTML elements already provide useful accessibility information. Adding unnecessary or incorrect ARIA attributes can confuse assistive technologies.

For example, a normal HTML button does not need an extra ARIA role because it already has button semantics.

8. Screenshots

The following screenshots are included as evidence:
- W3C validation results for all four pages.
- W3C validation result for fixed.html.
- Lighthouse accessibility results.
- Keyboard skip-link demonstration.

Conclusion

This task improved the accessibility, structure, and quality of the Radius Tech Academy website. It also provided practical experience in validating HTML and debugging incorrect code.