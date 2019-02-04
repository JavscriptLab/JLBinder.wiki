* data-noresult : If no result in json this element will show 
For Example
```html
<div class="outerlayer" data-json="myjson/getcountries">
<div class="innerlayer">//This is the repitative layer
<span data-key="countrycode"></span>
<span data-key="countryId"></span>
<span data-key="countryName"></span>
<a data-countryId-inline="href" href="gotocountry/{countryId}"></a>
<input data-countryId-attr="href" />
</div>
<div data-noresult="true">No Results Found</div>
</div>
```