# Platform facts

Last checked: 2026-12-22, through web search summaries. The pages themselves
were not opened.

X changes often. If this date is more than three months old and you can search
the web, check the limits again before you rely on them. If you can't, use what
is here and say in the plan that the numbers are from this date.

## Counting

| What | Counts as |
| --- | --- |
| Post without Premium | 280 at most |
| Any URL | 23, whatever its length |
| Emoji; Chinese, Japanese, or Korean character | 2 each |
| Attached media | 0 |

A bare filename such as `config.py` or `README.md` may turn into a link, because
`.py` and `.md` are also country domains. This is unconfirmed; avoid them, or
check in the composer.

## Media

| What | Limit | Confidence |
| --- | --- | --- |
| Video without Premium | 2:20 and 512 MB, MP4 or MOV | Good for the app. Reports of 20 minutes concern the API. |
| GIF | 15 MB, one per post | Good (X developer docs) |
| Image | 5 MB each | Good (X developer docs) |
| Images per post | 4 is always safe | X's docs now say 20; many guides still say 4 |

A 5–20 second clip stays far below all of these. Export a GIF as MP4 when it
gets near 15 MB: it will be smaller and look better.

## What is known about reach

**Replies count for much more than likes.** X publishes its ranking code. In the
autumn 2026 version a reply and a quote each weigh 5.0, a repost 1.0, and a like
between 0.5 and 0.7. The values change between versions; the order is the useful
part. Hence the question at the end of a post, and the hour of answering replies.
[param.rs](https://github.com/xai-org/x-algorithm/blob/main/home-mixer/params/param.rs)

**Video gets no visible bonus for being video.** The same file sets the weight for
a quality video view to 0. Video earns its reach by holding attention and
drawing replies, so a dull video loses to a striking still.

**The first post carries a thread.** One analysis of 98 accounts (November to
December 2026) found that first posts of threads got 1.84 times the author's
usual views, but post 2 got only 9% of post 1, and the last post 4%. It is one
study, and people may put their better work in threads.
[Medium](https://medium.com/@farid_plus/how-to-write-a-twitter-thread-in-2026-and-whether-threads-still-work-5582b2e111e7)

**Links are contested.** X says since July 2026 that links aren't penalized and
needn't go in a reply. A sample of 28,124 posts from 2026 agrees: link posts got
1.05 times the usual impressions. Buffer's older figures (August 2025) had the
typical link post from a regular account at zero engagement. Putting the link in
a reply also has a price: few people get that far.
[PPC Land](https://ppc.land/x-drops-year-old-link-penalty-musk-tells-zuckerberg-on-platform/),
[OpenTweet](https://opentweet.io/answers/does-x-penalize-links-2026),
[Buffer](https://buffer.com/resources/links-on-x/)

**Hashtags do little.** No reliable study was found that shows they add reach on
X. Common advice, Grok's included, is to use none, or one that joins an active
conversation, and that several at the end of a post do harm. That harm is
plausible but unmeasured.

**Small accounts start low.** Buffer's study of 18.8 million posts puts the median
post from a regular account under 100 impressions, and Premium accounts at about
ten times the reach of regular ones. Compare a post with the account's own usual
views, not with what others get.
[Buffer](https://buffer.com/resources/x-premium-review/)
