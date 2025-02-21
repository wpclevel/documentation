---
layout: default
title: Edit A Menu Item
nav_order: 4
last_modified_date: 2025-01-14T22:08:08+0000
---

# Edit A Menu Item
{: .no_toc }

**Table of Content**

1. Tips
{:toc}

## 1. Tips

1. Controls of a menu item have higher priority than controls of a Menu Layout.
2. Changing the element name & hit ENTER will automatically change the menu item label as well:

<video type="video/mov" src="https://static.wpclevel.com/vid/mortar-menu-synchronized-label.mov" width="100%" height="auto" autoplay muted loop playsinline preload="true"></video>

## 2. Edit A Childless Menu Item

When clicking on a Childless Menu Item, your screen may look like this:

![editing a childless menu item]({{ '/assets/images/edit-childless-menu-item.png' | relative_url }})

Mortar Menu supports common coponents for a menu item such as: Label, Icon, Badge and Featured Image.

Currently, Featured Image works inside a Fullscreen Menu only.

## 3. Edit A Parent Menu Item

Besides the components of a Childless Menu Item, a Parent Menu Item supports Submenu:

![editing a parent menu item]({{ '/assets/images/editing-parent-item.png' | relative_url }})

You can nest any elements inside the Submenu (make sure to enable Mega first):

![editing a submenu]({{ '/assets/images/editing-submenu.png' | relative_url }})

Or even use the Query Loop to query custom menu items:

![submenu query loop]({{ '/assets/images/submenu-query-loop.png' | relative_url }})

Some notes when editing a Submenu:

1. Make sure to enable Mega and wrap content inside a Container element when building a Mega Submenu. Else, it won't be rendered correctly.
2. To create Normal Submenus, just nest menu items inside the Submenu element. Don't enable Mega.
3. When enable Mega, you will see a "Slide Templates" control. This control is to add slides into a Submenu of a Dock menu (using the Dock Menu layout - you can learn about this layout on the [Menu Layouts](/docs/mortar-menu/menu-layouts/#7-dock-menu) page).
