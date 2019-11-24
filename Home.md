### Getting started

#### Locale dictionaries

A locale dictionary is a regular JSON object which contains all the message definitions for a certain language.

```jsonc
// en.json
{
  "page_title": "Page titlte",
  "sign_in": "Sign in",
  "sign_up": "Sign up",
}

// pt.json
{
  "page_title": "Título da página",
  "sign_in": "Entrar",
  "sign_up": "Registrar",
}
```

#### Adding locale dictionaries

There are two different ways of adding a new dicitonary of messages to a certain locale:

##### Synchronous

Just `import`/`require` your locale `.json` files and pass them to the [`addMessages(locale, dict)`](/kaisermann/svelte-i18n/wiki/Methods#addmessage) method.

```js
import { addMessages } from 'svelte-i18n'

import en from './en.json'
import enUS from './en-US.json'
import pt from './pt.json'

addMessages('en', en)
addMessages('en-US', enUS)
addMessages('pt', pt)

// en, en-US and pt are available
```

##### Asynchronous

A more performant way to load your dictionaries is to register `loader` methods. This way, only the files registered to the current locale will be loaded. A `loader` is a method which must return a `Promise` that resolves to a `JSON` object. A [`$locale`](/kaisermann/svelte-i18n/Locale) value change will automatically load the registered loaders for the new locale.

```js
import { register } from 'svelte-i18n'

register('en', () => import('./en.json'))
register('en-US', () => import('./en-US.json'))
register('pt', () => import('./pt.json'))

// en, en-US and pt are not available yet
```

#### Setting the initial locale

After populating your [`$dictionary`](/kaisermann/svelte-i18n/wiki/Dictionary) with [`addMessages()`](/kaisermann/svelte-i18n/wiki/Methods#addmessages) or registering loaders via [`register()`](/kaisermann/svelte-i18n/wiki/Methods#register), you are ready to set the initial locale of your app. You can use [`setInitialLocale()`](/kaisermann/svelte-i18n/wiki/Methods#setinitiallocale) to help set the initial value and wait for its loading.

If the initial locale is not fully loaded, you have to wait for it's loaders to finish before rendering your app.

In **Svelte**, the [`$isLoading`](/kaisermann/svelte-i18n/wiki/Locale#loading) store can help to only show your app after the initial load as shown in [Locale](/kaisermann/svelte-i18n/wiki/Locale#loading).

In **Sapper**, you can use the `preload` static method:

```svelte
<script context="module">
  import { setInitialLocale } from 'svelte-i18n'

  export async function preload() {
    return setInitialLocale({
      fallback: 'en-US',
      navigator: true
    })
  }
</script>
```

Please note that the `fallback` locale is always loaded, independent of the current locale, since only some messages can be missing.

#### Localizing your app

After having the initial locale set, you're ready to start localizing your app. Import the [`$format`](/kaisermann/svelte-i18n/wiki/Formatting) method, or any of its aliases, to any component that needs to be translated. Then, just call [`$format`](/kaisermann/svelte-i18n/wiki/Formatting) passing the message `id` on your layout and voila! 🎉

```svelte
<script>
  import { _ } from 'svelte-i18n'
</script>

<svelte:head>
  <title>{$_.upper('page_title')}</title>
</svelte:head>

<nav>
  <a>{$_('sign_in')}</a>
  <a>{$_('sign_up')}</a>
</nav>
```
