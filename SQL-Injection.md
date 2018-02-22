https://twlinux.github.io/2018-02-03-intro-to-sql/

SQLi vulnerabilities are most prevalent with HTML forms.

Consider this line from `login.html`:

```html
<input id="password" type="password" class="validate" name="pass" required autocomplete="current-password" pattern="[^'\x22]+">
```

From your browser, you can use **inspect element** to modify the live HTML.

The **pattern** attribute specifies a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) to validate input. Delete this, and you'll be able to type and submit quotation marks! And why not change "type" to "text"? This will deactivate censorship so you can see what you're typing. 

Possible SQL injections are described in [server.js](https://github.com/twlinux/lets-talk/blob/master/server/server.js). See [README.md#vulnerabilities](https://github.com/twlinux/lets-talk/blob/master/README.md#vulnerabilities)

[Trick the boolean logic to force unexpected results.](https://github.com/twlinux/lets-talk/blob/b360b7c5b5af7b602bf375588ba12c9a415916f8/server/server.js#L83)

[Use creative exploits of the API usage to dump sensitive information.](https://github.com/twlinux/lets-talk/blob/b360b7c5b5af7b602bf375588ba12c9a415916f8/server/server.js#L226)
