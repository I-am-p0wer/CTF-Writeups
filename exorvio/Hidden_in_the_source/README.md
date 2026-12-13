## Hidden_in_the_source

Easy

+20 XP

This is the HTML a practice page sent to the browser. The developer left the flag in an HTML comment, thinking nobody views source. Find it (View Source is Ctrl+U).


index.html
```
<!doctype html>
<html>
<head><title>Pond Login</title></head>
<body>
  <h1>Welcome to the pond</h1>
  <!-- TODO before launch: remove this. flag{view_source_still_works_e99e7bc5e0} -->
  <form><input name="user"><input name="pass" type="password"><button>Go</button></form>
</body>
</html>

```
## Solution 

コメントに書いてある。

## Flag
```
flag{view_source_still_works_e99e7bc5e0}
```