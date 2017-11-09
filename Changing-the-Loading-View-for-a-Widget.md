## Overview
As of 4.0.0.0, Out of the Box Akumina Widgets have markup designated for display while the widget is loading built into their views. The markup displayed for Loading views is contained within the ```{{#if Loading}}``` mustache icon and is can easily be customized.

## Walkthrough
In the following example we will change the Loading view for one of the Hero Items on the Digital Workplace Foundation site to display a custom message. The out of the box Loading view is shown below.

![OOB Loading Widget](https://akumina.azureedge.net/wiki/training/images/4.0.0.0/loading_oob.png)

### Deployment Steps

### CustomLoadingTargetedNews.html
```html
{{#if Loading}}
<div class="ak-hero-banner-item small-6 medium-3 large-3 columns akloading">
    <a href="#" class="ak-hero-banner-link">
        <span class="ak-hero-banner-img"></span>
        <div class="ak-hero-overlay"></div>
        <div class="ak-hero-content">
            <span class="ak-hero-content-type"></span>
            <h2 class="ak-hero-title">This is a Custom Loading View!!!</h2>
        </div>
    </a>
    <div class="ia-widget-loader ia-show"></div>
</div>
{{else}}
<div class="ak-hero-banner-item small-6 medium-3 large-3 columns">
    <a href="{{Link}}" class="ak-hero-banner-link">
        {{#if HasImage}}
        <span class="ak-hero-banner-img" style="background-image: url('{{Image}}')"></span>
        {{else}}
        <span class="ak-hero-banner-img"></span>
        {{/if}}
        <div class="ak-hero-overlay"></div>
        <div class="ak-hero-content">
            <span class="ak-hero-content-type">{{Category}}</span>
            <h2 class="ak-hero-title">{{Title}}</h2>
        </div>
    </a>
</div>
{{/if}}
```
### Result

![Custom Loading Widget](https://akumina.azureedge.net/wiki/training/images/4.0.0.0/loading_custom.png)
