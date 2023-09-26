As part of the new Stockport.gov.uk site there is a reference typographical scale.

SASS for this scale can be found in `src/StockportWebApp/wwwroot/assets/sass/stockportgov/modules/_typogrpahy.scss`


## CSS Classes

| Class  | Desktop size, px size, line-height | Mobile | Description/Usage |
|---|---|---|---|
| **.h-xl** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading eXtra Large |
| **.h-l** | 2.25rem 36px 1.11111111 | 1.75rem 28px 1.25 | Heading Large |
| **.h-ml** | 1.65rem 26.4px 1.5 | 1.35rem 21.6px 1.3 | Heading Medium Large |
| **.h-m** | 1.5rem 24px 1.25 | 1.1875rem 19px 1.5 | Heading Medium |
| **.h-s** | 1.3rem 20.8px 1.45 | 1.1875rem 19px 1.5 | Heading Small |
| **.h-xs** | 1.1875rem 19px 1.5 | 1.1875rem 19px 1.5 | Heading eXtra Small |
| **.lead** | 1.5rem 24px 1.3 |  1.1875rem 19px 1.5 | Lead paragraph text this should be used to emphasise body text that is generally not a header |
| **.body** | 1.1875rem 19px 1.5 | 1.1875rem 19px 1.5 | Base text size the website used by default it should be used for everyday paragraph/body text where there is no reason for it to be bigger |
| **.body--small** | 1rem 16px 1.5 |  1rem 16px 1.5 | Small paragraph text to used sparingly when text needs to be de-emphasised |

NOTE: h-* styles are generally presented with a bold font-weight, Lead, body and body-small are presented with a normal font-weight.

## Mixins

When building components out preffered method for applying typographical style should be to use [SASS mixins](https://sass-lang.com/documentation/at-rules/mixin/). Mixins cans be used to add typographical styling to semantically named components. For example the below should result in the `<h2>` or any heading having the typographical styling associated with the h-l mixin. 

```
.section {
    &__title {
        @include h-l;
    }
}
```

```
<h2 class="section__title">
 Title Goes Here
</h2>
```

## Headings

Unless overridden headings will receive the following styling by default

h1 - h-xl

h2 - h-l

h3 - h-m

h4, h5, h6 - h-s