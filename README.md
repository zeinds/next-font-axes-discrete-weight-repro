# next-font-axes-discrete-weight-repro

Minimal reproduction for a `next/font/google` limitation in Next.js `16.1.6`.

## Reproduction

1. Install dependencies with `pnpm install`
2. Run `pnpm build`
3. Observe the build error:

```text
Axes can only be defined for variable fonts when the weight property is nonexistent or set to variable.
```

## Why this repro exists

`next/font/google` rejects a variable font config when `axes` is combined with a discrete `weight`, even though Google Fonts supports that request shape.

Example that fails in this repo:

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

Equivalent Google Fonts URL that works outside `next/font`:

`https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,700&display=swap`

## Related issue

Previous auto-closed issue:

`https://github.com/vercel/next.js/issues/95683`
