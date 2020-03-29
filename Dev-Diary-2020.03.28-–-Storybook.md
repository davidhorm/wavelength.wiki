# Dev Diary - React + Storybook

Oh man. It's so much simpler to implement this now than in the before-time since Storybook's CRA preset knows about TypeScript. Just follow the `npx` step of [Storybook Docs Typescript Walkthrough](https://gist.github.com/shilman/bc9cbedb2a7efb5ec6710337cbd20c0c#step-2-initialize-storybook-w-ts).

```bash
npx -p @storybook/cli sb init --story-format=csf-ts
yarn add --dev @storybook/addon-docs @storybook/addon-knobs
```

Further instructions from [Storybook Docs for React](https://github.com/storybookjs/storybook/tree/master/addons/docs/react) and [Storybook Addon Knobs](https://github.com/storybookjs/storybook/tree/master/addons/knobs#getting-started).

Update `.storybook/main.js` with:

```diff
module.exports = {
  stories: ['../src/**/*.stories.(ts|tsx|js|jsx)'],
  addons: [
    '@storybook/preset-create-react-app',
    '@storybook/addon-actions',
    '@storybook/addon-links',
+   '@storybook/addon-docs',
+   '@storybook/addon-knobs/register',
  ],
};
```

There's some fancier stuff with MDX, but probably not needed for this simple project.

Oh cool, it looks like [React Testing Library](https://testing-library.com/docs/react-testing-library/intro) is already added by CRA.
