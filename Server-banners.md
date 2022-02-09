For now there are 2 ways to place banners on website:
## 1. Using banners from details page of server.
<img align="right" src="https://i.ibb.co/6ystTBf/image.png">
1. Go to server page.

2. Click on "Click to show server banners".

3. Copy BB-code and paste into signature forms on any forums you like.

3.5. If you need you may use it as HTML element to paste into your website. For doing this you should do some changes:

> **From:** `[url=http://localhost/?s=1][img]http://localhost/userbar.php?s=1[/img][/url]`
<img align="right" src="https://user-images.githubusercontent.com/2452201/153272024-6b97a243-d01b-4cde-babb-538e38b5ee35.png">

> **to:** `<a href="http://localhost/?s=1"><img src="http://localhost/userbar.php?s=1" /></a>`

![image](https://user-images.githubusercontent.com/2452201/153271861-ae658868-d3a1-4a8f-8e98-2443d90d4abe.png) 
## 2. Using zones
1. Go to admin panel.<img align="right" src="https://i.ibb.co/BTPhxFh/image.png">
1. Set zone option to 1 at servers you need to show.
2. Add code to your website:

```php
<?php
  $lgsl_zone_number = 1;
  $output = "";
  require "lgsl/lgsl_files/lgsl_zone.php"; // note: you need to check route to that file!
  echo $output;
?> 
```

Wanna something to say? Hit https://github.com/tltneon/lgsl/discussions