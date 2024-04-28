---
layout: default
title: Getting Started
nav_order: 1
description: "This page shows you what are the requirements of Elemental Menu and its basic concepts to help you get started quickly."
permalink: /
last_modified_date: 2020-09-09T17:54:08+0000
---

# Getting Started
{: .no_toc }

Throughout the documentation, we use [Hello Theme](https://wordpress.org/themes/hello-elementor/) and Elementor's Light UI.

**Table of Content**

1. Requirements
{:toc}

## 1. Requirements

All you need is an active installation of the Elementor plugin.

## 2. Installation

If you're familiar with installing a WordPress plugin, just go ahead with the standard routine.

If you're new to WordPress, please refer to WordPress codex's [installing plugins](https://wordpress.org/support/article/managing-plugins/#installing-plugins) instruction to know how to install a plugin.

## 3. Terminologies

### 3.1. Mega Item and Mega Menu

A Mega Item is a menu item which has a [mega submenu](#32-mega-submenu)

A Mega Menu is a whole menu containing menu items and at least one mega menu item.

### 3.2. Mega Submenu

A Mega Submenu is the submenu of a mega item:

![Elementor Mega Submenu]({{ '/assets/images/elemenentor-mega-submenu.png' | relative_url }})

### 3.3. Normal Submenu

A Normal Submenu is a submenu which only contains the standard submenu items:

![Elementor Normal Submenu]({{ '/assets/images/normal-submenu.jpg' | relative_url }})

### 3.4. Top Menu Bar, Top-Level Submenu and Sub-Level Submenu

1. **Top Menu Bar** is the container (either vertical or horizontal) which contains the [top-level menu items](#35-top-level-items-submenu-items-icon-badge--item-label).
2. **Top-Level Submenu** is either a Mega Submenu or the very first Normal Submenu.
3. **Sub-Level Submenu** is a submenu of a submenu, regardless its level.

![Elementor Submenu Hierarchy]({{ '/assets/images/elementor-submenu-hierarchy.png' | relative_url }})

### 3.5. Top-Level Items, Submenu Items, Icon, Badge & Item Label

Below image illustrate the terms:

![Elementor Submenu Hierarchy]({{ '/assets/images/misc-terms.jpg' | relative_url }})

### 3.6. Off-Canvas Panel

Off-Canvas Panel is a panel which is hidden by default. By clicking on the menu toggle button, this panel will slide out (from left or right), cover entire screen with an overlay and temporarily block the page behind it from interaction:

![Elemental Menu - Off-Canvas Panel]({{ '/assets/images/elementor-mega-menu-off-canvas-panel.gif' | relative_url }})

You can close the Off-Canvas panel by either clicking on anywhere outside the panel or the close/back button.

### 3.7. Overlay

Overlay is the mask layer which covers part of the page when a Mobile Menu is active. For example, the dark transparent layer below:

![Elemental Menu - Overlay]({{ '/assets/images/elemental-menu--overlay.png' | relative_url }})

### 3.8. Dropdown Panel

Dropdown Panel is a panel which is also hidden by default. By clicking on the menu toggle button, this panel will drop down as you can see in the image below. It does not cover entire screen or block the page behind it from interaction.

![Elemental Menu - Dropdown Panel]({{ '/assets/images/elementor-mega-menu-dropdown-panel.gif' | relative_url }})

You can close a Dropdown Panel by clicking on the menu toggle button only.

### 3.9. Current Menu Item

A Current Menu Item is a menu item linked to the page that is being viewed by an user.

### 3.10. Paged Menu Header

![paged menu header]({{ '/assets/images/paged-menu-header.png' | relative_url }})

Paged Menu Header is the top section of a Mobile Menu displaying in "Paged" layout.

### 3.11. Initial Bubble

It's the rounded shape around the Toggle Button when you select "Fullscreen" layout on Mobile with "Bubble Up" entrance animation.

![the initial bubble]({{ '/assets/images/initial-bubble.png' | relative_url }})

## 4. First steps

1. Create a WordPress menu on the **Dashboard** > **Appearance** > **Menus** screen.
2. Open your Elementor editor. (A page, a template...)
3. Enter "menu" on the search box of the Elementor Elements Panel.
![searching for elementor mega menu widget]({{ '/assets/images/elementor-search-for-mega-menu.png' | relative_url }})
4. Drag and drop the "Elemental Menu" widget into the location you want.
5. From "Menu" control on the General section, select the menu you just created at the step 1.
![selecting a menu to edit]({{ '/assets/images/elementor-select-menu.png' | relative_url }})
6. Save the document.

That's all to get started with the plugin. Let's move to the next topic: [Adjust Menu Appearance]({{ '/adjust-menu-settings' | relative_url }})
