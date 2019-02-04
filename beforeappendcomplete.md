* beforeappendcomplete : This event will triggers before start binding after json request.

For example if you need to convert your value to lower case manually
```html
<div class="outerlayer" data-method="post" data-json="myjson/getcountries">
<div class="innerlayer" data-follow="true">//This is the repitative layer because data-follow attribute here
<span data-key="countrycode" class="countrycode"></span>
<span data-key="countryId"></span>
<span data-key="countryName"></span>
<a data-countryId-inline="href" href="gotocountry/{countryId}"></a>
<input data-countryId-attr="href" />
</div>
</div>
```
```javscript
$(document).ready(function(){
$('body').on('beforeappendcomplete','.outerlayer',function(e,obj){
//e=eventd data
/// Your js statement here
})
})
```