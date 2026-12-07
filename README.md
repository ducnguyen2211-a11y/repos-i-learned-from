# Repos I learned from

Open-source repositories I actually read while building OmniGoat and Comicate, and what I took from each. Most were reading material; one MIT-licensed layout library is vendored and extended in Comicate. The lessons went into my own [playbook](https://github.com/ducnguyen2211-a11y/ai-app-development-system).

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

## Comic layout engines (for Comicate)

- **[OnionMadder/comic-chat-composer](https://github.com/OnionMadder/comic-chat-composer)** · MIT
  The base of Comicate's layout engine: vendored and extended. A pure layout library (events in, panels out, no pixels) for panels, camera framing, speech balloons and reading order.
- **[elsewhere-zone/comic-chat-reborn](https://github.com/elsewhere-zone/comic-chat-reborn)** · MIT
  A headless engine in pure TypeScript with no DOM, which confirmed my plan to keep the comic logic free of UI code; text rules with priorities and camera ideas.
- **[thepont/comic-chat-port](https://github.com/thepont/comic-chat-port)** · MIT
  Read to cross-check the original text rules against my own rule engine.
- **[lean-software-production/comic-chat-mcp](https://github.com/lean-software-production/comic-chat-mcp)**
  An MCP server where a language model writes the comic script and a deterministic engine does the rest: a clean split between what the AI decides and what code guarantees. Ideas only, no code (no license).

Underlying research: Kurlander, Skelly and Salesin, SIGGRAPH '96, the paper the layout rules come from.
## Security

- **[raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill)**
  I compared it with my own security playbook (November 2026). It added rules for mobile apps, AI calls and payments: everything in the app bundle is public, user text never goes into the system prompt, and spending caps sit both at the provider and per user in the database.
