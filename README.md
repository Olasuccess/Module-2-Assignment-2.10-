Manual Inspection Findings (broken.html)

Before running the validator, a manual line-by-line audit reveals 10 distinct issues:
1. Line 2: <html> tag lacks a lang attribute.
2. Line 5: <head> is missing a required <title> element.
3. Line 10: Heading hierarchy starts at <h3> instead of <h1>.
4. Line 11: id="main-header" is duplicated (already used on <header> on Line 8).
5. Line 14: Relative link pages/about-us.htm points to a non-existent/misspelled path, and its <li> tag is unclosed.
6. Line 15: Relative link ../missing-folder/events.html traverses out of the root directory to a broken path.
7. Lines 22–23: Improperly nested tags (<div><p>...</div></p>).
8. Line 26: Meaningful <img> element is missing an alt attribute.
9. Lines 32–37: First <label> is unassociated with its <input>; second <label for="email-address"> points to a non-existent ID (user-email).
10. Line 40: <button> element is missing its closing </button> tag.


Problem & Fix Documentation Table
Problem	Location (broken.html)	The Fix (fixed.html)	Why the Fix Matters
Missing document language	Line 2: <html>	Added lang="en" to the <html> opening tag.	Screen readers use this attribute to select the correct pronunciation rules, and browsers use it for translation prompts.
Missing <title>	Lines 3–6: <head>	Added <title>Eko Tech Hub | Developer Community</title>.	Required by the HTML specification; displays the page name in browser tabs, bookmarks, and search engine results.
Incorrect heading hierarchy	Line 10: <h3>Welcome...</h3>	Changed <h3> to <h1> so it precedes <h2> on line 29.	Screen reader users navigate pages by jumping between headings; skipping levels disrupts the document outline.
Duplicate ID	Line 11: <nav id="main-header">	Renamed the <nav> ID to id="primary-nav".	IDs must be unique per page; duplicates break CSS styling, JavaScript getElementById() calls, and ARIA references.
Missing closing <li> tag	Line 14: <li><a href="...">About</a>	Added the closing </li> tag at the end of line 13.	While browsers auto-close <li> tags, explicit closing tags prevent unpredictable DOM tree parsing and layout bugs.
Broken relative links	Lines 14–15: href="pages/about-us.htm" & href="../missing-folder/events.html"	Updated paths to valid root-relative files (about.html and events.html).	Prevents 404 Not Found errors, keeping users on your site and preserving search engine crawlability.
Incorrect tag nesting	Lines 22–23: <div><p>...</div></p>	Closed </p> before closing </div> (<div><p>...</p></div>).	Overlapping tags violate HTML syntax rules and cause browsers to construct broken, unpredictable DOM structures.
Missing alt text on meaningful image	Line 26: <img src="images/hackathon-winners.jpg">	Added a descriptive alt attribute explaining the image content.	Provides essential context to blind and low-vision users via screen readers and displays fallback text if the image fails to load.
Missing & mismatched form labels	Lines 32–37: <label>Full Name</label> & <label for="email-address">	Added for="user-name" to the first label and corrected the second to for="user-email".	Programmatically binds labels to inputs so screen readers announce what to type, and expands the clickable hit area for mouse/touch users.
Missing closing </button> tag	Line 40: <button type="submit">Register Now	Added the closing </button> tag.	Without a closing tag, subsequent HTML elements can be swallowed inside the button, breaking form submission and layout.