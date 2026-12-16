---
layout: project
title: UK history timeline
description: An interactive timeline of English and British history, from prehistoric Britain to Charles III. It covers every monarch since Alfred the Great and the major events around them, on one long scrolling page.
period: 2026
date: 2026-12-16
image: uk-history.webp
hero: uk-history.webp
hero_alt: The top of the UK history timeline, with the title From Stonehenge to Charles III beside a drawn gold crown, and below it a coloured strip showing every reign since 871 to scale
skills:
 - JavaScript
 - HTML
 - CSS
 - SVG
 - Python
live: https://orrin.uk/uk-history/
source: https://github.com/benorrin/uk-history
---

The timeline runs from footprints left on a Norfolk beach about 850,000 years ago to the present day, in ten eras: prehistoric and Roman Britain, the Anglo-Saxons and Vikings, then each royal house from the Normans to the Windsors.

## Kings and queens

All 59 monarchs from Alfred the Great onwards each get a card with a portrait, their reign and lifespan, their royal house, and a short summary of what happened while they were on the throne. A bar on each card shows how long they reigned compared with Elizabeth II, the longest at 70 years. Oliver Cromwell is in there too, marked as head of state during the republic rather than a monarch.

Near the top, a strip shows every reign since 871 to scale, coloured by royal house, so you can see at a glance how short-lived the Danish dynasty was and how long the Plantagenets held on. Click any block to jump to that monarch.

## Events

64 events sit alongside the monarchs, from Hadrian's Wall and the Battle of Hastings to Magna Carta, the Black Death, the Civil Wars, the world wars, the NHS and Brexit. A switch at the top turns them off if you only want to follow the crown. With events on, monarchs run down the left of the line and events down the right.

![The Tudors section of the timeline, with the Battle of Bosworth on the right of the line and Henry VII and Henry VIII on the left](/assets/img/uk-history-tudors.webp)

## Sources

Every entry links somewhere to read more. Most monarchs link to their page on [royal.uk](https://www.royal.uk/kings-and-queens-1066), the Royal Family's official site, and events link to The National Archives, English Heritage, Westminster Abbey or the Imperial War Museums where they have a page on it, as well as Wikipedia.

The 123 pictures come from Wikimedia Commons, with the artist and licence under each one. A few small Python scripts in the repo fetch each entry's image from its Wikipedia article, swap out the poor matches, and compress the results.

## How it's built

It's a static page with no framework or build step. The content lives in one data file, and a short script turns it into the timeline, with search, links to jump between eras, and a light and dark theme. The crown at the top is drawn in SVG.
