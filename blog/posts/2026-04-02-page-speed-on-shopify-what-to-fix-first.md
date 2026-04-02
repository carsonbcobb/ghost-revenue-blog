---
title: "Page Speed on Shopify: What to Fix First"
description: "Cover the biggest page speed killers on Shopify: unoptimized images, too many apps, render-blocking scripts, heavy theme code, and third-party tracking scripts"
date: 2026-04-02
permalink: /blog/2026-04-02-page-speed-on-shopify-what-to-fix-first/
tags: ["Shopify","Performance","CRO"]
---

Every Shopify store we audit has a page speed problem. Some are catastrophic, some are manageable, but none are clean. And the pattern is almost always the same: a store that started lean got features added one by one over 18 months, and nobody was keeping score. Now the homepage takes 6 seconds to load on mobile and the team wonders why add-to-cart rates dropped.

Page speed is not a technical vanity metric. It directly affects conversion rate, paid media efficiency, and SEO. Google's Core Web Vitals are a ranking factor. A one-second improvement in load time can move conversion rates by 2 to 3 percent on mobile, which compounds fast when you're spending five figures a month on ads. We prioritize it in almost every CRO engagement we run.

Here is how we think about what to fix first.

## Images Are Almost Always the Biggest Offender

When we run a store through PageSpeed Insights or GTmetrix for the first time, unoptimized images are almost always the top issue. We routinely find product images uploaded at 3000 by 3000 pixels, sitting at 4MB per file, being served to a mobile device that displays them at 400 pixels wide. That is not an edge case. That is the default behavior of most stores that don't have a documented upload standard.

The fix here is concrete. Every image should be compressed and served in WebP format. Shopify's CDN does handle some of this automatically if you use the `image_url` filter in Liquid with a width parameter, but a lot of themes and custom sections bypass this entirely and serve the raw uploaded file. We check for that directly in the theme code during audits.

For existing image libraries, tools like Crush.pics or TinyIMG can batch-process your catalog. For new uploads, set a standard: product images at 2048 pixels wide maximum, compressed below 500KB before upload. Hero images and lifestyle shots are the worst offenders because they're large and they load above the fold.

Lazy loading for below-the-fold images is also something we verify is actually implemented, not just assumed. Many themes claim to support it but load everything on page initialization anyway.

## App Bloat Is Cumulative and Nobody Notices Until It's Bad

The average Shopify store we audit has between 15 and 25 apps installed. Of those, three to five are often completely unused but still injecting JavaScript into every page load. Apps don't always clean up after themselves when you stop using them, and many continue loading their scripts even if you have no active widgets or features turned on.

The audit we run here is simple. We open Chrome DevTools, go to the Network tab, filter by JS, and look at what's loading. Then we cross-reference that list against what's actually active in the store. Abandoned cart apps, review widgets, loyalty programs, upsell tools, these all add weight. A single app like a full-featured upsell suite can add 300 to 500 milliseconds of blocking time on its own.

The other thing we check is script loading order. ReCharge, Klaviyo, Gorgias, and similar tools each add JavaScript to the storefront. Some of them load synchronously by default, which means the browser stops rendering the page until that script downloads and executes. That's preventable. Most third-party scripts can be deferred or loaded asynchronously without breaking their functionality, but it requires someone to actually configure it rather than accepting the default installation.

If you're running Shopify Plus, the checkout extensibility tools give you more control here. On standard Shopify, you're working within tighter constraints, but you still have options in the theme's script loading architecture.

## Heavy Theme Code Punishes You on Every Page

Premium themes from the Shopify Theme Store ship with enormous feature sets because they need to appeal to every buyer. That means animations, mega menus, advanced filtering, video support, custom section types, and a dozen other features that most stores never use. All of that code loads anyway.

We've audited stores running themes like Prestige or Impulse where the theme JavaScript bundle alone is over 800KB before any apps are added. That's a significant baseline to work from. The right move is not always to rebuild the theme. Sometimes it's auditing which theme features are actively in use and disabling or removing the rest.

For stores with a dedicated developer, we recommend a theme audit pass specifically looking at unused section types, disabled feature flags in the theme settings, and any custom code added by previous developers that is no longer connected to anything live. We've found abandoned A/B test code, removed popup scripts, and broken integrations that were still loading on every page.

If you're rebuilding or migrating themes, choosing a leaner base like Dawn and building up is a better approach than starting with a feature-heavy premium theme and trying to strip it down.

## Third-Party Tracking Scripts Deserve Their Own Review

Google Analytics 4, Meta Pixel, TikTok Pixel, Pinterest Tag, Bing Ads, Northbeam, Triple Whale. We regularly see stores running six or more tracking scripts, and several of them are loaded through Shopify's Additional Scripts section in a way that blocks rendering.

The cleanest approach is loading all third-party scripts through Google Tag Manager with proper async loading configured. This gives you one loading point, better control over firing conditions, and easier auditing. We've seen stores cut 400 to 600 milliseconds off their Time to Interactive just by moving from inline script tags in the theme to GTM with deferred loading.

The second thing we look for is redundant tracking. Stores that have gone through an agency transition or a platform change sometimes have two versions of the same pixel running, an old one in the theme and a new one in GTM. That doubles the load without adding any data value. We find this more often than you'd expect.

Server-side tagging through GTM is worth exploring for high-volume stores. It offloads tracking work from the browser and reduces the number of client-side scripts firing, which improves both speed and data accuracy. It's a more involved implementation but the performance benefit is real.

## The Fix Priority Order We Actually Use

When we're working through a store audit, we sequence fixes by impact and implementation effort. This is the order we recommend:

First, image optimization. It's high impact, low technical risk, and can be done without touching code in most cases. Do this before anything else.

Second, unused app removal. Go through your app list, identify anything inactive, and uninstall it properly rather than just disabling it. Check in DevTools afterward to confirm the scripts are gone.

Third, third-party script consolidation into GTM with async loading. This requires a developer but the implementation is well-documented and the payoff is consistent.

Fourth, theme code audit for dead features and unused sections. This is more variable in effort but often uncovers meaningful weight.

Fifth, advanced items like server-side tagging, image CDN configuration, or critical CSS inlining. These are higher effort and context-dependent.

A store that works through this list in order will typically move from a PageSpeed Insights mobile score in the 30s or 40s to the 60s or 70s. That range tends to correspond to real improvements in conversion rate and paid media performance, not just a number on a dashboard.

If you want a second set of eyes on your store's speed issues alongside a full conversion audit, we're happy to walk through what we find. Reach out to the Ghost Revenue team and we can talk through where your store stands.
