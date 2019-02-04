* beforeappend : This event will triggers before for each data-key or data-{json key}-attr or inline JLBinder selectors before the JLBinder functionality of particular cell.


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
$('body').on('beforeappend','.countrycode',function(e,obj){
//e=eventd data
//obj= your json value and key
/// Your js statement here
$(this).html(obj.value.toLowerCase());

})
})
```