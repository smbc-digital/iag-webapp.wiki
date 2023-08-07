As part of the new Stockport.gov.uk site there is a reference typographical scale.

SASS for this scale can be found in `src/StockportWebApp/wwwroot/assets/sass/stockportgov/modules/_typogrpahy.scss`


## CSS Classes

| Class  | Desktop size, px size, line-height | Mobile | Description/Usage |
|---|---|---|---|
| **.h-xl** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading eXtra Large |
| **.h-l** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading Large |
| **.h-ml** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading Medium Large |
| **.h-m** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading Medium |
| **.h-s** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading Small |
| **.h-xs** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Heading eXtra Small |
| **.lead** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Lead paragraph text this should be used to emphasise body text that is generally not a header |
| **.body** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Base text size the website used by default it should be used for everyday paragraph/body text where there is no reason for it to be bigger |
| **.body-small** | 3rem 48px 1.041666667 | 2rem 32px 1.09375 | Small paragraph text to used sparingly when text needs to be de-emphasised |



 , Desktop : 2.25rem 36px 1.11111111; Mobile: 1.75rem 28px 1.25

**.h-ml ** heading Medium Large, Desktop : 1.65rem 26.4px 1.5; Mobile: 1.35rem 21.6px 1.3

**.h-m ** heading Medium, Desktop : 1.5rem 24px 1.25; Mobile: 1.1875rem 19px 1.5

**.h-s ** heading Small, Desktop : 1.3rem 20.8px 1.45; Mobile: 1.1875rem 19px 1.5

**.h-xs ** heading eXtra Small, Desktop : 1.1875rem 48px 1.5; Mobile: 1.1875rem 19px 1.5

**.lead ** Desktop : 1.5rem 24px 1.3; Mobile: 1.35rem 21.6px 1.3, 

**.body ** Desktop : 1.1875rem 19px 1.5; Mobile: 1.1875rem 19px 1.5; 

**.body--small** : Desktop : 1rem 16px 1.5; Mobile: 1rem 16px 1.5;  

## Mixins

When building components the above are made available as [SASS mixins](https://sass-lang.com/documentation/at-rules/mixin/). Mixins cans be used to add typographical styling to semantically named components. For example the below should result in the `<h2>` or any heading having the typographical styling associated with the h-l mixin. 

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
