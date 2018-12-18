# dropdown.css

**[dropdown.css](#dropdowncss), [nav](#nav), [navelement](#navelement), [indexheader шаблон подключения модуля](#indexheader-шаблон-подключения-модуля)**

```css
.dropdown-submenu {
    position: relative;
}

.dropdown-submenu>.dropdown-menu {
    top: 0;
    left: 100%;
    margin-top: -6px;
    margin-left: -1px;
    -webkit-border-radius: 0 6px 6px 6px;
    -moz-border-radius: 0 6px 6px;
    border-radius: 0 6px 6px 6px;
}

.dropdown-submenu:hover>.dropdown-menu {
    display: block;
}

.dropdown-submenu>a:after {
    display: block;
    content: " ";
    float: right;
    width: 0;
    height: 0;
    border-color: transparent;
    border-style: solid;
    border-width: 5px 0 5px 5px;
    border-left-color: #ccc;
    margin-top: 5px;
    margin-right: -10px;
}

.dropdown-submenu:hover>a:after {
    border-left-color: rgb(109, 109, 109);
}

.dropdown-submenu.pull-left {
    float: none;
}

.dropdown-submenu.pull-left>.dropdown-menu {
    left: -100%;
    margin-left: 10px;
    -webkit-border-radius: 6px 0 6px 6px;
    -moz-border-radius: 6px 0 6px 6px;
    border-radius: 6px 0 6px 6px;
}
```


# nav

**[dropdown.css](#dropdowncss), [nav](#nav), [navelement](#navelement), [indexheader шаблон подключения модуля](#indexheader-шаблон-подключения-модуля)**

```html
<link rel="stylesheet" href="/css/dropdown.css">

<!-- в модуле indexheader вставить -->
<!-- {% include 'nav2.html' ignore missing with {'menu': nav('menu', {'isTree':true})} only %} -->

<!-- Дерево навигации -->
{% spaceless %}
    <nav class="navbar navbar-expand-lg navbar-light">
        <div id="navbarSupportedContent" class="collapse navbar-collapse">
            <ul class="nav navbar-nav">
                {% for item in menu %}
                    {% if item.items %}
                        <li id="id{{ item.id }}" class="nav-item">
                            <a class="nav-link dropdown-toggle" href="{{ item.url }}" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
                                {{ item.name }}
                            </a>
                            {% include "nav2element.html" with {'menu': item.items } %}
                        </li>
                    {% else %}
                        <li id="id{{ item.id }}" class="nav-item">
                            <a class="nav-link" href="{{ item.url }}" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
                                {{ item.name }}
                            </a>
                        </li>
                    {% endif %}

                {% endfor %}

            </ul>
        </div>
    </nav>
{% endspaceless %}
```


# navelement

**[dropdown.css](#dropdowncss), [nav](#nav), [navelement](#navelement), [indexheader шаблон подключения модуля](#indexheader-шаблон-подключения-модуля)**

```html
<ul class="dropdown-menu">
    {% for item in menu %}
        {% if item.items %}
           <li id="id{{ item.id }}" class="dropdown-submenu">
                <a href="{{ item.url }}" class="dropdown-item dropdown-toggle">{{ item.name }}</a>
                {% include "nav2element.html" with {'menu': item.items } %}
            </li>
        {% else %}
            <li id="id{{ item.id }}">
                <a href="{{ item.url }}" class="dropdown-item">{{ item.name }}</a>
            </li>
        {% endif %}
    {% endfor %}
</ul>
```


# indexheader. шаблон подключения модуля

**[dropdown.css](#dropdowncss), [nav](#nav), [navelement](#navelement), [indexheader шаблон подключения модуля](#indexheader-шаблон-подключения-модуля)**

```html
{% include 'nav.html' ignore missing with {'menu': nav('nav', {'isTree':true})} only %}
```

**[dropdown.css](#dropdowncss), [nav](#nav), [navelement](#navelement), [indexheader шаблон подключения модуля](#indexheader-шаблон-подключения-модуля)**
