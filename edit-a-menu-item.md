---
layout: default
title: Edit A Menu Item
nav_order: 2
last_modified_date: 2024-07-27T10:08:08+0000
---

# Edit A Menu Item
{: .no_toc }

**Table of Content**

1. Edit A Childless Menu Item
{:toc}

## 1. Edit A Childless Menu Item

When clicking on a Childless Menu Item, your screen may look like this:

![editing a childless menu item]({{ '/assets/images/childless-item.png' | relative_url }})

Mortar Menu supports common coponents for a menu item such as: Label, Icon, Badge and Featured Image.

Currently, Featured Image works inside a Fullscreen menu only.

**You can't nest other elements inside a Childless Menu Item*.

## 2. Edit A Parent Menu Item

Besides the components of a Childless Menu Item, a Parent Menu Item supports Submenu:

![editing a parent menu item]({{ '/assets/images/parent-item.png' | relative_url }})

You can nest any elements inside a Parent Menu Item.

**Make sure to enable "Mega" when building a Mega Submenu. Else, it won't be rendered correctly**.

For Normal Submenus, just nest menu items directly inside a Parent Menu Item, no need to enable "Mega".

And there you will see a "Slide Templates" control. This control is to add sliding templates inside a Submenu of a Dock menu (using the Dock layout). For example:

<video type="video/webm" src="{{ '/assets/images/sliding-templates.webm' | relative_url }}" width="360" height="auto" autoplay muted loop playsinline preload="true"></video>

## 3. Tips & Notes

1. When using Slide Templates, you don't need to enable "Mega".
2. Controls of a menu item have higher priority than controls of the Mortar Menu container.
