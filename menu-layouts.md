---
layout: default
title: Predefined Menu Layouts
nav_order: 3
last_modified_date: 2024-08-15T16:19:08+0000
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

It's straightforward to work with. Just add menu items, submenus and you're good to go.

## 2. Vertical Menu

![vertical menu]({{'/assets/images/mm-vertical-menu.png' | relative_url}})

This menu layout is for Desktop only.

It's straightforward to work with. Just add menu items, submenus and you're good to go.

## 3. Off-Canvas Menu

![off-canvas menu]({{'/assets/images/mm-offcanvas-menu.png' | relative_url}})

This menu layout is for both Desktop and Mobile.

There're some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. Another control on the General control group is "Vertical Submenu" - when enabled, submenus will be rendered as submenus of the Vertical Menu. The main purpose is to create something like this:

![multi-level vertical submenus]({{'/assets/images/multi-level-vertical-mega-submenus.webp' | relative_url}})

## 4. Paged Off-Canvas Menu

![multi-level vertical submenus]({{'/assets/images/mm-paged-menu.webp' | relative_url}})

This menu layout is for both Desktop and Mobile.

There're some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. On the builder, to keep menu content editable, menu layout is just partially rendered. Please check on the frontend for a complete menu.

# 5. Fullscreen Menu

![fullscreen menu]({{'/assets/images/mm-fullscreen-menu.webp' | relative_url}})

This menu layout is for both Desktop and Mobile.

There're some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. You can move the Menu Items Wrapper around like this:

![movable items wrapper]({{'/assets/images/movable-items-wrapper.png' | relative_url}})

# 6. Tabbed Menu

![tabbed menu]({{'/assets/images/mm-tabbed-menu.webp' | relative_url}})

This menu layout is for nested tabs inside a Mega Submenu only.

There're some notes about this layout:

1. On the builder, to keep content editable, the menu is just partially rendered. Please check on the frontend for a complete menu.
2. You don't need to divide columns. Just add the menu directly into a Container, add menu items and submenus. Normal Submenus will inherit the width of the Menu Items Wrapper. The last submenu will take remaining width.

![put tabbed menu inside a container]({{'/assets/images/mm-tabbed-inside-container.png' | relative_url}})

# 7. Dock Menu

![dock menu]({{'/assets/images/mm-dock-menu.webp' | relative_url}})

This menu layout is for both Desktop and Mobile.

There're some notes about this layout:

1. Because of DOM modified, click on a Submenu on the Structure panel won't show it. Please click on its Parent Menu Item instead.
2. Currently, inside a Dock Menu, Mega content of a submenu only accepts Section templates:

![dock menu - mega templates]({{'/assets/images/dock-mega-templates.png' | relative_url}})

# 8. Dropdown Menu

![dropdown menu]({{'/assets/images/dropdown-menu.png' | relative_url}})

This menu layout is for both Desktop and Mobile.

It's straightforward to work with. Just add menu items, submenus and you're good to go.
