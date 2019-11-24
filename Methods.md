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

Preloads all the message dictionaries related to the `locale` without changing the current `$locale`. Great to use in the `preload` method of Sapper.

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

#### setInitialLocale

> `import { setInitialLocale } from 'svelte-i18n'`

`setInitialLocale(options: Options): Promise<void> | void`

Sets the initial locale based on the options passed and waits for its messages to load. This methods is also used to set the locale that should be used as a fallback if a certain message wasn't found in the chosen locale.

If the locale dictionary is fully loaded, this method is synchronous. Otherwise, it returns a promise.

**Options:**

`````ts
interface Options {
  // the fallback locale to use if no message is found in the current one
  fallback: string

  // when 'true', check the 'window.navigator.language' to set the current locale
  navigator: boolean

  // key to look for a locale on 'window.location.search'
  // 'example.com?locale=en-US'
  search: string

  // key to look for a locale on 'window.location.hash'
  // 'example.com#locale=en-US'
  hash: string

  // pattern to look in the window.location.pathname.
  // It returns the first capturing group.
  pathname: RegExp

  // pattern to look in the window.location.hostname.
  // It returns the first capturing group.
  hostname: RegExp
}````

**Example**:

```svelte
<script context="module">
  import { setInitialLocale } from 'svelte-i18n'

  export async function preload() {
    return setInitialLocale({
      fallback: 'en-US',
      navigator: true,
    })
  }
</script>
`````
