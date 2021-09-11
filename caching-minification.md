---
layout: default
title: Caching & Minification
nav_order: 5
last_modified_date: 2021-09-09T17:45:08+0000
---

# Caching & Minification
{: .no_toc }

There're a few issues you might have when using Elemental Menu with caching plugins. In this article, we use WP-Rocket as an example.

**Table of Content**

1. Mobile Menu not showing
{:toc}

## 1. Mobile Menu not showing

This often happens when you enabled ["Disable Double Rendering"](/adjust-menu-settings/#11-general-section) but don't enable "Separate cache files for mobile devices" on WP-Rocket:

![WP-Rocket - Separate cache files for mobile devices]({{ '/assets/images/wp-rocket-separate-mobile-cache.png' | absolute_url }})

As we mentioned before, when "Disable Double Rendering" enabled, menu will be rendered based on users' device, not the viewport. Meanwhile, if "Separate cache files for mobile devices" is not enabled, WP-Rocket only caches Desktop version of Elemental Menu.

So, to fix the issue, make sure that you enable separate cache files for Mobile.

## 2. Toggle Button not working

This often happens when you enabled "Delay JavaScript execution", either via WP-Rocket or a plugin like [Flying Scripts plugin](https://wordpress.org/plugins/flying-scripts/):

![WP-Rocket - delay javascript execution]({{ '/assets/images/p-rocket--delay-js.png' | absolute_url }})

To fix the issue:

1. Add the following script into the footer of your theme (before the closing `</body>` tag).
```html
<script id="elemental-menu-bypass-delay">
    function showElementalMenu(a) {
        a.stopImmediatePropagation();
        let b = document.querySelector(".emm14"), c = document.querySelector(".emm15");
        a.currentTarget.setAttribute("aria-pressed", !0);
        a.currentTarget.setAttribute("aria-expanded", !0);
        a.currentTarget.classList.add("emm57");
        c.classList.add("emm52");
        b.style.display = "block";
        a.currentTarget.removeEventListener("click", showElementalMenu, !0);
    }
    window.addEventListener("DOMContentLoaded", () => document.querySelector(".emm13").addEventListener("click", showElementalMenu, !0));
</script>
```
2. Exclude the `elemental-menu-bypass-delay` script from delaying execution.
