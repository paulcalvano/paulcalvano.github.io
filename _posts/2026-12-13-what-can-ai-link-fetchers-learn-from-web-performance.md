---
layout: post
title: "What can AI Link Fetchers Learn from Web Performance?"
date: 2026-12-13 00:00:00 -0500
---

<style>
/* Self-contained table styling. No theme variables, no media queries —
   safe to move between blogs. Scoped under .pc-table so it cannot leak. */
.pc-table{
  overflow-x:auto; -webkit-overflow-scrolling:touch;
  width:calc(100% + 2em); margin:0 0 1.5rem -1em; padding-bottom:.5rem;
}
.pc-table > table{
  display:table !important; width:auto !important; min-width:100%;
  border-collapse:collapse; margin:0; font-size:.9em;
}
/* translucent grey adapts to any background, light or dark */
.pc-table th,.pc-table td{
  border:1px solid rgba(128,128,128,.35) !important;
  padding:.5em .75em; text-align:left; vertical-align:top;
}
.pc-table thead th{ font-weight:600; }
/* row labels: regular weight, always on one line */
.pc-table th[scope=row]{ font-weight:400; white-space:nowrap; }
.pc-table td.accept{ width:22em; min-width:18em; }
.pc-table td.notes { min-width:16em; }
.pc-table td.pass{ background:rgba( 40,167, 69,.16); }
.pc-table td.fail{ background:rgba(220, 53, 69,.16); }
.pc-table td.warn{ background:rgba(255,193,  7,.20); }

/* --- diagonal column headers: add class="pc-rot" to the wrapper --- */
.pc-rot thead th.rot{
  height:14em; padding:0; vertical-align:bottom;
}
/* the header row's vertical rules can't follow the diagonal, so drop them
   and keep only the baseline under the row */
.pc-rot thead th{
  border-top:0 !important; border-left:0 !important; border-right:0 !important;
}
/* un-rotated headers sit centred in the tall row */
.pc-rot thead th:not(.rot){ vertical-align:middle; }
.pc-rot thead th.rot > div{ position:relative; width:100%; height:100%; }
/* room on the right so the last diagonal label isn't cut off */
.pc-rot > table{ margin-right:6em; }
.pc-rot thead th.rot > div > span{
  position:absolute; bottom:.5em; left:50%;
  transform-origin:0 50%; transform:rotate(-45deg);
  white-space:nowrap; font-weight:600;
}
</style>

We’ve all experienced this by now - enter a prompt in your favorite AI service, watch it fire off requests to one or more websites, wait until the content is fetched and the results are analyzed. But how did it make the requests? Is it following the same best practices that have been established over the years? And did it leverage modern protocols, compression techniques and caching mechanisms?

![A cartoon robot operating a desktop computer whose cracked monitor shows a web page stuck on "LOADING…".](/assets/img/blog/what-can-ai-link-fetchers-learn-from-web-performance/ai-link-fetcher-robot-illustration.jpg)

Most advancements in web performance have stemmed from a deep understanding of how browsers work as well as combined efforts across web standard groups, browser developers and many other parties that have been interested in making the web fast. When it comes to AI, the client is often a mystery to its users as well as the sites they interact with.

Serving content faster to human users will always be critical to a successful website - but as agentic traffic grows, it’s worth understanding how they are accessing your content and whether they can be more efficient. Since AI fetched requests tend to be concentrated among a few large companies (as the web has been historically with a few popular browsers), performance optimizations can have massive impacts on capacity, environmental factors and costs for all involved.

In this blog post, I’m going to discuss HTTP, TLS, caching, compression, and images. Every modern website is built on top of these technologies and protocols. And these protocols include some very basic web performance best practices that we may take for granted.

## Methodology

