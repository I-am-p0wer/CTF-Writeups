## Disabled_on_the_client

Easy

+20 XP

Captured
A form has a hidden field and a disabled admin checkbox. The server trusts whatever the browser sends. The flag is the value of the hidden field named token.

form.html
```
<form method="post" action="/promote">
  <input type="hidden" name="token" value="flag{never_trust_the_client_b03b7eea5c}">
  <label><input type="checkbox" name="admin" disabled> Grant admin</label>
  <button>Submit</button>
</form>

```

## Flag
```
flag{never_trust_the_client_b03b7eea5c}
```