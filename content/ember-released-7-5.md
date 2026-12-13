---
title: Ember 7.5 Released
authors:
  - jared-galanis
date: 2026-12-11T00:00:00.000Z
tags:
  - releases
  - '2026'
  - version-7-x
---

<!-- DRAFT NOTES: remove this comment before publishing.

Written from the stable v7.5.0-ember-source release (2026-12-10).

1. Ember CLI 7.5.0 is not released yet. The "Ember CLI 7.5" section is based on v7.5.0-beta.1-ember-cli,
   @ember/app-blueprint v7.5.0-beta.1 and the open PR ember-cli/ember-app-blueprint#355. Re-check it at stable.
2. The guide for `Evented` is live at /id/deprecated-evented, but Ember 7.5 prints /id/deprecate-evented, which is
   not found. This post links to the address that works. If the guide is renamed, update the link in the table.
3. Ask the core team: standard (stage 3) decorator support, emberjs/ember.js#20868, is in 7.5.0 but the changelog
   does not list it as a feature. It only lists the follow-up fix #21636. This post leaves both out.
4. Ask the core team: `deprecate-computed-macros` is enabled in 7.5.0, but the PR that moves RFC #1234 to
   Ready for Release (emberjs/rfcs#1246) is still open.
5. Ask the core team to confirm the paragraph about WarpDrive and the sentence about `Comparable`.
-->

<!-- alex ignore just -->

The Ember project is excited to announce the release of Ember v7.5. This is a standard minor release as part of the [Ember Release Train process](https://emberjs.com/releases/).

This release is about making room. It turns on deprecations for a large part of the classic object model, including mixins, `Evented`, proxies, Ember arrays, and `@ember/utils`, so that they can be removed in Ember 8. It also introduces the Route Manager API, the first piece of groundwork for a new router, and makes tracked state cheaper to work with 💪

## Ember.js 7.5

Ember.js 7.5 introduces one new feature, the Route Manager API from [RFC #1169](https://rfcs.emberjs.com/id/1169-route-manager-api), which is aimed at framework and addon authors. It enables 22 deprecations, includes a set of performance improvements to the reactivity system, and ships six bugfixes.

### Before you upgrade: update `@ember/test-helpers`

Ember 7.5 requires **`@ember/test-helpers` 5.5.1 or newer**. Older versions built the root view of every rendering test out of a private class called `OutletView`, and that class is gone in 7.5.

Newly generated apps already have a new enough version, but nothing will warn you at install time if your lockfile still has an older one. Instead every test that uses `setupRenderingTest` will fail. If that happens the error now tells you which version you need, so update `@ember/test-helpers` first and then upgrade `ember-source`.

Error message added in [emberjs/ember.js PR #21881](https://github.com/emberjs/ember.js/pull/21881)

### Deprecating the classic object model

Before JavaScript had classes, Ember had its own object model. It came with mixins for sharing behaviour, proxies for wrapping objects, arrays that could tell the framework when they changed, and an event system. All of that solved real problems at the time. Since then JavaScript has gained native classes, getters, and `Proxy`, and [Ember Octane](https://blog.emberjs.com/octane-is-here) gave us tracked properties, so for most people these APIs are something that they only run into in older code.

Ember 7.5 deprecates them. Some of these deprecations have been sitting in `ember-source` since 7.3 without being switched on, and 7.5 is the release where they start to show up in your console:

<table>
  <thead>
    <tr>
      <th>Deprecated</th>
      <th>What to use instead</th>
      <th>Removed in</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-mixins"><code>Mixin.create()</code></a></td>
      <td>Functions that return a subclass, services, or plain functions</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecated-evented"><code>Evented</code>, <code>@ember/object/events</code>, and <code>on()</code> from <code>@ember/object/evented</code></a></td>
      <td>Tracked state, or a direct method call</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/target-action-support"><code>send()</code> and <code>triggerAction()</code></a></td>
      <td>Call the method directly</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-object-proxy"><code>ObjectProxy</code></a> and <a href="https://deprecations.emberjs.com/id/deprecate-array-proxy"><code>ArrayProxy</code></a></td>
      <td>Tracked properties, or a native <code>Proxy</code></td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-promise-proxy-mixin"><code>PromiseProxyMixin</code></a></td>
      <td><code>async</code>/<code>await</code> with tracked state</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-ember-array-a"><code>A()</code></a> and the <a href="https://deprecations.emberjs.com/id/deprecate-ember-array-mixin"><code>EmberArray</code></a>, <a href="https://deprecations.emberjs.com/id/deprecate-mutable-array-mixin"><code>MutableArray</code></a>, and <a href="https://deprecations.emberjs.com/id/deprecate-native-array-mixin"><code>NativeArray</code></a> mixins</td>
      <td>Native arrays, or <code>trackedArray</code></td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-query-param-ember-array">Ember array methods on query params</a>, such as <code>pushObject</code></td>
      <td>Assign a new array</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-ember-utils">Everything in <code>@ember/utils</code></a>, and the <code>empty</code>, <code>notEmpty</code>, and <code>none</code> macros</td>
      <td>Native JavaScript</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-array-computed-macros">Array computed macros</a>, such as <code>filterBy</code>, <code>mapBy</code>, and <code>sort</code></td>
      <td>A getter that uses native array methods</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-observable-mixin">Applying the <code>Observable</code> mixin yourself</a></td>
      <td>Native classes with tracked properties</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td><a href="https://deprecations.emberjs.com/id/deprecate-computed-macros">The other computed macros</a>, such as <code>alias</code>, <code>equal</code>, and <code>not</code></td>
      <td>A getter</td>
      <td>9.0</td>
    </tr>
  </tbody>
</table>

The other seven cover private or empty mixins: `Enumerable`, `MutableEnumerable`, `ControllerMixin`, `ActionHandler`, `ProxyMixin`, `ContainerProxyMixin`, and `RegistryProxyMixin`. Very few apps will have used them directly. They are deprecated as a courtesy and will be removed in 7.9, after the next LTS. The private `Comparable` mixin was deprecated in the same way in 7.2, and that period is now over, so using it in 7.5 throws an error.

If you have been writing Octane-style code, a lot of these migrations make the code shorter. Here is a class that uses some of the deprecated macros along with `isEmpty`:

```js
import { tracked } from '@glimmer/tracking';
import { alias, filterBy, gt } from '@ember/object/computed';
import { isEmpty } from '@ember/utils';

export default class Cart {
  @tracked customer;
  @tracked items = [];
  @tracked total = 0;

  @alias('customer.name') customerName;
  @gt('total', 100) hasFreeShipping;
  @filterBy('items', 'isGift', true) gifts;

  get canCheckOut() {
    return !isEmpty(this.items);
  }
}
```

And here is the same class with nothing in it but tracked properties and getters:

```js
import { tracked } from '@glimmer/tracking';

export default class Cart {
  @tracked customer;
  @tracked items = [];
  @tracked total = 0;

  get customerName() {
    return this.customer?.name;
  }

  get hasFreeShipping() {
    return this.total > 100;
  }

  get gifts() {
    return this.items.filter((item) => item.isGift);
  }

  get canCheckOut() {
    return this.items.length > 0;
  }
}
```

There are no dependent keys to keep in sync, because a getter updates when any tracked property that it reads changes. One difference to look out for is that `alias` also lets you write to the property. If you were relying on that, you need to add a setter as well.

The other common case is an array that you change in place. `A()` was how you told Ember about those changes, and its replacement is `trackedArray`, which is built into Ember and uses the array methods that you already know:

```js
import { trackedArray } from '@ember/reactive/collections';

const tags = trackedArray(['ember', 'glimmer']);

tags.push('vite');
tags.at(-1); // 'vite'
```

Now for the honest part 😅 If you have an app that has been around for a while this is going to be a noisy upgrade, and not all of the noise will come from your own code. Addons can trigger these deprecations too. The one you are most likely to see is WarpDrive: the `@warp-drive/legacy` package, which provides the classic `Model` API, uses several of the deprecated APIs internally. Some of those uses have been fixed, but the fixes are not in a stable WarpDrive release yet.

**What does this mean for you?** Nothing in the table stops working in 7.5, and you have until Ember 8 to deal with most of it. We suggest that you:

- Use [ember-cli-deprecation-workflow](https://github.com/ember-cli/ember-cli-deprecation-workflow) to silence everything that you have today, and then work through the deprecations one at a time.
- Update your addons before you start on your own code, so that you are not chasing warnings that have already been fixed.
- If your app still uses classic classes, run the [ember-native-class-codemod](https://github.com/ember-codemods/ember-native-class-codemod) before you tackle mixins.

It is also worth knowing what is not deprecated. The `RouterService` keeps its `on` and `off` methods, so listening for `routeDidChange` is still fine. `EmberObject`, `computed`, and `isArray` do not trigger a deprecation in this release either. There is an accepted RFC to [deprecate `EmberObject`](https://rfcs.emberjs.com/id/1234-deprecate-ember-object) on the way to Ember 9, so new code is better off without it.

There is also one small change in behaviour. The `sort` macro and `sortBy` no longer use `compare` from `@ember/utils`. Lists of strings, numbers, booleans, or dates sort as you would expect, but if you were sorting a list that mixes different types, or objects with a custom `compare` method, the order may change.

These deprecations implement RFCs [#334](https://rfcs.emberjs.com/id/0334-deprecate-ember-utils), [#1041](https://rfcs.emberjs.com/id/1041-deprecate-target-action-support), [#1111](https://rfcs.emberjs.com/id/1111-deprecate-evented-mixin), [#1112](https://rfcs.emberjs.com/id/1112-deprecate-proxy), [#1114](https://rfcs.emberjs.com/id/1114-deprecate-ember-array), [#1116](https://rfcs.emberjs.com/id/1116-deprecate-mixins), and part of [#1234](https://rfcs.emberjs.com/id/1234-deprecate-ember-object).

Introduced in emberjs/ember.js PRs [#21517](https://github.com/emberjs/ember.js/pull/21517), [#21542](https://github.com/emberjs/ember.js/pull/21542), [#21577](https://github.com/emberjs/ember.js/pull/21577), [#21579](https://github.com/emberjs/ember.js/pull/21579), [#21588](https://github.com/emberjs/ember.js/pull/21588), [#21632](https://github.com/emberjs/ember.js/pull/21632), [#21687](https://github.com/emberjs/ember.js/pull/21687), and [#21688](https://github.com/emberjs/ember.js/pull/21688)

### The Route Manager API

If you have ever wondered how Ember can support both classic components and Glimmer components in the same app, the answer is managers. A component manager sits between the rendering engine and a component class. The rendering engine only talks to the manager, and the manager knows how to create and update that particular kind of component. Helpers and modifiers work the same way.

Routes never had that. The router called methods like `model`, `setupController`, and `activate` on the `Route` class directly, so there was only ever one kind of route, and any change to the router risked breaking it.

Ember 7.5 implements [RFC #1169](https://rfcs.emberjs.com/id/1169-route-manager-api) and puts a manager in between. You connect a manager to a base class with `setRouteManager`:

```js
import { setRouteManager } from '@ember/routing';
import MyRouteManager from './my-route-manager';

export default class MyRoute {}

setRouteManager((owner) => new MyRouteManager(owner), MyRoute);
```

The manager then implements a small set of hooks. `willEnter`, `enter`, and `didEnter` run as a route is visited, `willExit`, `exit`, and `didExit` run as it is left, and `getInvokable` returns the component to render. The existing `Route` class now goes through a manager of its own, which is what keeps it working the way it always has.

This makes it possible to experiment with new kinds of routes in an addon, without forking the router. A route that renders a component and has no controller is one example from the RFC. A manager also receives an `AbortSignal` that it can pass to `fetch`, and it can start loading a child route's data without waiting for the parent.

Like the [Strict Resolver in Ember 7.2](/ember-released-7-2#toc_built-in-strict-resolver), this is one step on a longer road. Ember does not ship a new route base class yet, and rendering has not changed: a parent route still does not appear until the data for its children has loaded.

**What does this mean for you?** If you are an app developer, nothing. Your routes behave as they did in 7.4 and there is nothing to migrate. If you write addons or like to experiment with routing, we would love to hear what you build.

Introduced in [emberjs/ember.js PR #21460](https://github.com/emberjs/ember.js/pull/21460)

### Cheaper tracked state

Whenever Ember runs a getter marked with `@cached`, or renders part of a template, it writes down every tracked value that was read so that it knows when to run it again. That bookkeeping used to create a few short-lived objects each time. Ember 7.5 reuses them instead.

In a [benchmark of the reactivity system](https://github.com/NullVoxPopuli-ai-agent/ember-reactivity-bench) on its own, updating a graph of cached values takes about 0.6 times as long as before. On top of that, a `@cached` getter that reads the same two or more tracked values as last time runs 25% to 28% faster, and creating a standalone value with [`tracked()`](/ember-released-7-3#toc_tracked-outside-of-classes) takes about half the time.

Most apps spend far more time on rendering than on this bookkeeping, so don't expect the whole app to speed up by that much. In Ember's own rendering benchmark an earlier version of these changes used 2.1% less script time overall. Selecting a row was around 10% faster, while some of the phases that clear a large table were slower.

Improved in emberjs/ember.js PRs [#21663](https://github.com/emberjs/ember.js/pull/21663), [#21664](https://github.com/emberjs/ember.js/pull/21664), [#21665](https://github.com/emberjs/ember.js/pull/21665), [#21666](https://github.com/emberjs/ember.js/pull/21666), and [#21667](https://github.com/emberjs/ember.js/pull/21667), with smaller savings in [#21598](https://github.com/emberjs/ember.js/pull/21598), [#21600](https://github.com/emberjs/ember.js/pull/21600), and [#21601](https://github.com/emberjs/ember.js/pull/21601)

### Bug Fixes

Ember.js 7.5 introduces six bugfixes:

- [#21807](https://github.com/emberjs/ember.js/pull/21807) Allow a component as a mounted engine's application template
- [#21825](https://github.com/emberjs/ember.js/pull/21825) Clear the `renderComponent` target without `innerHTML`
- [#21694](https://github.com/emberjs/ember.js/pull/21694) Do not hide a change after a read of a `@dependentKeyCompat` getter
- [#21639](https://github.com/emberjs/ember.js/pull/21639) Destroy modifiers in the same order in development and production
- [#21707](https://github.com/emberjs/ember.js/pull/21707) Fix the published types related to `ModifierManager` and `HelperManager`
- [#21727](https://github.com/emberjs/ember.js/pull/21727) Keep generic classes generic through `extend()`

The first fix is for people who use engines. A route template can be a `<template>` tag component, but the application template of an engine that you render with `{{mount}}` could not, and failed with `templateFactory is not a function`. Now it can, and it receives `@model` and `@controller` like any other route template.

The second one matters if your site has a strict content security policy. `renderComponent` emptied its target element by setting `innerHTML` to an empty string, and browsers that enforce [Trusted Types](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) reject any string there, even an empty one.

The third is worth knowing about if you are part way through a migration from computed properties to tracked properties. If you read a `@dependentKeyCompat` getter after changing the tracked state behind it, any computed property that depended on that getter kept its old value.

This release also includes the two fixes that already shipped in 7.4.1 and 7.4.2, which we covered in the [Ember 7.4 release blog](/ember-released-7-4#toc_bug-fixes).

### Documentation

Three long-standing gaps in the API docs have been filled. The docs for `{{on}}` now explain [which listener runs first](https://github.com/emberjs/ember.js/pull/21653) when a component has its own `{{on}}` and the caller passes another one through `...attributes`. The docs for `{{get}}` explain [how it treats a key that contains a period](https://github.com/emberjs/ember.js/pull/21651). `setModifierManager` and modifier `capabilities` have been public for years and now have [API docs of their own](https://github.com/emberjs/ember.js/pull/21652).

## Ember CLI 7.5

Ember CLI 7.5 is a maintenance release for `ember-cli` itself: no new features, no deprecations, and no bugfixes. The changes are in what you get when you generate a new app.

### New apps use the recommended WarpDrive store

A new app that includes WarpDrive used to set up its store with `useLegacyStore` from `@warp-drive/legacy`. It now uses `useRecommendedStore` from `@warp-drive/core`, and the legacy package is no longer installed:

```js
import { useRecommendedStore } from '@warp-drive/core';
import { JSONAPICache } from '@warp-drive/json-api';

const Store = useRecommendedStore({
  cache: JSONAPICache,
  handlers: [],
  schemas: [],
});

export default Store;
```

With this store you describe your data with schemas rather than `Model` classes, and records are stricter: reading a field that is not in the schema throws an error in development. It also keeps new apps clear of the deprecations that we talked about above. This only affects newly generated apps, so if you have an existing app that uses `Model` you don't need to change your store. The WarpDrive version itself has not changed, and new apps still get WarpDrive 5.8.

Introduced in [ember-cli/ember-app-blueprint PR #338](https://github.com/ember-cli/ember-app-blueprint/pull/338), with the same change for the classic blueprint in [ember-cli/ember-cli PR #11075](https://github.com/ember-cli/ember-cli/pull/11075)

### New apps use QUnit 3

New apps now get QUnit 3. If you want to make the same update in an existing app, start with the [QUnit 3 upgrade guide](https://qunitjs.com/upgrade-guide-3.x/). QUnit 3 lowers the default test timeout to 3 seconds, but that does not affect Ember apps because `ember-qunit` sets its own timeout of 60 seconds.

Introduced in [ember-cli/ember-app-blueprint PR #336](https://github.com/ember-cli/ember-app-blueprint/pull/336)

## Thank You!

A final note: this post was drafted with the help of artificial intelligence, and a human reviewed it in its entirety.

As a community-driven open-source project with an ambitious scope, each of these releases serves as a reminder that the Ember project would not have been possible without your continued support. We are extremely grateful to our contributors for their efforts.
