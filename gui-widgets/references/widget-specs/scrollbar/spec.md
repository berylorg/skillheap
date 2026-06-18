# Name

Canonical name: scrollbar

Sometimes known as: scroll bar

# Purpose

Shows and controls the scroll position of content inside a viewport.

# Anatomy

The scrollbar consists of a scroll track and a draggable thumb.

The track represents the scrollable axis.

The thumb represents the visible viewport's position and size relative to the total scrollable content.

The scrollbar is associated with one scroll container and one viewport.

# Look

The scrollbar may be vertical or horizontal.

By default, the scrollbar is not visible.

When the viewport receives hover, the scrollbar fades into view.

Any hover movement over the viewport refreshes the scrollbar visibility duration.

After a period of hover inactivity, the scrollbar fades out.

The thumb is visible while the scrollbar is visible.

The thumb size changes relative to the total amount of scrollable content. More scrollable content produces a smaller thumb, within the widget's minimum thumb size.

# States

Hidden, fading-in, visible, hover, dragging, fading-out, disabled, and inactive.

# Interaction

Hovering the viewport reveals the scrollbar.

Moving hover within the viewport refreshes the scrollbar visibility duration.

After hover inactivity, the scrollbar fades out.

Dragging the thumb with the mouse pointer scrolls the viewport along the scrollbar axis.

Clicking the track outside the thumb moves the thumb under the click and scrolls the viewport to the content position corresponding to that thumb location on the axis.

Vertical scrollbars control vertical scroll position.

Horizontal scrollbars control horizontal scroll position.

# Layout

The scrollbar is aligned to the scroll container edge for its axis.

A vertical scrollbar is placed along the vertical edge of the viewport.

A horizontal scrollbar is placed along the horizontal edge of the viewport.

The thumb remains inside the track bounds.

The scrollbar does not change content layout when fading in or out unless the owning project explicitly defines reserved scrollbar space.

# Variants

Vertical, horizontal, overlay, reserved-space, disabled, and inactive.
