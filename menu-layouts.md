---
layout: default
title: Menu Layouts
nav_order: 3
last_modified_date: 2024-08-15T16:19:08+0000
---

# Menu Layouts
{: .no_toc }

Mortar Menu comes with eight predefined layouts which cover almost every kind of menu you may have seen.

**Table of Content**

1. Horizontal Menu
{:toc}

The basic steps for all layouts are:

1. Add a menu layout into a Column or a Container.
2. Add menu items into the Items Wrapper.
![basic menu structure]({{'/assets/images/basic-structure.png' | relative_url}})

## 1. Horizontal Menu

![horizontal menu]({{'/assets/images/mm-horizontal-menu.png' | relative_url}})

It's straightforward to work with. Just add the menu layout, add menu items into the Items Wrapper and you're good to go.

## 2. Vertical Menu

![vertical menu]({{'/assets/images/mm-vertical-menu.png' | relative_url}})

A note about this layout:

1. To set a custom width for a submenu, please select "Custom" on the "Width As" control of a submenu.

## 3. Off-Canvas Menu

![off-canvas menu]({{'/assets/images/mm-offcanvas-menu.png' | relative_url}})

Some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. Another control on the General control group is "Vertical Submenu" - when enabled, submenus will be rendered as submenus of the Vertical Menu. The main purpose is to create something like this:

![multi-level vertical submenus]({{'/assets/images/multi-level-vertical-mega-submenus.webp' | relative_url}})

## 4. Paged Off-Canvas Menu

![multi-level vertical submenus]({{'/assets/images/mm-paged-menu.webp' | relative_url}})

Some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. On the builder, to keep menu content editable, submenus are not paged. Submenus will be displayed as in an Off-Canvas Menu. Please check on the frontend for a correct layout.

# 5. Fullscreen Menu

![fullscreen menu]({{'/assets/images/mm-fullscreen-menu.webp' | relative_url}})

Some notes about this layout:

1. On the General control group, switch on "Keep Canvas Open While Editing" to keep the Off-Canvas open while editing.
2. You can move the Items Wrapper around like this:

![movable items wrapper]({{'/assets/images/movable-items-wrapper.png' | relative_url}})

# 6. Tabbed Menu

![tabbed menu]({{'/assets/images/mm-tabbed-menu.webp' | relative_url}})

This menu layout is for nested tabs inside a Mega Submenu only. It's not a stand-alone menu and is for Desktop only.

A note about this layout:

1. You don't need to divide columns. Just add the Tabbed Menu directly into a Container. Normal Submenus will inherit the width of the Items Wrapper and the last submenu will automatically take remaining width of the container.

![tabbed menu inside a container]({{'/assets/images/mm-tabbed-inside-container.png' | relative_url}})

# 7. Dock Menu

![dock menu]({{'/assets/images/mm-dock-menu.webp' | relative_url}})

This menu layout is for both Desktop and Mobile.

A note about this layout:

1. Currently, inside a Dock Menu, mega content of a submenu accepts Section templates only:

![dock menu - mega templates]({{'/assets/images/dock-mega-templates.png' | relative_url}})

# 8. Dropdown Menu

![dropdown menu]({{'/assets/images/dropdown-menu.png' | relative_url}})

It's straightforward to work with. Just add the menu layout, add menu items into the Items Wrapper and you're good to go.
