# Chapter 2 Javascript in HTML

### JavaScript Element  <script>
- No other content is load or displayed until All the code inside JavaScript element has been evaluated.
- JavaScript code should avoid using “</script>”
- <script xxx /> only accepted in XHTML
#### Tag Placement
#### Deferred Scripts

`<script type=”text/javascript” defer src=”example1.js”></script>`

indicate that a script won’t be changing the structure of the page as it executes.
As such, the script can be run safely after the entire page has been parsed.
The HTML5 speciﬁcation indicates that scripts will be executed in the order in which they appear, so the ﬁ rst deferred script executes before the second deferred script, and both will execute before the DOMContentLoaded event (see Chapter 13 for more information). In reality, though, deferred scripts don’t always execute in order or before the DOMContentLoaded event, so it’s best to include just one when possible.

- Asynchronous Scripts

`<script type=”text/javascript” async src=”example1.js”></script>`
1. This indicates that the browser need not wait for the script to be downloaded and executed before continuing to load.
2. If more than one async tags exist, they are not guaranteed to execute in the order in which they are specified.
3. For the above reason, asynchronous scripts should not modify DOM as they are loading.
