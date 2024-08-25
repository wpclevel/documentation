---
layout: default
title: Caching & Optimization
nav_order: 7
last_modified_date: 2024-07-27T16:08:08+0000
---

# Caching & Optimization
{: .no_toc }

Mortar Menu has been developed with performance in mind. Everything is well optimized.

There's one issue you might have when using Mortar Menu with a caching plugin. In this document, we use WP-Rocket as an example.

**Table of Content**

1. Toggle Button not working (Double clicks issue)
{:toc}

## 1. Toggle Button not working (Double clicks issue)

You may read a detailed article explaining the root cause and solutions [here](https://wpclevel.com/blog/2021/11/how-to-fix-menu-toggle-double-clicks-issue.html). We use Elementor for demonstration there but it's the same for Bricks.

Basically, this happens when you enabled "Delay JavaScript execution". And while being delayed, there's no script to handle the very first user interaction.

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
