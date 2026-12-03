---
title: Ember 7.4 Released
authors:
  - jared-galanis
date: 2026-11-06T00:00:00.000Z
tags:
  - releases
  - '2026'
  - version-7-x
---

<!--
DRAFT NOTES (delete before publishing)

Drafted 2026-11-06 from ember-source v7.4.0 (stable, 2026-10-26) and ember-cli v7.4.0-beta.1.
ember-cli 7.4.0 stable was not published when this was written.

Re-check when ember-cli 7.4.0 ships:
- The whole "Ember CLI 7.4" section. Read the stable release notes and the
  "Promote Beta and update all dependencies" PR for ember-cli and @ember/app-blueprint.
- The WarpDrive pin in both blueprints (5.8.2 at beta.1).

Ask a core team member:
- Desktop Safari minimum. The changelog and emberjs.com/browser-support say 16.6.
  lib/browsers.cjs at the v7.4.0 tag says 'Safari >= 18.5' and 'iOS >= 16.6'.
  The table below follows the website.
- Mobile Chrome and Firefox. The website says 109 and 121, the changelog and
  lib/browsers.cjs say ChromeAndroid >= 151 and FirefoxAndroid >= 153.
  The post links to the website for mobile and gives no numbers.
- Whether to keep the paragraph about deprecations coming in 7.5.
-->

<!-- alex ignore just -->

The Ember project is excited to announce the release of Ember v7.4. This release of Ember.js is an LTS (Long Term Support) candidate. LTS candidates prioritize stability over the addition of new features, and have an extended support schedule.

As you would hope from an LTS candidate, this is a quiet release. There are no new features. Instead we have updated the list of browsers that Ember supports for the first time since Ember 6.0, made rendering a little faster, and fixed four bugs, three of which make `renderComponent` (and the test helpers that are now built on top of it) more dependable 💪.

