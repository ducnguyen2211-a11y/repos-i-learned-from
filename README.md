# Repos I learned from

Open-source repositories I actually read while building OmniGoat and Comicate, and what I took from each. I copied no code from them: they were reading material, and the lessons went into my own [playbook](https://github.com/ducnguyen2211-a11y/ai-app-development-system).

## How large teams work with AI agents

- **[Expensify/App](https://github.com/Expensify/App)**
  Their `CLAUDE.md` and performance docs: turn on the React Compiler instead of hand-written memoization, and memoize by hand only when measured. Also where I learned that `InteractionManager.runAfterInteractions` no longer does anything in recent React Native.
- **[bluesky-social/social-app](https://github.com/bluesky-social/social-app)**
  My main reference for a social app: navigation, header, tab bar, pager, keyboard handling. Concrete lessons: how many feed items to render from screen height, separate thumbnail and full-size image URLs, central cache stale times. Their `CLAUDE.md` too.
- **[rainbow-me/rainbow](https://github.com/rainbow-me/rainbow)**
  Their `AGENTS.md`: barrel files banned by lint, and a circular-import check in CI with a baseline so new cycles fail.

## React Native performance

- **[GetStream/stream-chat-react-native](https://github.com/GetStream/stream-chat-react-native)**
  Large message lists done right: item types, stable keys, debounced pagination, images resized to display size (the biggest memory lever), throttled realtime updates.
- **[Shopify/flash-list](https://github.com/Shopify/flash-list)**
  How recycling really works: no `key` props inside items, state that resets per item, everything passed to the list memoized.
- **[wcandillon/react-native-skia](https://github.com/wcandillon/react-native-skia)**
  When Skia is worth its bundle size (shaders, blur, masks, particles) and when plain PNG or SVG is enough; how to snapshot a view into a shareable image.

## Comic engines (for Comicate)

- **[microsoft/comic-chat](https://github.com/microsoft/comic-chat)**
  The 1996 original, open-sourced in 2026. I read the panel, avatar and text-rule code to understand the actual rules: when a new panel starts, how the camera zooms, how a figure is built from head and body. Text rules live in per-language resources, so they can be translated without code changes.
- **[OnionMadder/comic-chat-composer](https://github.com/OnionMadder/comic-chat-composer)**
  The most useful reference: a pure layout library (events in, panels out, no pixels), clear camera framing rules, and documented differences between the research paper and the shipped program.
- **[elsewhere-zone/comic-chat-reborn](https://github.com/elsewhere-zone/comic-chat-reborn)**
  A headless layout engine in pure TypeScript, which confirmed my plan to keep the comic logic free of any UI code; also a good manifest format for characters.
- **[lean-software-production/comic-chat-mcp](https://github.com/lean-software-production/comic-chat-mcp)**
  An MCP server where a language model writes the comic script and a deterministic engine does the rest: a clean split between what the AI decides and what code guarantees. Ideas only.
- **[comicchat/comicchat](https://github.com/comicchat/comicchat)**
  A TypeScript port; its rule table for text → emotion was a useful comparison for my own rule engine.
- **[theletterf/comic-chat-ai](https://github.com/theletterf/comic-chat-ai)**
  The idea of an `[emotion:...]` marker at the start of an AI reply: structured output inside free text.
- **[dkdev24/grues-in-comic](https://github.com/dkdev24/grues-in-comic)**
  The engine emits semantic events and the UI maps them to panels; emotions as a priority table with one marker per turn and a cooldown.

## Security

- **[raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill)**
  I compared it with my own security playbook (November 2026). It added rules for mobile apps, AI calls and payments: everything in the app bundle is public, user text never goes into the system prompt, and spending caps sit both at the provider and per user in the database.
