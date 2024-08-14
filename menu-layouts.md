---
layout: default
title: Menu Layouts
nav_order: 2
last_modified_date: 2024-08-14T16:19:08+0000
---

# Menu Layouts
{: .no_toc }

Mortar Menu separates layouts into dedicated elements to make things lighter and easier to edit.

**Table of Content**

1. Horizontal Menu
{:toc}

## 1. Horizontal Menu

![horizontal menu]({{'/assets/images/mm-horizontal-menu.png' | relative_url}})

This menu layout is for Desktop only.

It's straightforward to work with. Just add the menu, add menu items and adjust things with its controls.

## 2. Vertical Menu

![vertical menu]({{'/assets/images/mm-vertical-menu.png' | relative_url}})

This menu layout is for Desktop only.

It's straightforward to work with. Just add the menu, add menu items and adjust things with its controls.

## 3. Off-Canvas Menu

![off-canvas menu]({{'/assets/images/mm-offcanvas-menu.png' | relative_url}})

This menu layout is for both Desktop and Mobile.

There're some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. Another control on the General control group is "Vertical Submenu" - when enabled, submenus will be rendered as submenus of the Vertical Menu. The main purpose is to create something like this:

![multi-level vertical submenus]({{'/assets/images/multi-level-vertical-mega-submenus.webp' | relative_url}})


## Tips & Notes

* You can add any elements into the Mortar Menu element as direct children, not just menu items.

* While editing menu layouts having Off-Canvas or Dropdown panel, you can enable "Keep Menu Open While Editing" to streamline changes:

![keep off-canvas open]({{'/assets/images/keep-menu-open.png' | relative_url}})

* For Fullscreen Menu, you must wrap menu items inside another Mortar Menu element. Else, things won't work properly.

![keep menu items wrapped]({{'/assets/images/keep-menu-items-wrapped.png' | relative_url}})
