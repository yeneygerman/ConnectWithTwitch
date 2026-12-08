# ConnectWithTwitch

Single-page HTML app (`index.html`) for generating a Twitch OAuth token.

## UI Design Rule - No translucent "soft pill" badges

This project uses Tailwind CSS, so apply the rule in those terms: never wrap text in a fully-rounded (`rounded-full`) badge whose background is a translucent/low-opacity tint of a color, with a border in that same color at low opacity, and foreground text in that same color at full opacity. This applies with or without an animated/pulsing dot inside it, and to any use (status text, connection state, tier/rarity labels, counts, etc.), e.g. this is banned:

```html
<span class="rounded-full bg-green-500/20 border border-green-500/30 text-green-400">
  <span class="animate-pulse">●</span> Live
</span>
```

Use plain, solid-colored text instead - no fully-rounded pill wrapper, no translucent/low-opacity background (no `/NN` opacity modifiers or `bg-*-50`/`bg-*-900` tints paired with a matching border and text color), no color-matched translucent border, no pulsing dot.

## Writing Rule - No em dashes

Never use the em dash character ("—") anywhere - not in UI copy/strings, not in code comments, not in commit messages. Use a hyphen ("-"), a comma, or split into two sentences instead.

## UI Design Rule - No emojis

Never use emoji characters anywhere in the UI - not as icons, decoration, or inside strings rendered to the page. Use inline SVG icons instead of an emoji stand-in.
