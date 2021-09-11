---
layout: default
title: Edit A Menu Item
nav_order: 3
last_modified_date: 2021-10-09T18:54:08+0000
---

# Edit A Menu Item
{: .no_toc}

With smart context aware, Elemental Menu clones entire menu context when editing a menu item. It makes everything truly live.

**Table of Content**

1. General Settings section
2. Icon section
3. Mega section
4. Badge section
5. Restriction section
{:toc}


To start editing a menu item, **hover over the menu item** you want to edit and **click on “Edit Item” button**. A menu item editor will show up with the original menu context like this:

![start editing a menu item]({{ '/assets/images/start-editing-a-menu-item.gif' | absolute_url }})

If you don't see the controls on the left side, click on the **Settings icon** at the bottom left (bottom right for RTL languages) to access the controls.

![menu item edit screen]({{ '/assets/images/menu-item-edit-screen.png' | absolute_url }})

### 1. General Settings section

![menu item general settings]({{ '/assets/images/elemental-menu--item-general-controls.png' | absolute_url }})

The controls are descriptive. You may try it out to see how things work.

### 2. Icon section

![menu item icon settings]({{ '/assets/images/menu-item-icon-section.png' | absolute_url }})

Currently, there's only one control which allows you to choose menu item icon in this section.

### 3. Submenu section

![menu item submenu section controls]({{ '/assets/images/menu-item-mega-section.png' | absolute_url }})

1. **Enable Mega**: Whether to enable mega menu for the editing menu item or not.
2. **Mega Submenu Fits To**: Select fullscreen width, container's width or a custom HTML element to sync the width and alignment of [the Mega Submenu]({{site.baseurl}}/#31-mega-submenu) with that element. If you inspect Elementor's HTML code, the options are based on this structure:
![mega panel fits to anatomy]({{ '/assets/images/mega-panel-fit-to-anatomy.png' | absolute_url }})

4. **Fit-To Element**: When the "Mega Submenu Fits To" option is set to "Custom", you may use this option to use a custom HTML element instead of using the default options. **Please enter a valid CSS selector value!** Note that the DOM on the menu item editor is different from the actual DOM where the menu will be rendered. So, there may be notices about Fit-To element not found, just ignore it.
5. **Mega Submenu Width**: If you want a fixed width, use this option. The position of the mega submenu will be calculated automatically to make sure everything is responsive.
6. **Submenu Top Position**: This control is available when editing a menu item of a vertical menu. It's live, try it out if you're unsure how things work.

### 4. Badge section

![menu item badge settings]({{ '/assets/images/menu-item-badge-section.png' | absolute_url }})

The control labels in this section are descriptive. Please try it out if you're not sure how things work. Note that Badge does not support global colors.

### 5. Restriction section

![menu item Restriction]({{ '/assets/images/menu-item-restriction.png' | absolute_url }})

Use this control to limit users who can see the editing menu item.
