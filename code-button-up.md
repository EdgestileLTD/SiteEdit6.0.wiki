![](http://cms.siteedit.ru/wiki/img/SE6_button_up.png)

# button up

## template

**[template](#template), [html](#html), [js](#js), [controller](#controller), [css](#css)**

```html
{{ module('button_up.main') }}
```

## html

**[template](#template), [html](#html), [js](#js), [controller](#controller), [css](#css)**

```html
<!-- Для работы модуля нужен jQuery -->
<!-- <script type='text/javascript' src="http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js"></script> -->

<div id="toTop">
    <svg version="1.1" id="Capa_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" x="0px" y="0px" viewBox="0 0 306 306" xml:space="preserve">
        <g>
            <g id="keyboard-arrow-right">
                <polygon points="58.65,267.75 175.95,153 58.65,35.7 94.35,0 247.35,153 94.35,306" /> </g>
        </g>
    </svg>
</div>
```

## js

**[template](#template), [html](#html), [js](#js), [controller](#controller), [css](#css)**

```javascript
$(function() {
    $(window).scroll(function() {
        if($(this).scrollTop() != 0) {
            $('#toTop').fadeIn();
        } else {
            $('#toTop').fadeOut();
        }
    });

    $('#toTop').click(function() {
        $('body,html').animate({scrollTop:0},800);
    });
});
```

## controller

**[template](#template), [html](#html), [js](#js), [controller](#controller), [css](#css)**

```php
<?php

class ButtonUp_Controller extends Controller
{
	public function Main($args = false)
	{
		parent::Main($args);
	}
}
```

## css

**[template](#template), [html](#html), [js](#js), [controller](#controller), [css](#css)**

```css
#toTop {
    width:60px;
    height:60px;
    border-radius: 50%;
    background:#48adb7;
    position:fixed;
    bottom:30px;
    right:30px;
    cursor:pointer;
    display:none;
    opacity: 0.7;
    transition-duration: 0.5s;
}

#toTop:hover {
    opacity: 1.0;
    transition-duration: 0.5s;
}

#toTop svg {
    width:33%;
    height:33%;
    position: absolute;
    top: 33%;
    left: 33%;
    enable-background:new 0 0 306 306;
    transform: rotate(-90deg);
    filter: invert(100%); /* черная-белая стрелка */
}
```