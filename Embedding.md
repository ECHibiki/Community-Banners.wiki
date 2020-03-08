Putting this application on your site is easy.

To use iframes load /banner: 
```
<iframe id="kissu-banner" src="/banner" scrolling="no" width="500" height="90" style="margin:auto;display:block;max-width:100%;border:none"></iframe>
```

Or if you want to use an image file you can get the json at api/banner and create the image manually:
```
<script>var fetch = new XMLHttpRequest();fetch.open("GET", "{{ config.banner_src }}api/banner");fetch.addEventListener("load", function(){var info = JSON.parse(this.responseText)[0];window.ban_url = document.createElement("A");window.ban_url.setAttribute("href", info["url"]);ban_url.setAttribute("style", "display:contents");var ban_img = document.createElement("IMG");ban_img.setAttribute("src", "{{ config.banner_src }}" + info["uri"]);ban_img.setAttribute("style", "margin:auto;display:block;max-width:100%;border:none;");	window.ban_url.appendChild(ban_img);if(document.getElementById("banner-container") != undefined);document.getElementById("banner-container").appendChild(window.ban_url);});fetch.send();</script>;

<body><div id="banner-container"></div></body>
```