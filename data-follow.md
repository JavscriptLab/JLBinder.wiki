* data-follow : By Default JLBinder chose first row as the template row. But you need to assign any other row as template row just add "data-follow" attribute for that element.
For Example
```html
<div class="outerlayer" data-json="myjson/getcountries">
<div class="innerlayer">My Blank Layer</div>
<div data-static="true">Total Count:90</div>
<div class="innerlayer" data-follow="true">//This is the repitative layer because data-follow attribute here
<span data-key="countrycode"></span>
<span data-key="countryId"></span>
<span data-key="countryName"></span>
<a data-countryId-inline="href" href="gotocountry/{countryId}"></a>
<input data-countryId-attr="href" />
</div>
</div>
```