## Contributing

Thanks for your interest in contributing to Spellie.

Use Node.js 24.15 or newer (Node.js 24 LTS is used in CI). Install dependencies with `npm ci`, then run `npm run lint`, `npm run test:ci`, and `npm run build`.

The dependency overrides in `package.json` keep Jest's jsdom, glob, and minimatch dependencies and the HTML linter's parser on patched releases. They can be removed when upstream dependencies include those fixes. TypeScript uses bundler module resolution to resolve these packages' exports.

By submitting a pull request or other contribution, you represent that you have the right to contribute the work and you agree that your contribution is licensed as follows:

- Under the repository's license at the time you submit it (currently **PolyForm Noncommercial License 1.0.0**).
- Additionally, you grant Christopher Porter and David Hirtle permission to relicense your contribution as part of Spellie under other terms (including commercial terms), so the project can be maintained and distributed without future licensing gridlock.

If you cannot agree to these terms, please do not submit a contribution.
