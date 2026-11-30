---
paths:
  - 'app/**/*'
  - 'src/**/*'
---

# Theme and styling

- **Styling:** the design tokens are `--pl-*` variables in `app/globals.css`, light on `:root` and dark under `.dark`, with Tailwind utilities such as `bg-pl-bg` and `text-pl-ink`. The shadcn/ui variables there point at the tokens. shadcn/ui uses Radix and adds components to `src/shared/ui` and its `cn` helper to `src/shared/lib/cn.ts` (`components.json`); no components are added yet. Literata and Onest are local files in `src/shared/ui/fonts/` (how they were made is in its `README.md`), used as `font-serif` and `font-sans`.
- **Theme:** next-themes, configured once in `src/shared/lib/theme/ThemeProvider.tsx` and rendered by the `<html>` shell (`src/shared/ui/html-document/`). Its script sets the `dark` class and `color-scheme` on `<html>` before the page is painted, follows the system theme until the user picks one, and keeps the choice in `localStorage` under `theme`; it applies the theme again if React re-renders the page (for example after a browser translator changes the DOM). Components switch the theme with `useTheme().setTheme` from `@/shared/lib/theme`. The server does not know the theme, so pages stay static. In dev mode, a hydration mismatch caused by an extension shows a React warning about the script tag; it is harmless.
