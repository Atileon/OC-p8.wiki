# Competitor Audit Report Vs Our App

Our Competitor performance would be described at following points. After any point would be the Compare with our Application at the actually state, that because we need a trace to follow when our application grow up with a better performance.

---

**The performance has been tested simulating a slow 3g connection**

---
## Performance

**Competitor**: The time to load the DOMcontent ~ 21s/ Load ~34s

- There's a heavy request from the "Ads" & "Social" scripts inline on document initially that cause a parser block

- The  **_'jquery-ui.css'_** & **_'jquery-ui.js  (script)'_** critical resources are not minified.

>**Note:** It could be possible to defer some scripts to be downloaded asynchronusly, doing that the resource will not block parser

- All images works well except **_'texture.png'_** which takes a long time to be downloaded

>**Note:** Images aren't render-blocking resources but the size of these will increase the timing on download. The best way is to reduce size of images as possible as we can. It can be compressed in some new formats for web
