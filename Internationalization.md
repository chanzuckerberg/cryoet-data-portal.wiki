Internationalization (i18n) is handled via [i18next](https://www.i18next.com/) and [remix-i18next](https://github.com/sergiodxa/remix-i18next) and are stored in the `public/locales/<lang>/translations.json` file (i.e. [english](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/frontend/packages/data-portal/public/locales/en/translation.json). Translations can be used via the `useI18n()` hook or the `<I18n />` component.

## `useI18n()` hook

The [`useI18n()`](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/frontend/packages/data-portal/app/hooks/useI18n.ts) hook is a wrapper over the [`useTranslation()`](https://react.i18next.com/latest/usetranslation-hook) function that returns a strictly typed `t` function with the translations from `translations.json`:

```json
{
  "hello": "Hello!"
}
```

```tsx
import { useI18n } from 'app/hooks/useI18n'

function Example() {
  const { t } = useI18n()
  return <p>{t('hello')}</p>
}
```

The hook should be preferred in most cases unless you need to render nested JSX that is part of the i18n string.

## `<I18n />` component

The `<I18n />` component is a wrapper over the [`<Trans />`](https://react.i18next.com/latest/trans-component) component that includes several core components for rendering nested JSX like bold text or URLs:

```json
{
  "helloBold": "<bold>Hello!</bold>"
}
```

```tsx
import { I18n } from 'app/components/I18n'

function Example() {
  return <I18n i18nKey="helloBold" />
}
```