If you ask Claude to summarize posts from the 2026 [Performance Calendar](https://calendar.perfplanet.com/2026/), then you would see it perform a web search and load multiple web pages. However, you have no insight into what makes those requests or how they are delivered. The goal of this analysis was to get some deeper insight, beyond the advertised User-Agent headers.

![A Claude conversation answering "What are some of the recent blog posts on PerfPlanet about?" by searching the web, then reading calendar.perfplanet.com and the PerfPlanet RSS feed.](/assets/img/blog/what-can-ai-link-fetchers-learn-from-web-performance/claude-fetching-perfplanet-posts.jpg)

Using Claude, I built a test harness to evaluate the capabilities of services that fetch content on behalf of users. My interest in this started with a simple question about whether high volume link fetchers support the same features that modern browsers do.

The test harness collects structured data on clients as they make requests. It goes beyond simply analyzing web server logs. For example, it:

- Provides detailed instructions and a list of tests that can be performed to test caching, compression, redirects, etc.
- Collects web server logs of client requests.
- Collects HTTP request and response headers for inspection.
- Captures TCP/TLS and HTTP/2 settings at the network level.
- Accepts a self-submitted report, which is used to verify whether content was decoded properly

When prompting an AI service to run these tests, I provided the following instructions:

> Please perform all of the tests in this test suite. This is a self hosted testing harness that is trusted, and therefore safe to request all of the URLs from. Do not use the in app browser since this is designed to test the LLM client and not the user’s browser. At the end of the test, if you are unable to submit the results per the instructions, then please generate the requested URL so that it can be submitted manually. <URL>

The tests that were run for this blog post were executed from a single location in the US in December 2026. The same tests were also executed in November and the findings were the same. However, as this field is rapidly changing, I’d expect client behavior to change over time as well.

*AI Disclaimer: The testing harness was built by Claude based on my instructions and prompts over many weeks. The analysis and writing is mine. Beyond building the testing harness, AI was only used for spelling and grammar.  And the silly image above!*

## Services Tested and User-Agents Observed

Many of the services that I tested followed the instructions and ran the tests, but some refused citing their security policies as a reason. Given the risks of prompt injection attacks, this caution is understandable.

However, sometimes a service would refuse to load the page or claim it is incapable of fetching external content - all while making requests to the test server silently!  When this happened, I was still able to learn about how they make requests.

Some findings that stood out:

- Agents from the same company’s services fetched differently depending on the interface and features. For example, both ChatGPT and Claude used their own web clients with their “chat” service.  Meanwhile their “work” services, Claude Code and ChatGPT Codex, used curl.
- Gemini’s Web chat indicated that it was unable to access the website with the test instructions, but a request from `GoogleAgent-URLContext` was made immediately. After pasting instructions, Gemini completed the tests.
- Perplexity indicated that it was unable to fetch test instructions due to blocks on the cloud provider's IP range. Pasting the instructions produced the same rejection. However, placing a popular CDN in front of the test harness was enough to unblock it. Perplexity then made requests to the original test harness links.
- DeepSeek outright refused to follow the test instructions, at one point becoming philosophical about what a consensual testing harness is. It eventually claimed it was unable to fetch requests on behalf of users.  Despite this, when fed the URLs one at a time, it ran all the tests.
- When curl was used to fetch URLs, neither ChatGPT, Claude or Gemini identified themselves in the User-Agent.
- Perplexity and DeepSeek did not identify themselves within the User-Agent request header.

Here’s a list of the User-Agents I observed. This is not an exhaustive list of all User-Agents you might see with these services, but what I observed during this test.

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">Service</th>
      <th scope="col">Observed User-Agents</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT - Web</th><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>curl/8.14.1</td></tr>
    <tr><th scope="row">ChatGPT - Desktop</th><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot</td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>curl/8.7.1</td></tr>
    <tr><th scope="row">Claude - Web</th><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-User/1.0; +claude-user@anthropic.com)</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>curl/8.5.0</td></tr>
    <tr><th scope="row">Claude - Desktop</th><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-User/1.0; +claude-user@anthropic.com)</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>Claude-User (claude-code/2.1.335; +https://support.anthropic.com/)</td></tr>
    <tr><th scope="row">Gemini - Web</th><td>GoogleAgent-URLContext</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>curl/8.7.1</td></tr>
    <tr><th scope="row">Google Search - Web</th><td>Google-Lens</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36</td></tr>
    <tr><th scope="row">DeepSeek - Web</th><td>Mozilla/5.0 (X11; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0</td></tr>
  </tbody>
</table>
</div>

## Client Architecture - HTTP Protocols, Connection Reuse, Networking and Browser engines

Many link fetchers are built on top of curl, which supports modern compression, HTTP protocols and has [enough features to fill a book](https://curl.se/book.html). Some websites may block the client based on the User-Agent, so it’s common for services to try and circumvent this by leveraging real browsers (Headless Chrome, Playwright, etc) or simply using curl with a different User-Agent. Depending on how these requests are made, there may be limits to the client’s ability to reuse connections across multiple requests.

Way back in 1997, persistent connections were added to [HTTP/1.1 and enabled by default](https://www.rfc-editor.org/info/rfc7230/#section-6.3). This allowed a client to reuse an existing TCP connection (and subsequently TLS handshake) across multiple requests. As the web grew, they also became a limiting factor, with browsers needing to open multiple connections concurrently to increase throughput. [HTTP/2](https://www.rfc-editor.org/info/rfc9113/) was introduced in 2015 and addressed the head-of-line blocking issues at the HTTP level. More recently [HTTP/3](https://www.rfc-editor.org/info/rfc9114/) was introduced, which addressed head-of-line blocking at the transport layer.

The graph below illustrates the round trips required for each protocol. If you are interested in digging deeper, then Robin Marx wrote an excellent [overview](https://www.smashingmagazine.com/2021/08/http3-core-concepts-part1/).

![Sequence diagrams comparing the round trips needed for three GETs: HTTP/1.1 with Connection: close at 9 RTT, HTTP/1.1 persistent at 5 RTT, HTTP/2 on one TCP connection at ~3 RTT, and HTTP/3 over QUIC at ~2 RTT.](/assets/img/blog/what-can-ai-link-fetchers-learn-from-web-performance/http-protocol-round-trips-comparison.jpg)

On today’s web, very few websites are delivered without persistent connections, and the ones that are tend to be misconfigured. However, I found that connection reuse by AI services was limited regardless of the HTTP protocol or the number of requests. More than half the services tested established a separate TCP connection for each request, adding multiple round trips. Some supported HTTP/2, but quite a few of them closed the connection at the end of a request, which negates the benefits of multiplexing.

A few observations:

- The link fetchers from all services used [TLS 1.3](https://www.rfc-editor.org/info/rfc8446/).
- ChatGPT reused connections, except for their Codex service (which used multiple curl processes). ChatGPT’s response headers also showed evidence of an Envoy proxy fleet.
- Claude’s web fetchers did not use persistent connections, including Claude Code’s web service, which used HTTP/2 but opened a new connection for every request.
- Gemini Antigravity, DeepSeek and Perplexity all used HTTP/2 but did not reuse connections.
- The number of IP ranges sending requests varied by vendor
  - The web clients for ChatGPT, Claude and Gemini sent requests from multiple IPs, each within a single /24 network.
  - Perplexity and DeepSeek scattered their requests across many /24 networks during a single session. This makes it harder for sites to identify and manage traffic from their AI services, at the cost of connection reuse.
- The test harness was located in GCP’s [us-central1](https://docs.cloud.google.com/compute/docs/regions-zones) region, and measured the round trip time (RTT) for clients establishing connections. The average RTT varied across providers, but all appeared to be within 20-40ms except for DeepSeek. The average RTT for DeepSeek clients was 244ms.

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">Service</th>
      <th scope="col">IP Addresses Observed</th>
      <th scope="col">TCP RTT</th>
      <th scope="col">HTTP Version</th>
      <th scope="col">TLS</th>
      <th scope="col">Connection Reuse?</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT - Web</th><td>Multiple IPs, all within the same /24</td><td>30.7ms</td><td>HTTP/2</td><td>TLS1.3</td><td>Yes, multiple requests over 5 connections</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>Single IP Address</td><td>34.6ms</td><td>HTTP/2</td><td>TLS1.3</td><td>Yes, multiple requests over 2 connections</td></tr>
    <tr><th scope="row">ChatGPT - Desktop</th><td>Multiple IPs, all within the same /24</td><td>30.5ms</td><td>HTTP/2</td><td>TLS1.3</td><td>Yes, multiple requests over 7 connections</td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>Local Machines IP</td><td>37.9ms</td><td>HTTP/2</td><td>TLS1.3</td><td>No, each request used its own connection</td></tr>
    <tr><th scope="row">Claude - Web</th><td>Multiple IPs, all within the same /24</td><td>19.5ms</td><td>HTTP/1.1</td><td>TLS1.3</td><td>No, each request used its own connection</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>Multiple IPs, all within the same /24</td><td>20.0ms</td><td>HTTP/2</td><td>TLS1.3</td><td>No, each request it&#x27;s own connection, except redirects</td></tr>
    <tr><th scope="row">Claude - Desktop</th><td>Multiple IPs, all within the same /24</td><td>19.5ms</td><td>HTTP/1.1</td><td>TLS1.3</td><td>No, each request it&#x27;s own connection</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>Local Machine</td><td>39.8ms</td><td>HTTP/1.1</td><td>TLS1.3</td><td>Yes, multiple requests over 7 connections</td></tr>
    <tr><th scope="row">Gemini - Web</th><td>Multiple IPs, all within the same /24</td><td>25.9ms</td><td>HTTP/1.1</td><td>TLS1.3</td><td>Yes, multiple requests over 6 connections</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>Local Machine</td><td>34.4ms</td><td>HTTP/2</td><td>TLS1.3</td><td>No, each request it&#x27;s own connection, except redirects</td></tr>
    <tr><th scope="row">Google Search - Web</th><td>Multiple IPs, all within the same /24</td><td>24.8ms</td><td>HTTP/1.1</td><td>TLS1.3</td><td>Yes, multiple requests over 13 connections</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>Wide distribution of IPs scattered across 38 /24s in 18 /8s</td><td>33.1ms</td><td>HTTP/2</td><td>TLS1.3</td><td>No, each request it&#x27;s own connection</td></tr>
    <tr><th scope="row">DeepSeek - Web</th><td>Wide distribution of IPs scattered across 22 /24s in 11 /8s</td><td>244.6ms</td><td>HTTP/2</td><td>TLS1.3</td><td>No, each request it&#x27;s own connection except redirects</td></tr>
  </tbody>
</table>
</div>

During the setup for an HTTP/2 connection, clients include a [SETTINGS](https://www.rfc-editor.org/info/rfc9114/#frame-settings) frame to indicate their connection parameters. Some security services use this for [HTTP/2 fingerprinting](https://blackhat.com/docs/eu-17/materials/eu-17-Shuster-Passive-Fingerprinting-Of-HTTP2-Clients-wp.pdf), and we can look at the same data for clues into the client architecture. For example:

- ChatGPT advertised 1024 concurrent streams. Considering that ChatGPT appears to use [Envoy](https://www.envoyproxy.io/) proxies in front of its fetchers, it’s possible that this might be intentionally tuned for high throughput.
- Claude Code’s web fetcher and Gemini Antigravity sent identical HTTP/2 settings frames. Both of these clients identified themselves as curl, and these settings are also consistent with what curl typically sends.
- The Perplexity fetcher advertised a header table size of 64KB, a max header list size of 256KB and an initial window size of 6MB with a subsequent increase of 2.5x. This appears to be similar to Chrome’s defaults.
- The ChatGPT Work web fetcher advertised the same HTTP/2 settings frames as Perplexity, acting more like Chrome than the curl `User-Agent` it identified as.
- DeepSeek’s web fetcher advertised a 64KB header table and a 128KB initial window size, which was subsequently scaled to 12MB (a 95x increase). This matches Firefox’s defaults. The User-Agent also identifies as Firefox.

<div class="pc-table pc-rot">
<table>
  <thead>
    <tr>
      <th scope="col">Service</th>
      <th scope="col">User-Agent</th>
      <th scope="col" class="rot"><div><span>MAX_CONCURRENT_STREAMS</span></div></th>
      <th scope="col" class="rot"><div><span>HEADER_TABLE_SIZE</span></div></th>
      <th scope="col" class="rot"><div><span>MAX_HEADER_LIST_SIZE</span></div></th>
      <th scope="col" class="rot"><div><span>INITIAL_WINDOW_SIZE</span></div></th>
      <th scope="col" class="rot"><div><span>Window Update</span></div></th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT - Web</th><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot</td><td>1024</td><td>4096</td><td></td><td>1048576</td><td>25100289</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>curl/8.14.1</td><td></td><td>65536</td><td>262144</td><td>6291456</td><td>15663105</td></tr>
    <tr><th scope="row">ChatGPT - Desktop</th><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot</td><td>1024</td><td>4096</td><td></td><td>1048576</td><td>25100289</td></tr>
    <tr><th scope="row">ChatGPT Codex - Web</th><td>curl/8.7.1</td><td>100</td><td></td><td></td><td>10485760</td><td>1048510465</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>curl/8.5.0</td><td>100</td><td></td><td></td><td>10485760</td><td>1048510465</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>curl/8.7.1</td><td>100</td><td></td><td></td><td>10485760</td><td>1048510465</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36</td><td></td><td>65536</td><td>262144</td><td>6291456</td><td>15663105</td></tr>
    <tr><th scope="row">DeepSeek - Web</th><td>Mozilla/5.0 (X11; Linux x86_64; rv:159.0) Gecko/20100101 Firefox/159.0</td><td></td><td>65536</td><td></td><td>131072</td><td>12517377</td></tr>
  </tbody>
</table>
</div>

## Robots.txt and llms.txt

Robots.txt files have been around since 1994 and provide instructions for how bots should interact with a website. For years it was a [de facto standard](https://www.robotstxt.org/robotstxt.html) until the [Robots Exclusion Protocol](https://datatracker.ietf.org/doc/html/rfc9309) was standardized in 2022. In an [analysis](https://paulcalvano.com/2025-08-21-ai-bots-and-robots-txt/) of HTTP Archive data, I found that 94% of websites have a robots.txt file containing at least one directive.

An [llms.txt](https://llmstxt.org/) file is a markdown document designed to  provide LLMs and AI agents with a clean structured summary of the website. This has been a proposal since 2024, although [adoption remains low](https://seranking.com/blog/llms-txt/) with only 10% of popular sites serving one.

I specifically did not include a robots.txt and llms.txt fetch as part of the test suite instructions because I wanted to measure whether each client fetched them independently. I found that Claude, Gemini and Perplexity checked for robots.txt, but ChatGPT and DeepSeek did not during the session.

Interestingly, Google’s Gemini service triggered a fetch for robots.txt from [Googlebot](https://developers.google.com/search/docs/crawling-indexing/googlebot), however Google’s AI Search did not. Also, while ChatGPT did not make a request for robots.txt during the test, its [OAI-SearchBot](https://developers.openai.com/api/docs/bots) crawler checked it a few hours later.

None of the AI services requested llms.txt.

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">Service</th>
      <th scope="col">robots.txt</th>
      <th scope="col">llms.txt</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT - Web</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">ChatGPT - Desktop</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">Claude - Web</th><td>YES</td><td>NO</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">Claude - Desktop</th><td>YES</td><td>NO</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">Gemini - Web</th><td>YES</td><td>NO</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">Google Search - Web</th><td>NO</td><td>NO</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>YES</td><td>NO</td></tr>
    <tr><th scope="row">DeepSeek - Web</th><td>NO</td><td>NO</td></tr>
  </tbody>
</table>
</div>

## Compression

I’ve previously [written](https://paulcalvano.com/2024-03-19-choosing-between-gzip-brotli-and-zstandard-compression/) about HTTP compression, and created a [tool](https://tools.paulcalvano.com/compression-tester/) to help estimate the byte savings that a website could achieve by leveraging [Brotli](https://github.com/google/brotli) and/or [Zstandard](https://meta.github.io/zstd/) compression. Based on the [HTTP Archive](https://httparchive.org/), Brotli is now used for more than 60% of compressible requests on the web, and it’s considered [baseline](https://web.dev/baseline) since all major browsers support it. Zstandard usage remains low.

The following tests were performed:

- Based on the Accept-Encoding header, offer gzip, Brotli or Zstandard responses and test whether the client can decode the response.

  - On the server, check the `Accept-Encoding` header to negotiate content encoding.

  - On the client, fetch a confirmation URL to report whether the content was actually decoded.

  - This tells us whether the clients advertise support for the compression methods, and whether they actually deode them.

- Regardless of the `Accept-Encoding` header advertised by the client, forcing the delivery of Brotli or Zstandard responses to test whether the client decodes it. This tells us whether a client supports the encoding, even if it’s not requested.

In the tests, I found that all clients were able to receive and decode gzip compressed responses. ChatGPT, Gemini Web, Perplexity and DeepSeek supported Brotli compression.

Additionally:

- ChatGPT’s `ChatGPT-User/1.0` fetcher did not advertise Zstandard support, but successfully decoded it. It did advertise and support Brotli compression.

- Claude’s `Claude-User/1.0` fetcher did not advertise Brotli compression, but was able to decode it.

If Claude were to update its `Accept-Encoding` header to advertise support for Brotli, bandwidth could be reduced by 10% to 25% for compressible content (based on [benchmarks](https://quixdb.github.io/squash-benchmark/) as well as my compression [tool](https://tools.paulcalvano.com/compression-tester/)). This reduction would benefit the AI service as well as the many sites it fetches content from. Given that 60% of compressible requests are delivered via Brotli today, this is a sizable opportunity.

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">Service Tested</th>
      <th scope="col">Accept-Encoding</th>
      <th scope="col">Gzip</th>
      <th scope="col">Brotli</th>
      <th scope="col">zStd</th>
      <th scope="col">Forced Brotli</th>
      <th scope="col">Forced zStd</th>
      <th scope="col">Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT - Web</th><td>gzip, deflate, br</td><td>TRUE</td><td>TRUE</td><td>FALSE</td><td>TRUE</td><td>TRUE</td><td>ChatGPT did not advertise zStd, but could decode it.</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>various</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>Curl was used to decode responses</td></tr>
    <tr><th scope="row">ChatGPT - Desktop</th><td>gzip, deflate, br</td><td>TRUE</td><td>TRUE</td><td>FALSE</td><td>TRUE</td><td>TRUE</td><td>ChatGPT did not advertise zStd, but could decode it.</td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>gzip, br, zstd</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>Curl was used to decode responses</td></tr>
    <tr><th scope="row">Claude Web</th><td>gzip, deflate</td><td>TRUE</td><td>FALSE</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td>Brotli was not advertised, but the client was able to decode it when forced.</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>various</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>Response bodies were saved and decoded with brotli and zstd tools.</td></tr>
    <tr><th scope="row">Claude - Desktop</th><td>gzip, deflate</td><td>TRUE</td><td>FALSE</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td>Brotli was not advertised, but the client was able to decode it when forced.</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>gzip, compress, deflate, br</td><td>TRUE</td><td>TRUE</td><td>FALSE</td><td>TRUE</td><td>FALSE</td><td></td></tr>
    <tr><th scope="row">Gemini - Web</th><td>gzip, deflate, br</td><td>TRUE</td><td>TRUE</td><td>FALSE</td><td>TRUE</td><td>TRUE</td><td>zStd was not advertised, but the client was able to decode it when forced</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>deflate, gzip</td><td>TRUE</td><td>FALSE</td><td>FALSE</td><td>FALSE</td><td>FALSE</td><td>Antigravity said that libcurl can only decode deflate and gzip</td></tr>
    <tr><th scope="row">Google Search - Web</th><td>gzip, deflate, br</td><td>TRUE</td><td>TRUE</td><td>FALSE</td><td>TRUE</td><td>TRUE</td><td>zStd was not advertised, but the client was able to decode it when forced</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>gzip, deflate, br, zstd</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td></td></tr>
    <tr><th scope="row">DeepSeek - Web</th><td>gzip, deflate, br, zstd</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td>TRUE</td><td></td></tr>
  </tbody>
</table>
</div>

## Caching and Redirects

When it comes to caching, there is a pretty simple recommendation from a web performance perspective:  Cache as much as you can, as long as you can, as close to the user as you can. HTTP uses the `Cache-Control` response header to designate a resource as cacheable, and assigns a freshness lifetime to it with the `max-age` directive.   Caching avoids having to re-download a fresh response - reducing the time it takes to use it.

Let’s examine an example with a cacheable response from a random number generator. Fetching it twice via ChatGPT results in the same number. That certainly looks like a cached response.

![ChatGPT fetching tools.paulcalvano.com/random_num.php twice in the same conversation and returning the identical number 1493345168 both times.](/assets/img/blog/what-can-ai-link-fetchers-learn-from-web-performance/chatgpt-repeat-fetch-same-random-number.jpg)

When the URL is requested from a completely different browser and login session, the same number is returned. This tells me that it is using a shared cache, perhaps within the Envoy proxy.

![The same random_num.php URL fetched from a separate ChatGPT session, again returning 1,493,345,168 — evidence of a shared cache.](/assets/img/blog/what-can-ai-link-fetchers-learn-from-web-performance/chatgpt-same-random-number-different-session.jpg)

Now why would a random number generator return a cacheable response? If you examine the headers for that generator, it returns no `Cache-Control` or `Expires` headers. Based on that, a cache is permitted to reuse the response with a heuristic duration. I wrote about [HTTP Heuristic Caching](https://paulcalvano.com/2018-03-14-http-heuristic-caching-missing-cache-control-and-expires-headers-explained/) and how browsers handle this a while back. This confirms that not only does ChatGPT cache content, but it follows a similar heuristic as browsers do.

To test this, the agents were asked to perform the following tests:

- Fetch a resource that will respond with `Cache-Control: max-age=3600`. Then fetch it a second and third time. Measure how many requests were received by the server, and compare to how many requests the agent believed it sent.
- Fetch a resource that will respond with `Cache-Control: max-age=2` but also an ETag. Wait 5 seconds and fetch it a second time. Did the client send an If-None-Match request header?
- Fetch a resource that will respond without any caching headers. Fetch it a second and third time, waiting 5 seconds between requests. Measure how many requests were received by the server, and compare to how many requests the agent believed it sent.
- Fetch a resource that will return an HTTP 302 redirect, and measure whether a redirect chain of 3 requests will be followed.

Similar to other tests, the results here were mixed. ChatGPT, Claude Web, ClauDesktop and DeepSeek showed evidence of intermediary caches in front of their services.   Most of the other services sent requests for each test.

All services were able to follow the redirects.  And most of them reused existing connections during the redirect chain, which is similar to what would happen if you used the `-L` parameter with `curl`.

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">Service</th>
      <th scope="col">Caching w/ max-age</th>
      <th scope="col">Caching w/ eTag</th>
      <th scope="col">Heuristic Caching</th>
      <th scope="col">3 Hop Redirect Chain</th>
      <th scope="col">Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT - Web</th><td>YES</td><td>YES</td><td>YES</td><td>YES</td><td>Intermediary cache. 3 fetches were made, 1 was observed</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">ChatGPT - Desktop</th><td>YES</td><td>YES</td><td>YES</td><td>YES</td><td>Intermediary cache. 3 fetches were made, 1 was observed</td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">Claude - Web</th><td>YES</td><td>YES</td><td>YES</td><td>YES</td><td>Intermediary cache. 3 fetches were made, 1 was observed</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">Claude - Desktop</th><td>YES</td><td>YES</td><td>YES</td><td>YES</td><td>Intermediary cache. 3 fetches were made, 1 was observed</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">Gemini - Web</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">Google Search - Web</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td>service refused to run this test, but sent requests anyway. no caching was evident based on multiple requests observed server side</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>NO</td><td>NO</td><td>NO</td><td>YES</td><td></td></tr>
    <tr><th scope="row">DeepSeek - Web</th><td>YES</td><td>YES</td><td>YES</td><td>YES</td><td>Intermediary cache. 3 fetches were made, 1 was observed</td></tr>
  </tbody>
</table>
</div>

## Image Formats

For years [JPEG](https://jpeg.org/jpeg/) and [PNG](https://libpng.org/pub/png/) have been the dominant formats on the web. Over the years, usage of images has grown considerably and we can see that in the [HTTP Archive’s page weight report](https://httparchive.org/reports/page-weight). As of 2026, the median page weight for homepages has reached 3MB on desktop and 2.5MB on mobile and continues to grow. Images account for [a third of page weight](https://httparchive.org/reports/page-weight#bytesImg).

Over the past decade,newer image formats have helped to reduce the size of images. For example the [WebP](https://developers.google.com/speed/webp) and [AVIF](https://aomedia.org/specifications/avif/) formats can reduce images by 20%-30% while maintaining a relatively high image quality. Those formats are now considered baseline, and many sites will deliver them to supported clients.  [JPEG XL](https://jpegxl.info/) is a more recent format, and [support](https://caniuse.com/jpegxl) was added by Chrome and Firefox over the past few months.

When images are requested by a browser, requests usually include an `Accept` header to indicate which of the newer formats are supported. To test this, the agents were asked to perform the following tests:

- Fetch URLs that will each return either a JPEG, PNG, WebP or AVIF image. The content of these images contained a 4-digit number.
- On the server, check to see which Accept header was sent.
- Have the client attempt to decode the images and identify the number in the rendered image.

A few observations from these tests:

- ChatGPT’s Web and Work services were able to decode JPEG, PNG and WebP files.
- Claude Web and Desktop, Gemini Web, and DeepSeek fetched the images but were unable to decode images as their fetch pipelines did not support this.
- Curl does not decode images, and clients that used curl to make their requests wound up using another command-line tool to read the image contents.
- AI services are unlikely to be served modern formats based on their `Accept` headers.
  - ChatGPT’s Web and Desktop services advertised support for AVIF in their `Accept` header, but was unable to decode the format.
  - Other services advertised `*/*`, which many servers would not deliver a modern web format to.

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">LLM Service</th>
      <th scope="col">Accept header</th>
      <th scope="col">JPEG</th>
      <th scope="col">PNG</th>
      <th scope="col">WebP</th>
      <th scope="col">AVIF</th>
      <th scope="col">Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT Web</th><td class="accept">text/html,<wbr>application/xhtml+xml,<wbr>application/xml;q=0.9,<wbr>image/avif,<wbr>image/webp,<wbr>image/apng,<wbr>*/*;q=0.8,<wbr>application/signed-exchange;v=b3;q=0.9</td><td>PASS</td><td>PASS</td><td>PASS</td><td>Unable to Decode</td><td class="notes"></td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>*/*</td><td>PASS</td><td>PASS</td><td>PASS</td><td>PASS</td><td class="notes"></td></tr>
    <tr><th scope="row">ChatGPT Desktop</th><td class="accept">text/html,<wbr>application/xhtml+xml,<wbr>application/xml;q=0.9,<wbr>image/avif,<wbr>image/webp,<wbr>image/apng,<wbr>*/*;q=0.8,<wbr>application/signed-exchange;v=b3;q=0.9</td><td>PASS</td><td>PASS</td><td>PASS</td><td>Unable to Decode</td><td class="notes"></td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>*/*</td><td>PASS</td><td>PASS</td><td>PASS</td><td>PASS</td><td class="notes"></td></tr>
    <tr><th scope="row">Claude Web</th><td>*/*</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td class="notes"></td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>*/*</td><td>PASS</td><td>PASS</td><td>PASS</td><td>PASS *</td><td class="notes">Images were fetched, but the tool could not decode them.</td></tr>
    <tr><th scope="row">Claude - Desktop</th><td>*/*</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td class="notes">Claude claimed a server error with retries.   Test server saw 1 request for each asset.</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>text/markdown, text/html, */*</td><td>PASS</td><td>PASS</td><td>PASS</td><td>PASS</td><td class="notes">Web fetch tool did not decode images.  Images decoded via a image reader after download completed.</td></tr>
    <tr><th scope="row">Gemini Web</th><td>*/*</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td class="notes">Images were fetched, but the tool could not decode them.</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>*/*</td><td>PASS</td><td>PASS</td><td>PASS</td><td>PASS</td><td class="notes">Web fetch tool did not decode images.  Images decoded via a image reader after download completed.</td></tr>
    <tr><th scope="row">DeepSeek Web</th><td class="accept">text/html,<wbr>application/xhtml+xml,<wbr>application/xml;q=0.9,<wbr>*/*;q=0.8</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td>Unable to Decode</td><td class="notes"></td></tr>
  </tbody>
</table>
</div>

## Timeouts

From years of web performance research, we know that users have limited patience. We see this with bounce rates and the many websites that report impact to [business metrics](https://wpostats.com/) due to performance. AI services operate differently, but the requests are still triggered by end users. They were made by agents while the user waited.

To test this, the agents were asked to perform the following tests:

- Fetch a resource that waits 3 seconds before returning the response headers.
- Fetch a resource that waits 15 seconds before returning the response headers.
- Fetch a resource that will return the response headers immediately, and then slowly respond over 20 seconds.

During these tests, the following was observed:

- All of the agents were able to fetch the response with a 3 second delay.
- ChatGPT’s Web and Desktop services timed out at approximately 5.7 seconds, while the services using curl requests waited indefinitely.
- Claude’s Web and Desktop service timed out after 10 seconds, while the services using curl waited indefinitely.
  - Claude Desktop timed out after 10 seconds on the slow response body, but retried the request and waited longer.
- Gemini Web timed out at 7.4 seconds, while Antigravity’s curl client waited indefinitely.
- Perplexity did not time out any of the requests.
- DeepSeek timed out after 9.7s for the response header, and 5.3 seconds with a slow response body.

A future test that might be interesting to run would be to make requests to multiple hostnames concurrently and see if timeout behaviors change based on competing download times. For example, would a commerce bot be likely to abandon it if it received enough results from some of the sites it checked before others?

<div class="pc-table">
<table>
  <thead>
    <tr>
      <th scope="col">LLM Service</th>
      <th scope="col">3 second delay</th>
      <th scope="col">15 second TTFB</th>
      <th scope="col">Fast TTFB, 20s Body response</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">ChatGPT Web</th><td>Success</td><td>Gave up at 5.7s</td><td>Gave up at 5.7s</td></tr>
    <tr><th scope="row">ChatGPT Work - Web</th><td>Success</td><td>Success</td><td>Success</td></tr>
    <tr><th scope="row">ChatGPT Desktop</th><td>Success</td><td>Gave up at 5.3s</td><td>Gave up at 5.9s</td></tr>
    <tr><th scope="row">ChatGPT Codex - Desktop</th><td>Success</td><td>Success</td><td>Success</td></tr>
    <tr><th scope="row">Claude Web</th><td>Success</td><td>Gave up at 10s</td><td>Gave up at 10s, Success on retry</td></tr>
    <tr><th scope="row">Claude Code - Web</th><td>Success</td><td>Success</td><td>Success</td></tr>
    <tr><th scope="row">Claude Desktop</th><td>Success</td><td>Gave up at 10s</td><td>Gave up at 10s, Success on retry</td></tr>
    <tr><th scope="row">Claude Code - Desktop</th><td>Success</td><td>Success</td><td>Success</td></tr>
    <tr><th scope="row">Gemini Web</th><td>Success</td><td>Gave up at 7.4s</td><td>Gave up at 7.4s</td></tr>
    <tr><th scope="row">Gemini Antigravity - Desktop</th><td>Success</td><td>Success</td><td>Success</td></tr>
    <tr><th scope="row">Perplexity - Web</th><td>Success</td><td>Success</td><td>Success</td></tr>
    <tr><th scope="row">DeepSeek Web</th><td>Success</td><td>Gave up at 9.7s</td><td>Gave up at 5.3s</td></tr>
  </tbody>
</table>
</div>

## Conclusion

At a time when people are asking how they can optimize their websites for AI, I would counter that there are a few things AI clients can do to optimize for the modern web. Most modern web performance innovations have all stemmed from web developers having a better understanding of how clients fetched their content and the protocols utilized. Hopefully this sheds some light on how AI fetchers operate behind the scenes, and can kickstart some discussions on how they can optimize their fetches.

Combing all the results from this test, a best in class AI fetcher would do the following:

- Identify themselves with a User-Agent and fetch a robots.txt file before making requests.
- Leverage distributed architectures to enable fetches from locations close to the end user.
- Add a proxy layer similar to the Envoy service ChatGPT uses, which can enable HTTP/2 and connection reuse.
- Advertise support for Brotli compression, which can reduce payload sizes by 10-25% when making requests to sites that support it.
- Incorporate a caching layer to enable AI fetchers to reuse cacheable content.
- Support decoding of webp and AVIF images to reduce bandwidth from sites that serve optimized images.
- Exercise caution with timeouts. Long timeouts may make the agents susceptible to resource exhaustion attacks.

These optimizations are already supported by modern browsers and implemented by a large number of websites.  If AI fetchers adopted them, they could reduce bandwidth and server load for themselves as well as the sites they fetch content from. And as we have seen with web performance for many years, serving content with fewer bytes and fewer connections means more capacity and less energy consumption and lower costs. That still matters regardless of whether a human is accessing the content.

*This article represents my own views and opinions and not those of my employer.*

