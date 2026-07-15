### Link to the code that reproduces this issue

https://github.com/<your-user>/next-font-axes-discrete-weight-repro

### To Reproduce

1. Clone the reproduction repository.
2. Install dependencies with `pnpm install`.
3. Run `pnpm build`.
4. Observe the build error:

```text
Axes can only be defined for variable fonts when the weight property is nonexistent or set to `variable`.
```

### Current vs. Expected behavior

Current behavior:

`next/font/google` throws when `axes` is combined with a discrete `weight` on a variable font.

```ts
import { Newsreader } from 'next/font/google';

export const newsreader = Newsreader({
  subsets: ['latin'],
  weight: ['700'],
  style: ['normal'],
  axes: ['opsz'],
  display: 'swap',
});
```

Expected behavior:

This combination should be allowed.

Google Fonts itself supports this request shape. For example, this URL works:

`https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,700&display=swap`

So it should be possible for `next/font/google` to request a discrete weight instance of a variable font while still preserving the requested axis.

### Why this matters

Today there are only two workarounds:

1. Use `weight: 'variable'` with `axes`, which keeps the axis but serves the full variable range.
2. Use a discrete `weight` without `axes`, which reduces payload but drops the optical sizing axis.

There is currently no way through `next/font/google` to get both:

- a discrete weight
- and a retained axis such as `opsz`

### Provide environment information

```bash
Operating System:
  Platform: darwin
  Arch: arm64
Binaries:
  Node: 24.16.0
  npm: 10.8.2
  pnpm: 10.33.0
Relevant Packages:
  next: 16.1.6
  react: 19.2.4
  react-dom: 19.2.4
  typescript: 5.9.3
```

### Which area(s) are affected? (Select all that apply)

Font (next/font)

### Which stage(s) are affected? (Select all that apply)

next build (local)

### Additional context

Previous auto-closed issue because the reproduction link was not recognized by the triage bot:

`https://github.com/vercel/next.js/issues/95683`

This new issue uses a public GitHub reproduction repository instead.
