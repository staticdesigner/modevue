# Contributing to modevue

Thank you for your interest in contributing to **modevue**!

## Local Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/staticdesigner/modevue.git
   cd modevue
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## Code Conventions

- **TypeScript & Vue 3 Composition API**: Use `<script setup lang="ts">` for Vue Single File Components, and provide explicit TypeScript types for props, emits, composables, and helpers.
- **Type Checking & Build**: Before opening a PR, verify your changes pass type checking and build cleanly:
  ```bash
  npx nuxi typecheck
  npm run build
  ```

## Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` for new features
- `fix:` for bug fixes
- `chore:` for maintenance, dependencies, or tooling updates

## Submitting a Pull Request

1. Create a new branch from `master` (e.g., `feat/my-feature` or `fix/my-fix`).
2. Make your changes and verify `npx nuxi typecheck` and `npm run build` succeed.
3. Open a pull request against `master` with a clear description of what changed and why.
