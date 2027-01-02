+++
title = 'Cat Kebab Religion'
description = 'The daily teachings of the Cat who rides the kebab.'

# The two small italic notes flanking the masthead.
earLeft = 'Weather in orbit:<br>rainbow, with lasers'
earRight = 'Price: one (1) kebab.<br>You may keep the kebab'
creed = '&#10022; TEACHINGS &#10022; SIGHTINGS &#10022; SACRED IMAGES &#10022;'

# The right-hand column. Each panel renders as a slip of paper.
#
#   id      what the slip is, for the daily writer: "litany", "signs" or
#           "calendar". Not rendered.
#   updated the day the slip was last rewritten. Not rendered; the writer
#           and scripts/teaching.py use it to tell what is due.
#   title   the heading, set in small caps.
#   style   "dark" (black card), "gold" (warm card), or omit for plain white.
#   lines   one entry per line of the slip. Each takes:
#             lead    optional; set before an em dash. The day, or the call.
#             text    the line itself. Markdown, so it may carry a link.
#             strong  true to set `text` bold — the response, or the feast
#                     that matters most this week.
#   note    optional; a handwritten scratch under the slip.
#   body    raw HTML, used only when `lines` is absent — for a panel that is
#           simply prose rather than a list.
#
# These change often, on a fixed rhythm: the litany daily, the calendar daily
# (written from data/calendar.toml; it opens with today, unless today has
# nothing on), Signs & Wonders every Monday. Rewrite a single line without
# touching the others.

[[panels]]
  id = "litany"
  updated = 2027-01-02
  title = "Today's Litany"
  style = "dark"
  lines = [
    { lead = "Cat upon the kebab", text = "ride for us.", strong = true },
    { lead = "The wrap that drifts upside down", text = "be not turned.", strong = true },
    { lead = "The calendar hung crooked", text = "be left, and be read regardless.", strong = true },
    { lead = "The cup of sauce", text = "be refilled once, and be thanked twice.", strong = true },
  ]

[[panels]]
  id = "signs"
  updated = 2026-12-28
  title = 'Signs & Wonders This Week'
  lines = [
    { text = "One (1) deck, second, cardboard record, needle down" },
    { text = "One (1) glass, moved twenty-two millimetres, unremarked" },
    { text = "One (1) tin, buttons, thirty-one, none alike" },
    { text = "One (1) sleeve, peeled to the second fold, not the third" },
    { text = "One (1) hand, raised above a page, held for a count of four" },
  ]

[[panels]]
  id = "calendar"
  updated = 2027-01-02
  title = 'Calendar of Feasts'
  style = 'gold'
  lines = [
    { lead = "Sat", text = "the Crooked Calendar", strong = true },
    { lead = "Tue", text = "the Sauce Cup" },
    { lead = "Thu", text = "the Radiator Shelf" },
  ]
  note = 'read the numbers, not the pictures'
+++
