# now
Pattern-breathing is feature-complete and shipped on both web and desktop; nothing in flight.

# next
No required action — the deferred typescript 7 bump is the only known pending dep work.

# settled
- No backend, telemetry, analytics, or third-party scripts — settings and stats stay in localStorage on-device.
- Not medical advice — no diagnostic or clinical claims in any copy.
- The locked medical-advice and affiliation lines are byte-frozen — editing them fails `lockedCopy.test.ts`.
- One configurable engine with presets as data — do not reintroduce per-practice types, factories, or a switcher.
- Single session engine (`useSessionEngine`, rAF lookahead) — do not add a second engine.
- Production src carries no `any`; strict, `noUncheckedIndexedAccess`, and `exactOptionalPropertyTypes` stay on.
- Validation is per-field at the storage boundary — no migration ladder, no validation deep in the app.
- `multiplier` is the internal name; "Scale" is only the user-facing label.
- `multiplier` is integer-only; bounds are inhale/exhale [1,60], holds [0,300], multiplier [1,15], rounds [1,99] or 'open-ended'.
- Applying a preset sets only the five pattern fields — `rounds` is left untouched.
- Stats stay time-based — do not record rounds-completed.
- No preset-authoring UI and no saved presets — "Custom" is derived live, never persisted.
- Settings is one page — no Advanced page, no Stats page, no feature-flag or query-string machinery.
- Keep both view-model factories and the two separate modal class strings — both were reviewed and deliberately left.
- `OPEN_ENDED_GLYPH` in `strings.ts` is the only source of the infinity glyph.
- Wake Lock is progressive enhancement — sessions must run correctly when it is unavailable.
- `prefers-reduced-motion` suppresses motion outright (arc and hold fill do not render) — do not substitute an animation.
- The three `HOLD_*` knobs in `cueSynth.ts` are signed off by ear — do not re-tune without a listening check.
- Desktop installers ship only when the Pake shell changes; web content auto-updates to installed clients.
- Web release: minor = bump `package.json`, append to `versions.json`, tag `vX.Y`; patch = bump patch and force-move the existing tag.
- Every change gates on `tsc -b`, `npm run lint`, and `npm run test:run`.
- Advisories are checked with `osv-scanner scan source -r .` — `npm audit`'s count disagrees in both directions and is not the gate.
- `--legacy-peer-deps` is never the workaround here — it silently drops `@testing-library/dom` and its peers.
- Dependabot PRs are batched onto one branch and gated locally — do not merge them one at a time.
- A compiler major (typescript) gets its own branch and its own gate — do not fold it into a dependabot batch.
- `.github/dependabot.yml` was removed — do not re-add it; Dependabot security alerts/updates are a separate, already-enabled repo setting unaffected by that file.
- Transitive dev-dep advisories are moved in place with `npm update <pkg>` — never via `overrides` or by widening `package.json` ranges.
- `.project/` doc commits go straight to `main` — do not branch or PR them.
- minimatch 10 / glob 11 advisories are accepted dev-only risk (Dependabot alerts dismissed) — do not chase them until workbox-build accepts glob 13.

# hazards
- `index.html`: the FOUC pre-paint script hardcodes the state key and `prefs.theme` path — changing `storage.ts`'s key or shape without it causes a theme flash.
- `index.html`: the `maximum-scale=1, user-scalable=no` viewport lock IS honored on iOS here — "fixing" it on the assumption iOS ignores it re-breaks the ring framing.
- `src/audio/audioEngine.ts`: AudioContext construction must stay inline — an awaited helper adds a microtask hop that breaks fake-timer lead-in tests.
- `src/audio/audioEngine.ts`: the error guard is duck-typed on `.name`, not `instanceof DOMException` — a real DOMException is not `instanceof Error` in browsers.
- `src/audio/`: the dependency runs boundaryCueSynth → cueSynth only — importing the other way creates a cycle.
- `src/domain/`: domain is pure with zero upward imports — importing from app, hooks, or storage breaks the layering.
- `src/storage/storage.ts`: the cross-tab downgrade guard refuses to overwrite a future-version envelope — dropping it lets an old tab clobber newer state.
- `src/components/PatternBreathingSettingsForm.tsx`: `lastFiniteRounds` must be updated in `onRoundsChange`, never during render — `react-hooks/refs` forbids it.
- `public/pwa-512x512.png`: must stay RGBA — Tauri's Linux build hard-fails on RGB.
- `src/styles/faviconPalette.ts`, `index.html`, `public/favicon.svg`: favicon hexes must match or `favicon.sync.test.ts` fails.
- `.github/workflows/deploy.yml`: the tag's short form must equal `package.json`'s first two segments — the version gate exits 1 on mismatch.
- `.github/workflows/deploy.yml`: deploy fires only on `vX.Y` tag pushes — branch and PR pushes run no CI at all.
- `versions.json`: `official` selects the ref rebuilt at the site root — editing it changes what `/pb/` serves.
- GitHub repo settings: the Pages source and the `github-pages` env `v*` tag policy live only on GitHub, not in source — recreating either silently breaks deploys.
- `package.json`: raising `@vitejs/plugin-react`'s range makes npm unresolvable (its optional `@rolldown/plugin-babel` peer pulls babel 8 against vite-plugin-pwa's babel 7) — move it in place with `npm update`.
- `src/audio/previewContext.test.ts`: the fake `Omit`s `resume` off `AudioContext` — restoring the intersection re-trips `@typescript-eslint/unbound-method`.
- `package.json`: a `brace-expansion` `overrides` entry breaks minimatch 5 — v5 exports a namespace, not the callable that `require()` returns.
- repo-wide: `git push`'s GitHub vulnerability-count banner is stale/cached — confirm real alert state via `gh api repos/<owner>/<repo>/dependabot/alerts`, not the banner.
