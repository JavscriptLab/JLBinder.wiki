* data-method : The method for sending server request "Post/Get"
For Example
```html
<div class="outerlayer" data-method="post" data-json="myjson/getcountries">
<div class="innerlayer" data-follow="true">//This is the repitative layer because data-follow attribute here
<span data-key="countrycode"></span>
<span data-key="countryId"></span>
<span data-key="countryName"></span>
<a data-countryId-inline="href" href="gotocountry/{countryId}"></a>
<input data-countryId-attr="href" />
</div>
</div>
```