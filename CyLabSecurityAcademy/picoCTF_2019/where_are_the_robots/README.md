## where_are_the_robots

Can you find the robots?

http://fickle-tempest.picoctf.net:55882

## Solution

```bash
# curl http://fickle-tempest.picoctf.net:57703/

<!doctype html>
<html>
  <head>
    <title>Welcome</title>
    <link href="https://fonts.googleapis.com/css?family=Monoton|Roboto" rel="stylesheet">
    <link rel="stylesheet" type="text/css" href="style.css">
  </head>

  <body>
    <div class="container">
      <header>
        <h1>Welcome</h1>
      </header>
      <div class="content">
        <p>Where are the robots?</p>
      </div>
      <footer></footer>
    </div>
  </body>
</html>
```
何も見つからない

```
# curl http://fickle-tempest.picoct
f.net:57703/robots.txt
User-agent: *
Disallow: /cc6b1.html
```
cc6b1.htmlが見つかった。

```
# curl http://fickle-tempest.picoct
f.net:57703/cc6b1.html

<!doctype html>
<html>
  <head>
    <title>Where are the robots</title>
    <link href="https://fonts.googleapis.com/css?family=Monoton|Roboto" rel="stylesheet">
    <link rel="stylesheet" type="text/css" href="style.css">
  </head>
  <body>
    <div class="container">
      
      <div class="content">
        <p>Guess you found the robots<br />
          <flag>picoCTF{ca1cu1at1ng_Mach1n3s_cc6b1}</flag></p>
      </div>
      <footer></footer>
  </body>
</html>
```

## Flag

```
picoCTF{ca1cu1at1ng_Mach1n3s_cc6b1}
```