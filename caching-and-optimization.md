---
layout: default
title: Caching & Optimization
nav_order: 5
last_modified_date: 2024-04-28T16:08:08+0000
---

# Caching & Optimization
{: .no_toc }

Elemental Menu has been developed with performance in mind. Everything is well optimized. Nothing to worry about.

There're two UX issues you might have when using Elemental Menu with a caching plugin. In this document, we use WP-Rocket as an example.

**Table of Content**

1. Mobile Menu not showing
{:toc}

## 1. Mobile Menu not showing

This often happens when you enabled "Disable Double-Rendering" but didn't enable "Separate cache files for mobile devices" on WP-Rocket:

![WP-Rocket - Separate cache files for mobile devices]({{ '/assets/images/wp-rocket-separate-mobile-cache.png' | relative_url }})

When "Disable Double-Rendering" enabled, menu will be rendered based on real users' device, not the screen width. Meanwhile, if "Separate cache files for mobile devices" is not enabled, WP-Rocket only caches Desktop Menu.

So, to fix the issue, make sure that you enable "Separate cache files for mobile devices".

## 2. Toggle Button not working (Double clicks issue)

You may read a detailed article explaining the root cause and solutions [here](https://wpclevel.com/blog/2021/11/how-to-fix-menu-toggle-double-clicks-issue.html).

Basically, this often happens when you enabled "Delay JavaScript execution", either via a caching plugin or a plugin like [Flying Scripts plugin](https://wordpress.org/plugins/flying-scripts/). And while being delayed, there's no script to handle the very first user interaction.

![WP-Rocket - delay javascript execution](https://static.wpclevel.com/img/wp-rocket-delaying-js-execution.png)

To fix the issue:

First, copy and paste the following script into your theme footer (before the closing `</body>` tag).

```js
<script id="timingDelayExecution">
// 500 milliseconds after a page loaded, trigger a fake user interaction.
if ('ontouchstart' in window || navigator.maxTouchPoints > 0 || navigator.msMaxTouchPoints > 0) {
	window.onload = () => setTimeout(() => window.dispatchEvent(new Event('touchend')), 500); // 500 milliseconds
}
</script>
```

Then, exclude the `timingDelayExecution` script from Delay JavaScript Execution:

![WP-Rocket - excluded timingDelayExecution script](https://static.wpclevel.com/img/timing-delay-js-execution.png)

That's it!
