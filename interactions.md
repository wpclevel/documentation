---
layout: default
title: Interactions
nav_order: 6
last_modified_date: 2024-07-28T18:54:08+0000
---

# Changelog
{: .no_toc}

**Table of Content**

1. Submenu Interactions
{:toc}

## 1. Submenu Interactions

For each submenu of a parent menu item, there's a unique interaction ID:
![submenu interaction id]({{ '/assets/images/submenu-interaction-id.png' | relative_url }})

You can use that ID for the Animation End trigger to animate elements inside a submenu after the submenu has finished its entrance animation:

![animated submenu]({{ '/assets/images/animated-submenu.webp' | relative_url }})


## 2. Off-Canvas Interactions

For menu layouts having the Off-Canvas and the Menu Toggle button, there are two interaction IDs:

![canvas interaction ids]({{ '/assets/images/canvas-interaction-ids.png' | relative_url }})

1. The interaction ID of the Entrance Animation will be used to notify the document that the Off-Canvas has finished its entrance animation. Use this ID as an Animation End trigger to start animating entrance animation of elements inside the Off-Canvas.

2. The interaction ID of the Exit Animation will be used to notify the document that a menu will start closing the Off-Canvas. Use this ID as an Animation End trigger to start animating exit animation of elements inside the Off-Canvas. There's also a Animation Delay control to delay to pause the Exit Animation of the Off-Canvas until the elements inside the Off-Canvas has exited.
