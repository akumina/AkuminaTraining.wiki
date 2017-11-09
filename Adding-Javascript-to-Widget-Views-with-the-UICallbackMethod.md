## Overview
As of 4.0.0.0, the **UICallbackMethod** property surfaces an integration point where we pass a callback function that is called after data is bound to the Widget's view html. This enables view specific javascript (like a jquery plugin or click eventing) to be executed when the widget is loaded.

### Addendum
The UICallbackMethod is currently only available within the GenericList and GenericItem widgets.

## Walkthrough
In the following Walkthrough, we will incorporate an FAQ widget whose answers will slide up and down via a jquery accordion menu. The jquery will be bound to an onclick event within the UICallbackMethod.

### Deployment Steps

### FAQ_AK list

### FaqWithUiCallback.html
```html
<style>
    .ak-faq-list
    {
        overflow-x:visible;
    }
</style>

<div class="interAction">
    <div class="ak-faq-list ak-module">
        <h4 class="ak-module-header">{{translate "dashboard.faqtitle"}}</h4>
        <ul>
            {{#if HasItems}}
            {{#Items}}
            {{#Active}}
            <li>
                <h5 class="ak-faq-question"><a href="#"><i class="fa fa-caret-right"></i> {{Title}}</a></h5>
                <div class="ak-faq-answer"><p>{{{Answer}}}</p></div>
            </li>
            {{/Active}}
            {{/Items}}
            {{else}}
            <h2>{{translate "dashboard.nofaqfound"}}</h2>
            {{/if}}

        </ul>
        <a class="ak-faqs-more ak-module-more-link" href="{{ViewMoreLink}}">{{ViewMoreText}} &rsaquo;</a>
    </div>
</div>
```
### UICallbackMethod

```javascript
/* BEGIN - FAQ UI Callback */
function faqUiCallback(control, props) {
	console.log(control);
	console.log(props);
	
	$('.ak-faq-question').click(function (event) {

        event.preventDefault();

        //close any open questions
        $(this).parent().siblings().children('.ak-faq-answer').slideUp();
        $(this).parent().siblings().children('h5').children('a').children('i').removeClass('fa-rotate-90');

        //open the answer for the question
        $(this).siblings('.ak-faq-answer').slideDown();

        //rotate icon
        if (!$(this).children('a').children('i').hasClass('fa-rotate-90')) {
            $(this).children('a').children('i').addClass('fa-rotate-90');
        }
        else
        {
            $(this).siblings('.ak-faq-answer').slideUp();
            $(this).children('a').children('i').removeClass('fa-rotate-90');
        }

    });
}
/* END - FAQ UI Callback */
```

### Widget Instance

### Result