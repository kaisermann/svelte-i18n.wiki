#### addMessages

`import { addMessages } from 'svelte-i18n`

`addMessages(locale: string, ...dicts: Dictionary[]): void`

Merge one ore more dictionary of messages with the `locale` dictionary.

**Example**:

```js
addMessages('en', {
  field_1: 'Name',
}, {
  field_2: 'Last Name'
})
addMessages('pt', {
  field_1: 'Nome',
}, {
  field_2: 'Sobrenome'
})

// Results in dictionary
{
  en: {
    field_1: 'Name',
    field_2: 'Last Name'
  },
  pt: {
    field_1: 'Nome',
    field_2: 'Sobrenome'
  }
}
```

#### register

> `import { register } from 'svelte-i18n'`

`register(locale: string, loader: () => Promise<object>): void`

Registers a async message `loader` for the specified `locale`. The loader queue is executed when changing to related `locale` or when calling `preloadLocale(locale)`.

#### waitLocale

> `import { waitLocale } from 'svelte-i18n'`

`waitLocale(locale: string = $locale): Promise<void>`

Awaits for the `locale` to be updated after fetching any enqueued message loaders. Great to use in the `preload` method of Sapper.

**Example**:

```svelte
<!-- Locale: en -->
<script context="module">
  import { register, waitLocale } from 'svelte-i18n'

  register('en', () => import('./_locales/en.json'))
  register('pt-BR', () => import('./_locales/pt-BR.json'))
  register('es-ES', () => import('./_locales/es-ES.json'))

  export async function preload() {
    // awaits for 'en' loaders
    return waitLocale()
  }
</script>
```

#### preloadLocale

> `import { preloadLocale } from 'svelte-i18n'`

`preloadLocale(locale: string): Promise<void>`

Preloads all the message dictionaries related to the `locale` without changing the current `$locale`.

**Example**:

```js
// Register some loaders
register('en', () => import('./_locales/en.json'))
register('en-US', () => import('./_locales/en-US.json'))
register('en-GB', () => import('./_locales/en-GB.json'))

// Preload the registered messages of en-US and en
preloadLocale('en-US')
```

#### getClientLocale

> `import { getClientLocale } from 'svelte-i18n'`

`getClientLocale(object: Options)`

Helps getting a initial locale following a set of optional heuristics.

```js
const initialLocale = getClientLocale({
  // the default locale, if none found
  default: 'en-US',

  // when 'true', check the 'window.navigator.language'
  navigator: true,

  // key to look for a locale on 'window.location.search'
  // 'example.com?locale=en-US'
  search: 'lang',

  // key to look for a locale on 'window.location.hash'
  // 'example.com#locale=en-US'
  hash: 'locale',

  // pattern to look in the window.location.pathname.
  // It returns the first capturing group.
  pathname: /^\/(.*?)\//,

  // pattern to look in the window.location.hostname.
  // It returns the first capturing group.
  hostname: /^(.*?)\./,
})

locale.set(initialLocale)
```

#### waitInitialLocale

> `import { waitInitialLocale } from 'svelte-i18n'`

`waitInitialLocale(options: Options): Promise<void>`

Sets the initial locale based on the options passed and waits for its messages to load. This is basically a shortcut for [`$locale.set`](/kaisermann/svelte-i18n/wiki/Locale) combined with [`getClientLocale()`](#getclientlocale).

**Example**:

```svelte
<script context="module">
  import { waitInitialLocale } from 'svelte-i18n'

  export async function preload() {
    return waitInitialLocale({
      default: 'en-US',
      navigator: true,
    })
  }
</script>
```
