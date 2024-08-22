---
layout: default
title: Edit A Menu Item
nav_order: 2
last_modified_date: 2024-08-19T10:08:08+0000
---

# Edit A Menu Item
{: .no_toc }

**Table of Content**

1. Tips
{:toc}

## 1. Tips

1. Controls of a menu item have higher priority than controls of Menu Layout.
2. Changing the element label will change the menu item label automatically:

<video type="video/mov" src="https://static.wpclevel.com/vid/mortar-menu-synchronized-label.mov" width="100%" height="auto" autoplay muted loop playsinline preload="true"></video>

## 2. Edit A Childless Menu Item

When clicking on a Childless Menu Item, your screen may look like this:

![editing a childless menu item]({{ '/assets/images/edit-childless-menu-item.png' | relative_url }})

Mortar Menu supports common coponents for a menu item such as: Label, Icon, Badge and Featured Image.

Currently, Featured Image works inside a Fullscreen Menu, Horizontal Menu and Vertical Menu only.

**Don't nest any element inside a Childless Menu Item!*

## 3. Edit A Parent Menu Item

Besides the components of a Childless Menu Item, a Parent Menu Item supports Submenu:

![editing a parent menu item]({{ '/assets/images/editing-parent-item.png' | relative_url }})

You can nest any elements inside the Submenu:

![editing a submenu]({{ '/assets/images/editing-submenu.png' | relative_url }})

**Make sure to enable Mega when building a Mega Submenu. Else, it won't be rendered correctly**.

**For Normal Submenus, just nest menu items directly inside the Submenu container, no need to enable Mega**.

When enable Mega, you will see a "Slide Templates" control. This control is to add sliding templates to a Submenu of a Dock menu (using the Dock Menu layout - you will learn about this layout on the [Menu Layouts](/docs/mortar-menu/menu-layouts) page).
