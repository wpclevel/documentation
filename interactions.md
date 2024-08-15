---
layout: default
title: Default Interactions
nav_order: 5
last_modified_date: 2024-08-15T18:54:08+0000
---

# Changelog
{: .no_toc}

**Table of Content**

1. Submenu Interactions
{:toc}

## 1. Submenu Interactions

For each submenu of a parent menu item, there are two interaction IDs for Entrance and Exit animation:

![submenu interaction ids]({{ '/assets/images/submenu-interaction-ids.png' | relative_url }})

Use those IDs for the Animation End trigger to animate elements inside a submenu after the submenu has finished its entrance animation or its exit animation:

![animated submenu]({{ '/assets/images/animated-submenu.webp' | relative_url }})


## 2. Off-Canvas Interactions

For menu layouts having the Off-Canvas and the Menu Toggle button, there are also two interaction IDs for Entrance and Exit animation:

![canvas interaction ids]({{ '/assets/images/canvas-interaction-ids.png' | relative_url }})

Same as for Submenu, these interaction IDs are for the Animation End trigger to animate elements inside the Off-Canvas after the Off-Canvas finishes its entrance animation or its exit animation.

There's also a Animation Delay control to delay to pause the Exit Animation of the Off-Canvas until the elements inside the Off-Canvas finsish their exit animation.
