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

For each submenu, there are two interaction IDs for any default Entrance and Exit animation:

![submenu interaction ids]({{ '/assets/images/submenu-interaction-ids.png' | relative_url }})

Use those IDs for the Animation End trigger to animate elements inside a submenu after a submenu has finished its entrance animation or its exit animation:

![animated submenu]({{ '/assets/images/animated-submenu.webp' | relative_url }})


## 2. Off-Canvas Interactions

For menu layouts having the Off-Canvas, there are also two interaction IDs for any default Entrance and Exit animation:

![canvas interaction ids]({{ '/assets/images/canvas-interaction-ids.png' | relative_url }})

Same as Submenu, these interaction IDs are for the Animation End trigger to animate elements inside the Off-Canvas **AFTER** the Off-Canvas finishes its **entrance animation** or **BEFORE** its **exit animation**.

There's also a Animation Delay control to delay the Exit Animation of the Off-Canvas. For example, to wait until all elements inside the Off-Canvas finsish their exit animation before closing the Off-Canvas.
