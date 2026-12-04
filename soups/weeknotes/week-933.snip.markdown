Week 933
========

Hello! 

[Chris](/chris-roos) and I head off to visit family in far-flung places this weekend, so we'll be leaving GFR in [James](/james-mead)'s capable hands until 2027. Thanks James. 

As a consequence of the early finish to the year we've had a pretty packed week. There's a few potential projects in the pipeline for next year so we've been having discussions, filling in forms and reading documents about those. 

We've also tried to wrap up some work on Mavis so that our mince-pie addled brains will be able to make sense of it in the new year. Chris and I paired on a change to make it easier to associate a child with multiple contacts. It's important that when we seek consent to vaccinate a child that we contact the right people. Schools have good records of that information and we want to make it easier for them to provide us with it. Contact information is one of those areas where our existing model (children have up to two parental contacts) doesn't always map well to what schools tell us. 

I've done a little bit of work on [jam](https://jam.coop) today. We've been seeing an increase in automated sign-ups to the service (just one of the many wonderful gifts "AI" has given us in 2026!) and as a result people have been marking our "verify your email address" emails as spam. This [ACM paper](https://cacm.acm.org/practice/subscription-bombing-email-under-attack/) was useful in explaining why this might be happening (fraudsters often "bomb" a target's email inbox so that emails indicating they are the target of fraud go unnoticed) but there's no obvious single fix. I introduced a [bit of friction](https://github.com/freerange/jam-coop/commit/e8b6d29318341551347d523905306e8da140476d) to the sign up flow to make verifying an email address require an extra step. I also tweaked the wording of the email to encourage recipients to ignore it if it's not meant for them. We'll see if this helps, but I suspect it could be the start of a long and ultimately futile battle.

## Interesting things we found

- [Matthew Somerville talks about traintimes.org.uk](https://www.youtube.com/watch?v=4S0RLnOtqN4). If all websites could be like this one, the world would be a much better place. 
- [HTML Sanitizer API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API). I didn't know this existed, shame its support is a little patchy at the moment.
- [Can generative AI be made ethical?](https://www.tbray.org/ongoing/When/202x/2026/11/24/Can-AI-Be-Ethical). In a word? No. A useful breakdown of the myriad issues with this technology by Tim Bray.
- [Laura Off Route](https://www.youtube.com/@LauraOffRoute). The adventures of someone who recently discovered climbing and is tackling some of the UK's traditional routes. 

:name: week-933
:updated_at: 2026-12-04 15:39:55.795165831 +00:00
:created_at: 2026-12-04 15:39:55.795165230 +00:00
:render_as: Blog
:kind: blog
:is_page: true
:written_with: markdown
:author: chris-lowis
:page_title: Week 933
:extension: markdown
