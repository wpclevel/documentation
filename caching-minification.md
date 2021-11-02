---
layout: default
title: Caching & Minification
nav_order: 5
last_modified_date: 2021-09-09T17:45:08+0000
---

# Caching & Minification
{: .no_toc }

Elemental Menu works well with all caching & minification plugins out there.

There're a few issues you might meet when using Elemental Menu with a caching plugin. In this article, we use WP-Rocket as an example.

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

![WP-Rocket - delay javascript execution](https://static.wpclevel.com/img/wp-rocket-delaying-js-execution.png)

To fix the issue:

1. Add the following script into the footer of your theme (before the closing `</body>` tag).
```js
<script id="showElementalMenu">
 function showElementalMenu(d){
     if(typeof elementorFrontend === "undefined" || !elementorFrontend.elementsHandler) {
		 setTimeout(() => d.target.closest(".emm13").click(), 100);
		 return;
	 }
     d.stopImmediatePropagation();
     let a = document.querySelector(".emm14"),
		 b = document.querySelector(".emm15");
     d.currentTarget.setAttribute("aria-pressed", !0);
	 d.currentTarget.setAttribute("aria-expanded", !0);
	 d.currentTarget.classList.add("emm57");
	 b.classList.add("emm52");
	 a.style.display="block";
	 d.currentTarget.removeEventListener("click", showElementalMenu, !0);
 }
 window.addEventListener("DOMContentLoaded", () => {
	 let toggleBtn = document.querySelector(".emm13");
	 toggleBtn && toggleBtn.addEventListener("click", showElementalMenu, !0);
 });
</script>
```
2. Exclude the `showElementalMenu` script from minification:

![WP-Rocket - excluded inine js](https://static.wpclevel.com/img/wp-rocket-combine-js.png)
