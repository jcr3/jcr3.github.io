### Ditching the Algorithm and Cleansing your Browser
<h4 class="date">
    December 3, 2026
</h4>

<article>

&emsp;Big companies try very hard to keep us on their websites for as long as possible. It makes them money but it makes us depressed. I, however, am glad to report that I've found a way to remove algorithmic feeds or any other 'feature' that isn't serving you, and hopefully gain back some stolen time.

> The zeroth step is to start using a browser to access anything like Instagram or Youtube rather than specific apps. This already might be enough friction to get some time back.    

The first step is to download the [UBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/) browser extension, which also comes with the best ad blocking out there. Google is bad for many reasons but one of them is that they don't let you get this extension. I use and recommend Firefox with the DuckDuckGo search engine enabled. You can also disable all AI features with this setup witch is a bonus!

UBlock lets you block individual elements on any website. I won't dive into the specifics, but if you have a basic understanding of HTML and CSS you can do this. Use inspect element on any website to find the specific parts you don't like, note their id or classes the uniquely identify them, and use that information to blitz it from your world.

> Format the rule like: `website.com##elementType#id.class1.class2:remove()`

Here are some I've already done that you can apply. To do this, copy the lines below into the 'Custom Filters' section on the 'My filters' tab of the UBlock settings/options page, and then press the 'Apply Changes' button. I also highly recommend the [Hide Youtube Shorts](https://addons.mozilla.org/en-US/firefox/addon/hide-youtube-shorts/), [Youtube Search Fixer](https://addons.mozilla.org/en-US/firefox/addon/youtube-suite-search-fixer/), and [Return YouTube Dislike](https://addons.mozilla.org/en-US/firefox/addon/return-youtube-dislikes/) extensions.

</article>
<br>
<section>
For desktop:

```
! Remove the evilly named not actual upsell blocking pop up from Reddit when not signed in
reddit.com##div#desktop-dynamic-upsell-dialog:remove()
reddit.com##body:watch-attr(class):remove-class(rpl-scroll-lock)
reddit.com##div.m-md.bg-neutral-background-weak.p-md.relative.overflow-hidden:remove()
reddit.com##aside#answers-suggested-queries-pdp:remove()
reddit.com##pdp-right-rail:remove()

! The Ebay live carousel is gross
ebay.co.uk##div.live-event-video-carousel__container:remove()
```

For Mobile:

```
! Get rid of reels tab, explore tab, and main feed. You can still see stories, get messages, search accounts, post stuff (not with music through -_- ), and see your chronological feed by pressing the Instagram logo
instagram.com##a[href="/reels/"]:upward(3)
instagram.com##:not(:matches-path(/?variant=following)) .x1nhvcw1.x1oa3qoh.x6s0dn4.xqjyukv.xdt5ytf.x2lah0s.x1c4vz4f.xryxfnj.x1plvlek.x1uhb9sk.xbiv7yw.x16uus16.x1ga7v0g.x15mokao.x78zum5.xjbqb8w.x9f619
instagram.com##.x78zum5.xdt5ytf.x11lt19s.x1n2onr6.xph46j.xsybdxg.x194l6zq 

! Get rid of home page and suggested videos. You can still watch videos from your subscriptions and search
m.youtube.com##[tab-title="Home"]
m.youtube.com##.fullscreen-controls
m.youtube.com##.fullscreen-watch-next-entrypoint-wrapper

! Kind of specific one for me where the video player wasn't aligned correctly, use if you have the same problem :)
m.youtube.com##.player-api:matches-media((orientation: landscape)):style(height: 100vh !important; max-height: 100vh !important;)
m.youtube.com##.html5-main-video:matches-media((orientation: landscape)):style(height: 100vh !important; width: auto !important; left: 50% !important; transform: translateX(-50%) !important)

! Get rid of Reddits evil marketing so you can actually use the product
reddit.com##app-upsell-blocking-bottom-sheet-direct:remove()
reddit.com##app-upsell-blocking-bottom-sheet-seo:remove()
reddit.com##div#xpromo-small-header:remove()
reddit.com##div.configured-xpromo:remove()
```

</section>
<br>
<section>
After applying these my social media time dropped to nearly zero without ever feeling like I'm missing out on anything, and I now have way more time to stare at the wall instead of my phone.

<p style='text-align: right; padding-right: 20%; margin: 0;'>-JC3</p>

</section>