---
layout: default
title: Multilingual Menus
nav_order: 7
last_modified_date: 2024-04-28T10:45:08+0000
---

# Multilingual Menus
{: .no_toc }

In this article, we use [WPML](https://wpml.org/) as an example.

**Table of Content**

1. Translate a Menu
{:toc}


Mortar Menu supports two kind of menu items: a WordPress Menu and menu items added directly on the Bricks builder.

## 1. Translate menu items from a WordPress Menu

When using a WordPress Menu, all you need to do is to translate that menu then display the translated menu accordingly.

If you don't know how to translate a menu with WPML, please refer to [this article](https://wpml.org/documentation/getting-started-guide/translating-menus/).

Let's say we have a Header Template displaying an original menu in English named English Menu and a translated menu named Spanish Menu:

![Translated Spanish Menu](https://static.wpclevel.com/img/wpml-spanish-menu.png)

**I used Google Translate :)*

Now, to show the Spanish Menu:

1. Switch to Spanish on the WordPress admin dashboard by selecting Spanish on the WPML dropdown.
2. Open the Spanish Header Template to edit. If the Header Template isn't translated, please translate it first. If you don't know how, please read [this document](https://academy.bricksbuilder.io/article/how-to-use-wpml-with-bricks/) to know how to translate a Bricks' template.
3. On the Selected Menu control of the Mortar Menu element, select the Spanish Menu.
4. Save Header Template.

![setup translated menu]({{ '/assets/images/select-menu.png' | relative_url }})

That's it!

## 2. Translate menu items added directly on the Bricks builder.

In this case, you just need to translate the template containing the Mortar Menu element.

If you don't know how to translate a template with WPML, please refer to [this article](https://academy.bricksbuilder.io/article/how-to-use-wpml-with-bricks/).

## 3. Language switcher.

Mortar Menu supports Language Switcher by default. You just need to add it to a WordPress menu or add the Language Switcher element inside the Mortar Menu element.
