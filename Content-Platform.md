
# Design
This website will be built by engineering team from start to finish. No external resources will be used for this, we will heavily rely on UX/UI guidelines that we already have. 

https://github.com/saberespoder/sep-guidelines

![](https://github.com/saberespoder/officespace/blob/master/sepcontent/Screen%20Shot%202017-02-15%20at%2023.32.01.png)

![](https://github.com/saberespoder/officespace/blob/master/sepcontent/Screen%20Shot%202017-02-15%20at%2023.31.52.png)

# Overview
Speed of execution on this project will be achieve by not building anything on our own. We will use open-source frameworks Middleman to create a blog platform and all plugins that go along with it. Our own UX/UI guidelines will be used to minimise work on website design. We will use Contenful service to manage dynamically content on a website. CircleCi or Travis CI will be used to update our website. AWS will be our highly available cloud storage provider.
Website will require low maintenance and will be really fast and SEO efficient since it’s a static blog engine. It also means we don’t have to worry about hackers, server load and it will not affect our main servers. All integration with SEP platform will be provided through service API and RSS feeds.
Automatic publishing to Social Service should be provided by Contenful, backup plan is to use Buffer. 
Use a separate domain for this project: http://blog.saberespoder.com or http://content.saberespoder.com

# Goals
* Should provide effective publishing platform for promotional content in Spanish
* Should be SEO optimised
* Mobile first
* Should be fast to build and low maintenance

# Tools (all open source)
* Middleman - https://middlemanapp.com/
* Middleman Blog - https://github.com/middleman/middleman-blog
* Middleman Aws - https://github.com/alienfast/middleman-aws
* Contentful Middleman - https://github.com/contentful/contentful_middleman

# Services
* https://www.contentful.com/ - content management platform
* http://circleci.com - will publish and update website, then data in contentful platform was changed
* AWS

# Proposed Roadmap

## Version 1 (2 weeks)
* Publishing articles - from contentful platform
* Roles - managed through contentful platform
* Social network sharing
* Front-end website
* Rss feed
* Provide links to our SEP platform, twitter and facebook

## Version 2 (2 weeks)
* Script to move content from sepcontent, to new content platform
* Email subscription ( getdrip.com, postmark.com or sendgrid - your choice)
* SMO: All articles have to contain `og` meta tags to be shareable with expected titles, descriptions and images: https://blog.kissmetrics.com/open-graph-meta-tags/
* SEO: should have structured data:
* SEO: Structured data is presented for better indexing speed https://search.google.com/structured-data/testing-tool/u/0/
* SEO: Should rank 100% at https://developers.google.com/speed/pagespeed
* SEO: Should have description tags and other required by google

## Version 3 (2 week)
* Build a search using DuckDuckGo or Google
* Publishing through SEP platform
* SEO: Connected with SEP facebook account
* SEO: SSL enabled
