# Chapter 2 Javascript in HTML

### JavaScript Element  <script>
1. No other content is load or displayed until All the code inside JavaScript element has been evaluated.
2. JavaScript code should avoid using “</script>”
3. <script xxx /> only accepted in XHTML
4. Deferred Scripts

`<script type=”text/javascript” defer src=”example1.js”></script>`

indicate that a script won’t be changing the structure of the page as it executes.
As such, the script can be run safely after the entire page has been parsed.
The HTML5 speciﬁcation indicates that scripts will be executed in the order in which they appear, so the ﬁ rst deferred script executes before the second deferred script, and both will execute before the DOMContentLoaded event (see Chapter 13 for more information). In reality, though, deferred scripts don’t always execute in order or before the DOMContentLoaded event, so it’s best to include just one when possible.
