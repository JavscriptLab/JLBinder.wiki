* data-{your json key here}-inline : add values in your inline attributes content

```html
<div class="outerlayer" data-json="myjson/getcountries">
<div class="innerlayer">//This is the repitative layer
<span data-key="countrycode"></span>
<a data-countryId-inline="href" href="gotocountry/{countryId}"></a>
</div>
</div>
```
It will add country id inside href value after slash inside curely brackets
curely bracket is must to represent json key