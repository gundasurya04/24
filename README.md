# useFetch Hook Demo

## What this project demonstrates

This project demonstrates a simplified `useFetch` hook and a Tailwind CSS animation showcase page. The page is built to show:
- `animate-pulse` for status feedback
- `animate-spin` for loaders
- `animate-bounce` for playful motion
- `animate-ping` for attention and alerts
- custom `@keyframes` animation for fade-in motion
- hover states with `hover:scale-110`, `transition-all`, and `duration-300`
- staggered reveal using delay utilities like `delay-100`, `delay-200`, and `delay-300`

## What I learned

### animate-pulse
- Best for small live indicators and subtle breathing motion.
- I learned that it works well for status dots because the effect is simple and repeatable.

### animate-spin
- Good for loading rings and activity icons.
- I had to choose border and color contrast carefully so the spinner is visible on a dark background.

### animate-bounce
- Useful for making a component feel more playful.
- The challenge was not to overuse it; too much bounce can be distracting.

### animate-ping
- Works well for alerts and new-notification markers.
- The key is pairing it with a solid dot so users see a persistent state plus the pulse.

### Custom `@keyframes`
- Tailwind does not include a fade-in-up motion by default, so I wrote a custom animation.
- I used `animation-delay` utilities to stagger cards and make each reveal feel sequential.
- This was the most useful learning step because it showed how Tailwind and custom CSS can work together.

### Hover states and transitions
- I practiced hover scaling with `hover:scale-110` and `transition-all duration-300`.
- The biggest lesson: use transition utilities sparingly and keep motion consistent across buttons and cards.
- Hover should feel like feedback, not a full animation.

## What was challenging

- Balancing motion intensity across different utility classes.
- Making the page feel like a polished showcase instead of a noisy animation demo.
- Writing custom keyframes without overcomplicating the effect.

## What I would do differently next time

- Add `motion-safe` and `motion-reduce` support for accessibility.
- Use a few stronger visual anchors rather than many similar cards.
- Connect this page to the actual React hook output more clearly, if I wanted the demo to show both animation and data loading together.

## How to run it

### Open directly
1. Open `index.html` in any modern browser.
2. The page should render as a Tailwind-powered showcase.

### Run with Vite
1. Install dependencies:
   ```powershell
   npm install
   ```
2. Start the development server:
   ```powershell
   npm run dev
   ```
3. Open the local URL shown in the terminal.

## Project files

- `index.html` — Tailwind animation showcase page
- `src/useFetch.js` — simplified custom hook with comments
- `src/App.jsx` — React app that uses the hook
- `package.json` — dependencies and scripts
- `vite.config.js` — Vite configuration
