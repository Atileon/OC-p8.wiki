# Competitor Audit Report Vs Our App

Our **_Competitor_** performance would be described at following points. After Any section Report would be **_Compared_** with our **_"TODOS Application"_** at the actually state, that because we need a trace to follow when our application grow up with a better performance.

---

**The performance has been tested simulating a slow 3g connection**

---
## Performance

### _Competitor_: 
**The time to load the DOMcontent ~ 21s/ Load ~34s**

- There's a heavy request from the "Ads" & "Social" scripts inline on document initially that cause a parser block

- The  **_'jquery-ui.css'_** & **_'jquery-ui.js  (script)'_** critical resources are not minified.

>**Note:** It could be possible to defer some scripts to be downloaded asynchronusly, doing that the resource will not block parser

- All images works well except **_'texture.png'_** which takes a long time to be downloaded

>**Note:** Images aren't render-blocking resources but the size of these will increase the timing on download. The best way is to reduce size of images files or resolution as possible as a nice rendering could permit us to do it. It can be compressed into another format as jpg or gif instead of npg because the file in this case don't uses transparency.

- The Critical Resources(HTML, css, javascript) are not Compressed (Gzip) **_see snapshot below_**. Compress these resources would decrease the time loading


![Not Compressed-snapshot](competitor/noGzipOnScripts.png 'Not Compressed')

>**Note:** The text compression of resources would be enabled on server. 

### _Our App_: 

**Our timings: DOMcontent ~39ms/ Load ~41ms (Locally)**

Actually the timing of our app was tested locally and is faster than _Competitor App_. We got to mantain it as simple as posible.

Actually the good performance points of our App are:

- Our app CRP(Critical Rendering Path) is short than Competitor 

- All the external scripts Are at the end of the body element that allows to the DOM & CSSOM render 

- Use of SVG images 

 **Future Improvements TODOS:**

 - Verify on server that text compression(gzip) should be enabled

 - 

## Responsive Behaviour

### _Competitor_: 

- There's no ` <meta name='viewport'...>` on page

- No media queries to style on responsive sizes detected

- No stylesheets for different viewports detected

- No vector images (SVG) detected

### _Our App_: 

- The ` <meta name='viewport'...>` has been added on head

- Our main stylesheet **_'index.css'_** had basic media queries. Until the media query are simple as it is actually there's no need to separate into another css file. Otherwise if the rules for a determinate viewport are growing and changing most of the app view we must to take it into another css file and request on header to get better performance for that viewport instead of download all the **CSS** code.

![media query our app](todoApp/mediaQuery.png)
