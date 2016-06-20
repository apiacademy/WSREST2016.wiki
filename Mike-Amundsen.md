<table>
  <tr>
    <td valign="top" width="20%">
     <img src="http://amundsen.com/images/mca-photos/mca-icon-d.jpg" />
    </td>
    <td valign="top">
      <p>Mike Amundsen is Director of API Architecture for CA Technologies, and part of CA's <a href="http://apiacademy.co" title="API Academy">API Academy</a>. He is responsible for working with companies to provide insight into how best to capitalize on the myriad opportunities APIs present to both consumers and the enterprise.
</p>
    </td>
    <td valign="top">
      <ul>
        <li><a href="http://twitter.com/mamund">@mamund</a></li>
        <li><a href="http://amundsen.com">amundsen.com</a></li>
        <li><a href="http//amundsen.com/blog/">amundsen.com/blog</a></li>
        <li><a href="http://github.com/mamund">github.com/mamund</a></li>
        <li><a href="http://linkedin.com/in/mamund">linkedin.com/in/mamund</a></li>
        <li><a href="tel:+18597571449">+1.859.757.1449</a></li>
        <li><a href="mailto:mamund-AT-yahoo-DOT-COM">mamund-AT-yahoo-DOT-com</a></li>
      </ul>    
    </td>
  <tr>
</table>

<h3>Proposed Talks</h3>
<!--
<a name="rest-hypermedia-semantics"></a> 
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">REST, Hypermedia, and the Semantic Gap</th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"><a href="featured-talk">Featured Talk</a></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">
Leonard Richardson’s 2008 book "RESTful Web Services" taught us the power of the "Uniform Interface" (GET PUT POST & DELETE). His 2013 book, "RESTful Web APIs" goes one step further and describes how Hypermedia APIs can increase flexibility and re-usability of APIs.
<br /><br />
But what are Hypermedia APIs? What do they look like? And why are they "better" than the common CRUD APIs we all use today? This talk illustrates the differences between CRUD and Hypermedia APIs and how you can design & implement clients and services that can take advantages of APIs based on hypermedia, not just resources and a tiny handful of verbs.
<br /><br />
Along the way, we’ll look at working versions of both styles and get a chance to see why adding more hypermedia in service responses can result in more functionality on the client while reducing the amount of API-specific code on the client.
    </td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top">TBA</td>
  </tr>
</table>
-->

<a name="wadm"></a> 
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">The Web API Design Maturity Model (WADM)</th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"><a href="Five-In-Five">Five-In-Five</a></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">
      <p>
Just as the Richardson Maturity Model (RMM) helps us learn about the different levels of API implementation patterns, we can learn valuable lessons from a Web API Design Maturity Model (WADM). This talk outlines four WADM levels, talks about the strengths and challenges of each design paradigm and how API designers and implementers can move from one level to the next when needed.
<br /></br />
Throughout the talk, examples of API designs at each WADM level are shown along with references to business cases and technical reasons for selecting each of them. If you're responsible for API Design and/or implementation, this talk can help you get a better handle on general design patterns and practices. 
      </p>
    </td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top">
<ul>
<li>
<a href="http://www.devx.com/enterprise/the-vision-of-kay-and-fielding-growable-systems-that-last-for-decades.html">The Vision of Kay and Fielding: Growable Systems that Last for Decades</a> (Amundsen, 2015)
</li>
<li>
<a href="https://www.infoq.com/articles/description-discovery-profiles-series-intro"> Description, Discovery, and Profiles : The Next Level in Web APIs</a> (Amundsen, et al, 2015)
</li>
<li>
<a href="http://shop.oreilly.com/product/0636920037958.do">RESTful Web Clients: Enabling Reuse Through Hypermedia</a> (Amundsen, 2016)
</li>
    </td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top"><a href="http://amundsen.com/talks/2016-06-wsrest/index.html">Slides</a></td>
  </tr>
</table>

<!--
<a name="representor"></a> 
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">Implementing the Representor Pattern</th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"><a href="Five-In-Five">Five-In-Five</a></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">
      <p>
A key to supporting hypermedia formats on the server side is the ability to map internal object graphs to external message formats. This talk walks through my personal approach to this task. One that I've used often in the last year to give me the ability to add support for a new hypermedia format in a very short amount time w/ minimal risk and interruption to existing server-side code. 
      </p>
    </td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top">
    </td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top">TBA</td>
  </tr>
</table>
-->

<!--
<a name="three-pillars"></a> 
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">Three Pillars of Hypermedia Clients</th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"><a href="Five-In-Five">Five-In-Five</a></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">
      <p>
Actually <i>implementing</i> a hypermedia clients means taking care of three fundamental things: 1) late-binding addresses(URLs), 2) late-binding arguments (FORMs), and late-binding workflow (LINKs). Some formats make this easy, some make it hard. Let's see what it takes for a media type to support the <b>Three Pillars of Hypermedia Clients</b>.
      </p>
    </td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top">
    </td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top">TBA</td>
  </tr>
</table>
-->

<!--
<a name="conway-laws"></a>
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">Conway's Four Laws</th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"><a href="Five-In-Five">Five-In-Five</a></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">Many of us have heard of "<a href="http://en.wikipedia.org/wiki/Conway%27s_law">Conway's Law</a>" (from a 1968 <a href="http://www.melconway.com/Home/Committees_Paper.html">paper</a>) that your organization structure determines your software structure. But did you know that <a href="http://en.wikipedia.org/wiki/Melvin_Conway">Mel Conway</a> identified more than one "Law" in that paper? This talk will highlight four of them -- all important to understanding how you can successfully create and maintain software over time.</td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top">tba</td>
  </tr>
</table>
-->

<!--
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left"></th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top"></td>
  </tr>
</table>
-->