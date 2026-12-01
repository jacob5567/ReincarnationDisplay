# Changelog

## 1.2.1
- Updated for Risk of Rain 2 1.5.1, which changed how sacrifice zones list their destinations.
- When you're the host and only one Winnowing trial is left, a zone that leads to a trial names it instead of saying "Enters a random Winnowing trial".

## 1.2.0
- Works with [RiskUI](https://thunderstore.io/package/Bubbet/RiskUI/). With RiskUI installed and enabled, the zone panel uses RiskUI's font and moves up so it doesn't cover the interact prompt, which RiskUI places beside the N'tormat.
- The icon is now blue, to match the zone rings and panel.

## 1.1.1
- Zone rings, zone spheres and the zone panel are now blue instead of purple, to match the Reincarnation page and N'tormat.

## 1.1.0
- Spherical zones are now also drawn as a translucent purple sphere, using the same effect as the teleporter's border, so you can see how high a zone reaches as well as where it sits on the ground.
- New settings: `ShowZoneSpheres` turns the spheres off, and `ZoneSphereOpacity` (a slider in Risk Of Options, default 1) sets how solid they look.

## 1.0.2
- The panel no longer covers the count shown above a page in the N'tormat page selector when you hold more than one of it.
- `PanelOffsetY` now applies only when the page selector is directly below the panel. Above a page count, or above the N'tormat icon when there is no selector, the panel keeps a small fixed gap.

## 1.0.1
- New icon: the Reincarnation page inside a sacrifice zone ring.
- The mod's entry in the Risk Of Options settings menu shows the icon.

## 1.0.0
- First release.
- World rings mark every valid sacrifice zone along the ground, leaving out stretches over rocks and drops.
- A hint above the N'tormat icon says when the stage has a sacrifice zone.
- Standing in a zone shows a panel with where the sacrifice leads (named only when guaranteed), whether the stage count stays the same, and a countdown for the stage-start reroll window.
- A held page disabled by Hex of Loss is flagged in red.
- Settings in the config file, or in game with Risk Of Options.
