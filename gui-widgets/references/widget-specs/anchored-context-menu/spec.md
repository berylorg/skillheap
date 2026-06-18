# Name

Canonical name: anchored context menu

Sometimes known as: flyout context menu, context flyout, anchored menu

# Purpose

Presents a context menu anchored to the control or segment that opened it.

# Anatomy

The anchored context menu consists of an anchor, a bordered menu surface, a vertical scroll container, and menu items.

Menu items are rendered as full-width rows.

The menu item types match the context menu spec: action items, selection items, and text header items.

# Look

The anchored context menu has the same visual structure as a context menu.

The menu appears near its anchor and reads as visually connected to the control, segment, or region that opened it.

The menu surface has a border, fixed width, fixed height, and vertically scrollable contents when needed.

# States

Closed, open, anchored, focused, scrollable, item-normal, item-hover, item-pressed, item-focused, item-selected, and item-disabled.

# Interaction

Opening the anchored context menu associates it with its anchor.

Action item activation invokes the item's command and closes the menu.

Selection item activation marks that item visually selected and reports that item as the selected element.

Text header items are not interactive.

Arrow Up and Arrow Down move focus among interactive menu items.

Home and End move focus to the first and last interactive menu items.

Enter and Space activate the focused interactive menu item.

Escape, outside click, anchor reactivation, or an equivalent dismissal action closes the flyout unless the owning environment defines a stricter dismissal rule.

The anchored context menu does not define the behavior of the control that opened it beyond anchoring and dismissal.

# Layout

The menu is positioned relative to its anchor.

The preferred placement is near the anchor without obscuring the anchor more than necessary.

If the preferred placement would overflow the viewport or containing surface, the menu may flip, shift, or clamp while remaining associated with the anchor.

The menu keeps fixed width and fixed height. Vertical scrolling occurs inside the menu surface.

# Variants

Above-anchor, below-anchor, leading-edge aligned, trailing-edge aligned, flipped, shifted, and clamped.
