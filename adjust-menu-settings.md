---
layout: default
title: Adjust Menu Appearance
nav_order: 2
last_modified_date: 2020-10-18T18:54:08+0000
---

# Adjust Menu Appearance
{: .no_toc }

If you're familiar with Elementor, you will find out adjusting menu appearance is easy. Just switch to relevant preview mode and try things out, everything is live!

**Table of Content**

1. Content tab
    1. General section
    2. Desktop Menu section
    3. Mobile Menu section
    4. Toggle Button section
    5. Off-Canvas Close Button section
2. Style tab
    1. Desktop Menu section
    2. Mobile Menu section
    3. Toggle Button section
3. Advanced tab
{:toc}

Once you have dragged-and-dropped the "Elemental Menu" widget into a column or a section, your screen may look like this:

![Elementor Mega Menu Widget]({{'/assets/images/elementor-mega-menu-widget.png' | absolute_url}})

On the left side is Elemental Menu control panel. There're tabs, sections and controls which allow you to adjust menu appearance however you want. Let's get down to the details:

## 1. Content tab

The "Content" tab contains sections with controls which allow you to decide what to show, hide or how things should be rendered and behave.

### 1.1. General section

![elementor mega menu general content section]({{'/assets/images/elementor-mega-menu-general-section.png' | absolute_url}})

1. **Menu**: Select the menu you want to display.
2. **Hide Button Outline**: Enable to hide the "blue" border around an active button. Enable this may cause accessibility issue for keyboard users.
3. **Disable Double Rendering** (Pro): If you're a developer, you may know the trick of rendering two separate menus: one for Desktop and one for Tablet & Mobile. We call this trick "Double Rendering". If disabled, only one menu will be rendered based on users' device, results in less DOM and requests. **If your caching plugin does not support separate cache files for Desktop and Mobile, do not enable this option** because, if disabled, a menu will be rendered based on users' device, not the viewport.
4. **Toggle Submenu On Click**: Whether to toggle a submenu by clicking or not. Default is by hovering.
5. **Submenu Toggle**: On touch-screen devices or when [Toggle Submenu On Click](#toggle-submenu-on-click) is enabled, there's no hover effect. Then, where should users click/tap on to toggle a submenu?

### 1.2. Desktop Menu section

![elementor mega menu desktop menu content section]({{'/assets/images/elementor-mega-menu-desktop-menu-content-section.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

### 1.3. Mobile Menu section

![elementor mega menu mobile menu content section]({{'/assets/images/content-mobile-menu-section.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

There're a few things you might not understand:

1. **Breakpoint** == **None**: When you set "Breakpoint" to "None", Mobile Menu will be displayed on every screen. This is really helpful when you want to display a Mobile Menu on Desktop.
2. **Disable Auto-Toggle** (Pro): By default, when you touch on any place on the screen, an expanded submenu will be collapsed automatically. To stop that behavior, just enable this control.
3. **Disable Auto-Focus** (Pro): By default, an overflow submenu will be scrolled into view automatically. If "Auto-Focus" disabled, users have to manually scroll to view the overflow part:

<div class="d-flex">
    <div>
    <h4 class="text-center mt-2">Auto-Focus Enabled</h4>
    <img src="{{'/assets/images/elemental-menu--auto-focus-on.gif' | absolute_url}}" alt="elemental menu - auto focus on">
    </div>
    <div>
    <h4 class="text-center mt-2">Auto-Focus Disabled</h4>
    <img src="{{'/assets/images/elemental-menu--auto-focus-off.gif' | absolute_url}}" alt="elemental menu - auto focus off">
    </div>
</div>

### 1.4. Toggle Button section

![mobile menu toggle button section]({{'/assets/images/toggle-button-section.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

In case you want to use a custom Toggle, just set the "Layout" to "Custom" and enter the correct CSS selector of the custom Toggle.

### 1.5. Close Button section

![close button section]({{'/assets/images/close-canvas-button-section.png' | absolute_url}})

This section will show up when enable "Show Close Button" in the [Mobile Menu section](#13-mobile-menu-section).

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

## 2. Style tab

The "Style" tab contains sections with controls which allow you to decide how the menu will look like by adjusting Typography, Colors, Padding...

### 2.1. Desktop Menu section

![desktop menu - style section]({{'/assets/images/desktop-menu-style-section.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

### 2.2. Mobile Menu section

![mobile menu - style section]({{'/assets/images/mobile-menu-style-section.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

### 2.3. Toggle Button section

![toggle button - style section]({{'/assets/images/toggle-button-style-section.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

### 2.4. Close Button section

![close button - style section]({{'/assets/images/elemental-menu--close-button-style-controls.png' | absolute_url}})

This section will show up when enable "Show Close Button" in the [Mobile Menu section](#13-mobile-menu-section).

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

### 2.5. Off-Canvas & Overlay section

![off-canvas & overlay - style section]({{'/assets/images/elementa-menu--offcavas-style-controls.png' | absolute_url}})

The controls are descriptive and every control is live. If you're unsure, try it out to see how things work.

## 3. Advanced tab

This tab contains default advanced controls of Elementor and Elementor Pro. The plugin does not add any controls to this tab.
