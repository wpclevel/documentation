---
layout: default
title: Getting Started
nav_order: 1
description: "This document tells you the requirements of Mortar Menu and its basic concepts to help you get started quickly."
permalink: /
last_modified_date: 2024-08-15T17:54:08+0000
---

# Getting Started
{: .no_toc }

**Table of Content**

1. Requirements
{:toc}

## 1. Requirements

All you need is an active installation of the Bricks Builder version 1.9.5 or greater.

## 2. Installation

If you're familiar with installing a WordPress plugin, just go ahead with the standard routine.

If you're new to WordPress, please refer to [WordPress codex's instruction](https://wordpress.org/support/article/managing-plugins/#installing-plugins) to know how to install a plugin.

## 3. Terminologies

### 3.1. Mega Menu

A Mega Menu is a whole menu which has menu item(s) and at least one [Mega Item](#32-mega-item).

### 3.2. Mega Item

A Mega Item is a parent menu item which has a [Mega Submenu](#33-mega-submenu)

### 3.3. Mega Submenu

A Mega Submenu is a submenu which can contain any kind of content, not just menu items:

![A Mega Submenu]({{ '/assets/images/mega-submenu.png' | relative_url }})

### 3.4. Normal Submenu

A Normal Submenu is a submenu which contains the standard menu items only:

![A Normal Submenu]({{ '/assets/images/normal-submenu.png' | relative_url }})

### 3.5. Top-Level Submenu & Sub-Level Submenu

1. Top-Level Submenu is either a Mega Submenu or the very first Normal Submenu.
3. Sub-Level Submenu is a submenu of a submenu, regardless its level.

![Submenu Hierarchy]({{ '/assets/images/submenu-hierarchy.png' | relative_url }})

**Please note that these terms are relative to the closet Mortar Menu container, not the outmost Mortar Menu container*.

### 3.6. Top-Level Items & Sub-Level Items

Below image illustrates the terms:

![Menu Item Hierarchy]({{ '/assets/images/item-hierarchy.png' | relative_url }})

**Please note that these terms are relative to the closet Mortar Menu container, not the outmost Mortar Menu container*.

### 3.7. Icon, Badge, Item Label & Submenu Indicator

Below image illustrates the terms:

![Icon, Badge & Item Label]({{ '/assets/images/basic-terms.png' | relative_url }})

### 3.8. Canvas & Overlay

1. Canvas Panel is a panel which is hidden by default. By clicking on the menu toggle button, this panel will appear, covers entire screen with an overlay and temporarily block the page behind it from interaction:

2. Overlay is the mask layer which covers part of the page when a Menu is active. For example, the dark transparent layer below:

![Canvas and Overlay]({{ '/assets/images/canvas-and-overlay.png' | relative_url }})

### 3.10. Dropdown Panel

Dropdown Panel is a panel which is also hidden by default. By clicking on the menu toggle button, this panel will drop down as you can see in the image below. It does not cover entire screen or block the page behind it from interaction.

<video type="video/webm" src="{{ '/assets/images/dropdown.webm' | relative_url }}" width="100%" height="auto" autoplay muted loop playsinline preload="true"></video>

You can close a Dropdown Panel by clicking on the menu toggle button only.

### 3.11. Menu Header

Menu Header is the top section of a Paged Off-Canvas Menu.

![paged menu header]({{ '/assets/images/menu-header.png' | relative_url }})

### 3.12. Initial Bubble

It's the circle behind the Toggle Button of a "Fullscreen Menu" with "Bubble" entrance animation of the Off-Canvas.

![the initial bubble]({{ '/assets/images/initial-bubble.png' | relative_url }})

## 4. Fundamental Elements

There are four cornerstone elements:
1. Parent Menu Item - To build menu items which have submenus.
2. Childless Menu Item - To build menu items which don't have submenus.
3. Submenu - To contain submenu content of a Parent Menu Item.
4. Menu Items Wrapper - To contain menu items, separate them from other elements you may add to a menu.

And based on those four elements, Mortar Menu defines eight ready-to-use layouts which cover almost every menu you have seen:

![Mortar Menu Elements]({{'/assets/images/mortar-menu-premade-layouts.png' | relative_url}})

## 5. First Steps

1. On the elements searchbox, search for "mortar" keyword.
2. Choose a menu layout and add it to the builder.
3. Add some menu items.
![menu structure]({{'/assets/images/add-some-items.png' | relative_url}})
6. Save the builder.

That's all to get started. Let's move to the next topic: [Edit A Menu Item]({{ '/edit-a-menu-item' | relative_url }})
