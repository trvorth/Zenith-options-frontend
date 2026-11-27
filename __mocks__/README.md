# Test mocks

This directory holds hand-written stubs used by the Jest suites. Jest does **not** discover them automatically here: all four are wired explicitly through `moduleNameMapper` in `jest.config.js`. For the general `__mocks__` rules see the [Jest manual mocks docs](https://jestjs.io/docs/manual-mocks); this file records only this repository's wiring.

- `styleMock.js` - exports `{}` for stylesheets; mapped by `^.+\\.(css|scss|sass|less)$`. Explicit alias, not automatic.
- `fileMock.js` - exports `'test-file-stub'` for images and other static assets; mapped by `^.+\\.(png|jpg|jpeg|gif|svg|ico|webp)$`. Explicit alias, not automatic.
- `stellarSdkMock.js` - stubs `@stellar/stellar-sdk` (contract, networks, RPC server, transaction builders); mapped by `^@stellar/stellar-sdk$` and `^@stellar/stellar-sdk/(.*)$`. Explicit alias, not automatic.
- `walletKitMock.js` - stubs `@creit.tech/stellar-wallets-kit` (wallet kit, networks, wallet ids, modules); mapped by `^@creit\\.tech/stellar-wallets-kit$` and `^@creit\\.tech/stellar-wallets-kit/(.*)$`. Explicit alias, not automatic.

## Jest versus Vitest

Jest uses all four through the keys above. `babel.jest.config.js` supplies the transform but does not reference the mocks.

Vitest uses none of them: `vitest.config.ts` only aliases `@` to `src`, and `vitest.setup.ts` registers `@testing-library/jest-dom/vitest`, React Testing Library cleanup and `jest-axe` matchers. The `jest` in those imports is not a link to this directory.

## Overriding

A mock is active only when a `moduleNameMapper` key matches. For a single test, use `jest.mock('<module>', () => ...)` with a local factory; to change a mapping repo-wide, edit `jest.config.js`. Do not edit a shared stub in place for one test.
