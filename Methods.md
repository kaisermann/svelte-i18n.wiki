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

#### configure

> `import { configure } from 'svelte-i18n'`

`configure(options: Options): void`

```ts
interface Options {
  fallbackLocale: string
  initialLocale: string
  formats: Formats
  loadingDelay: number
}
```
