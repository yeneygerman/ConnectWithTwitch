# ConnectWithTwitch

Single-page HTML app (`index.html`) for generating a Twitch OAuth token.

## UI Design Rule - No translucent "soft pill" badges

Never use the rounded-full badge with a translucent `bg-{color}-{shade}/{opacity}` background, a matching `border-{color}-{shade}/{opacity}`, and matching `text-{color}-{shade}` foreground. This applies with or without an animated dot inside it, and to any use (status text, connection state, tier/rarity labels, counts, etc.), e.g. both of these are banned:

```html
<span class="inline-flex items-center gap-1.5 text-xs px-2.5 py-1 rounded-full bg-green-500/20 text-green-400 border border-green-500/30">
    <span class="w-1.5 h-1.5 rounded-full bg-green-400 animate-pulse"></span>
    Running on port 47811
</span>

<span class="text-xs font-bold px-2 py-0.5 rounded-full border w-fit bg-red-500/20 text-red-400 border-red-500/40">SSS</span>
```

Use plain, solid-colored text instead (e.g. `<span class="text-xs font-bold text-red-400">SSS</span>`) - no `rounded-full` pill wrapper, no translucent `/XX`-opacity background, no color-matched border, no `animate-pulse` dot.

## Writing Rule - No em dashes

Never use the em dash character ("—") anywhere - not in UI copy/strings, not in code comments, not in commit messages. Use a hyphen ("-"), a comma, or split into two sentences instead.

## UI Design Rule - No emojis

Never use emoji characters anywhere in the UI - not as icons, decoration, or inside strings rendered to the page. Use inline SVG icons instead of an emoji stand-in.
