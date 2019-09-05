# Sept - 05

* Looking into hard-coded strings
* translation

## Hard-Coded Strings

* TBC

## Translation

There are a few packages that are used for doing translations, a popular one is [react i18next](https://react.i18next.com/guides/quick-start)

Their docs are good, but a few good additional tutorials:

* [Oksana Ivanchenko - how to translate your react app with i18next](https://dev.to/ksushiva/how-to-translate-your-react-js-app-with-i18next-12mn)

Once you have done the steps to setup i18next in your application, to start translating content on components - depending on your preferred approach, can use a higher order component, a hook, or a render prop.

While i18next supports a few options for loading resource files - it may be easier to load them up on init instead of using the backend plugin, but up to you on how you approach this.

If you have your i18n file setup similar to how the docs show

```jsx
// modified from the docs - https://react.i18next.com/guides/quick-start#configure-i-18-next
import i18n from "i18next";
import { initReactI18next } from "react-i18next";

// the translations
// (tip move them in a JSON file and import them)
const resources = {
  en: {
    translation: {
      "Create New Cohort Application Form": "Create New Cohort Application Form"
    }
  },
 fr: {
    translation: {
      "Create New Cohort Application Form": "Créer un nouveau formulaire de demande de cohorte",
      "Place holder for form" : "Place holder for form-fr"
    }
  }
};

i18n
  .use(initReactI18next) // passes i18n down to react-i18next
  .init({
    resources,
    lng: "en",
    keySeparator: false, // we do not use keys in form messages.welcome (can if you want -- just pulling from the docs)
    interpolation: {
      escapeValue: false // react already safes from xss
    }
  });

  export default i18n;
```

Then for example in [create cohort](https://github.com/bridge-school/bridge-applications-8-frontend/blob/90ec0121a61c834e607bea127d0c5dd6ffc46586/src/admin/create-cohort/create-cohort.js)


```jsx
import React from "react";

const CreateCohort = () => {
  return (
    <>
      <h1>Create New Cohort Application Form</h1>
      <p>Place holder for form</p>
    </>
  );
}

export default CreateCohort;
```

would become 

```jsx
import React from "react";
import { useTranslation } from "react-i18next";

const CreateCohort = () => {
  const { t } = useTranslation();
  return (
    <>
      <h1>{t("Create New Cohort Application Form")}</h1>
      <p>{t("Place holder for form")}</p>
    </>
  );
};

export default CreateCohort;

```
For now, I wouldn't worry about doing actual french translations, although one thing I have done in the past to see if language swapping is working - is putting a suffix of '-fr' onto the translations.

If you notice the config, the `keySeperator` is set to false. If you were to set this to `'.'` instead, your config might look like:

```jsx
import i18n from "i18next";
import { initReactI18next } from "react-i18next";

// the translations
// (tip move them in a JSON file and import them)
const resources = {
  en: {
    translation: {
      createForm: {
          header: 'Create New Cohort Application Form!'
      }
    }
  },
 fr: {
    translation: {
      createForm: {
        header: 'Header in French'
      }
    }
  }
};

i18n
  .use(initReactI18next) // passes i18n down to react-i18next
  .init({
    resources,
    lng: "en",
    keySeparator: '.', // we do not use keys in form messages.welcome (can if you want -- just pulling from the docs)
    interpolation: {
      escapeValue: false // react already safes from xss
    }
  });

  export default i18n;
```

and in your component:

```jsx
import React from "react";
import { useTranslation } from "react-i18next";

const CreateCohort = () => {
  const { t } = useTranslation();
  return (
    <>
      <h1>{t("createForm.header")}</h1>
      <p>{t("createForm.placeHolder")}</p>
    </>
  );
};

export default CreateCohort;
```

Each `.` is basically navigating down the JSON tree to get the value. 

There are tradeoffs to both approaches, with the first approach - it's a bit faster to start adding translations, for a larger application I might be more inclined to go with the keySeperator, but for a smaller application - maybe not using a keySeperator could get things going a bit faster.