If LTS releases are new to you: a release has to spend at least six weeks as the stable release before it can be promoted to LTS, and once it is promoted it receives bugfixes for 36 weeks and security updates for 54 weeks. You can read more on the [LTS page](https://emberjs.com/releases/lts/).

## Ember.js 7.4

Ember.js 7.4 does not introduce any new features nor deprecations. It includes several bugfixes and it updates the minimum browser versions that Ember supports.

### Updated browser support

Ember's browser support policy was set out in [RFC #685](https://rfcs.emberjs.com/id/0685-new-browser-support-policy) for Ember 4.0, and [RFC #984](https://rfcs.emberjs.com/id/0984-update-browser-support-policy) added Safari to the list of evergreen browsers for Ember 6.0 and higher. Under that policy we don't pick browser versions by hand: For each browser the minimum is the oldest version that is either the latest release, the latest extended support release (such as Firefox ESR), or still has at least 0.25% of global usage, and the minimum is never allowed to go backwards.

The policy allows the list to be recalculated at every minor release, but it had not changed since Ember 6.0. In 7.4 we have run the numbers again:

| Browser | Ember 6.0 to 7.3 | Ember 7.4 |
| --- | --- | --- |
| Google Chrome | 109 | 109 |
| Mozilla Firefox | 115 | 121 |
| Microsoft Edge | 128 | 149 |
| Safari | 15.6 | 16.6 |

The full list, including mobile browsers, is on the [browser support page](https://emberjs.com/browser-support/).

**What does this mean for you?** "Supported" covers two things in the policy: which browser features Ember itself is allowed to rely on, and which browsers we will work to fix bugs for. The PR only changes the list and the test configuration. Older browsers may continue to work, but they are no longer explicitly supported.

This list describes `ember-source` itself. Which browsers your own application code is compiled for is still configured in your app.

Updated in [emberjs/ember.js PR #21586](https://github.com/emberjs/ember.js/pull/21586)

### A rendering speed-up

While Glimmer renders your templates it creates a lot of internal objects that it will later need to tear down, such as the blocks that make up a template and the result of a render. The bookkeeping for that teardown (the parent, the children, and the destructors to run) is stored as metadata by the same system that sits behind the public [`@ember/destroyable`](https://api.emberjs.com/ember/release/modules/@ember%2Fdestroyable) API. Until now that metadata always lived in a `WeakMap` keyed by the object, so creating and destroying each of those objects meant asking the `WeakMap` for it.

In Ember 7.4 the objects that Glimmer constructs itself carry their metadata directly on a private property instead, because reading a property from an object is cheaper than a `WeakMap` lookup. Anything that you hand to Ember, such as your components, your modifiers, or any object you pass to `registerDestructor`, is left untouched and still goes through the `WeakMap`, so the only thing you should be able to observe is the speed.

The benchmark results posted on the PR come from Ember's own benchmark app, which renders, updates, and clears a large table of rows. They show the total run about 4% faster. Eight of the individual phases improved by between 3% and 15%, with clearing and appending rows among the biggest wins, and the other fourteen phases showed no difference.

Improved in [emberjs/ember.js PR #21571](https://github.com/emberjs/ember.js/pull/21571)

### Bug Fixes

Ember.js 7.4 introduces 6 notable bugfixes:

- [#21623](https://github.com/emberjs/ember.js/pull/21623) Include `renderComponent` roots in `captureRenderTree`
- [#21719](https://github.com/emberjs/ember.js/pull/21719) Release `renderComponent` roots (and renderers) when the result is destroyed
- [#21685](https://github.com/emberjs/ember.js/pull/21685) Reset tracking when the cleanup of a render error throws
- [#21619](https://github.com/emberjs/ember.js/pull/21619) Fix the types for `@tracked` so that the decorator form accepts the `equals` option
- [#21771](https://github.com/emberjs/ember.js/pull/21771) LinkTo: do not read unknown properties from models
- [#21778](https://github.com/emberjs/ember.js/pull/21778) Correct the destroyable hierarchy in base renderer

The first three all target [`renderComponent`](/ember-released-6-8#toc_rendercomponent), which arrived in Ember 6.8 as a way to render a component into any DOM element. `@ember/test-helpers` v5.5.0 began rendering using `renderComponent` and so several bugs were found and fixed.

The first fix is for `captureRenderTree`, the debug API that the Ember Inspector uses to build its component tree. It only looked at the application's main renderer, and `renderComponent` renders with a renderer of its own, so anything rendered that way was missing from the tree. Ember's own nightly test runs started failing the day after the test helpers release, which is how this one was caught.

The second fix is a memory leak. Destroying the result of a `renderComponent` call tore down what had been rendered, but never removed the root from its renderer, so the renderer, the root, its arguments, and the element it had rendered into all stayed in memory. This was most visible when `renderComponent` was called without an owner, for example from a modifier, because each of those calls creates a new renderer.

The third fix only affects development builds, but it has the most dramatic symptoms. If a render threw an error, and the cleanup that follows also threw because the DOM it was trying to close had already gone, Ember never reset its tracking state. From then on every write to tracked state failed with a backtracking assertion, including in tests that had nothing to do with the original error. The [issue that reported it](https://github.com/emberjs/ember.js/issues/21681) describes one failing test turning roughly 1,000 later tests red 😅 A render error now stays in its own test.

Several of these fixes were backported to 7.3 and even back to the current LTS, 6.12.

### Documentation

`{{#each-in}}` accepts a `key` option in the same way that `{{#each}}` does, but because you are iterating over entries rather than items the special values mean something different. That had never been written down, and the [issue asking for it](https://github.com/emberjs/ember.js/issues/16719) was opened in 2018. The API docs for `{{#each-in}}` now describe it:

| `key=` | Keys on |
| --- | --- |
| `@key` | the property name, or the key of a `Map` |
| omitted, or `@identity` | the value of the entry, so a changed value replaces the DOM for that entry |
| any other string | a path that is looked up on the value |

See [emberjs/ember.js PR #21536](https://github.com/emberjs/ember.js/pull/21536) for the details.

## Ember CLI 7.4

Ember CLI 7.4 is a maintenance release: no new features, no deprecations, and no bugfixes. It includes routine version bumps that happen as part of the release train, which means that newly generated apps are on `ember-source` 7.4 and other blueprint dependencies have been updates. As with 7.3, newly generated apps still get WarpDrive 5.8.

Per our [Node Support Policy](https://github.com/ember-cli/ember-cli/blob/v7.4.0-ember-cli/docs/node-support.md) Ember CLI 7.4 has dropped support for Node 20, as it no longer a supported Node LTS. We have also added support for Node 26 as the active Node LTS. See [Node Support](https://emberjs.com/node-support/) for details of our Node version support schedule.

## Thank You!

A final note: this post was drafted with the help of artificial intelligence, and a human reviewed it in its entirety.

As a community-driven open-source project with an ambitious scope, each of these releases serves as a reminder that the Ember project would not have been possible without your continued support. We are extremely grateful to our contributors for their efforts.
