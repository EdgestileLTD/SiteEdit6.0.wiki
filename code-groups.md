**[YouTube](https://www.youtube.com/watch?v=sIg8zkym1c4&index=7&list=PLbUus6Y3ByKUrGuqa_cYgF3EWA_fEzsJp)**
[
![YouTube](https://img.youtube.com/vi/sIg8zkym1c4/maxresdefault.jpg)
](https://www.youtube.com/watch?v=sIg8zkym1c4&index=7&list=PLbUus6Y3ByKUrGuqa_cYgF3EWA_fEzsJp)

# group

## html

**[html](#html), [css](#css), [indexslider](#indexslider), [ссылка](#ссылка)**

```html
<!-- Дерево списка -->
{% spaceless %}
    <div class="actions">
        <a href="/">
            <svg class="group-svg" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" viewBox="0 0 200 200" xml:space="preserve">
                <path style="fill:#010002;" d="M132.447,46.884h-88.02l7.267-7.267c4.531-4.531,4.531-11.873,0-16.41
                    c-4.531-4.531-11.873-4.531-16.41,0l-27.07,27.07c-0.005,0.005-0.011,0.005-0.011,0.005L0,58.491l8.202,8.197
                    c0,0,0.005,0.005,0.011,0.016L37.214,95.7c2.268,2.268,5.238,3.399,8.202,3.399c2.975,0,5.939-1.131,8.208-3.399
                    c4.531-4.531,4.531-11.873,0-16.41l-9.197-9.197h88.02c23.459,0,42.544,19.091,42.544,42.544s-19.091,42.544-42.544,42.544H16.421
                    c-6.413,0-11.607,5.194-11.607,11.602c0,6.407,5.194,11.602,11.607,11.602h116.026c36.257,0,65.747-29.496,65.747-65.747
                    S168.703,46.884,132.447,46.884z"/>
            </svg>
        </a>
    </div>
    <div>
        <!-- тело рекурсии -->
        {% macro list(items, indent) %}
            {% import _self as tree %}
            {% if indent <= 4 %}
                {% set indent = indent + 1 %}
            {% endif %}

            <ul class="list-group">
                <!-- Перебор дерева списка -->
                {% for item in items %}
                    <div class="input-group">

                        <li class="list-group-item link" id="id{{ item.id }}">
                            <!-- Вывод родительских страниц -->
                            <a
                                class="text-secondary group-a{{ indent }}"
                                href="{{ item.url }}"
                            >{{ item.name }}</a>
                        </li>

                        <div class="input-group-append">
                            <!-- Вывод дочерних страниц -->
                            {% if item.items %}
                                <button type="button" class="btn btn-sm btn-outline-secondary right float-right" data-toggle="collapse" data-parent="#id{{ item.id }}" href="#id{{ item.id }}_child">
                                    <svg class="group-svg" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" viewBox="0 0 306 306" xml:space="preserve">
                                            <polygon points="270.3,58.65 153,175.95 35.7,58.65 0,94.35 153,247.35 306,94.35   "/>
                                    </svg>
                                </button>
                            {% endif %}
                        </div>
                    </div>

                    {% if item.items %}
                        <li class="list-group-item collapse group-li" id="id{{ item.id }}_child">
                            <!-- Рекурсивный вызов списка. Вызов макроса Twig -->
                            {{ tree.list(item.items, indent) }}
                        </li>
                    {% endif %}

                {% endfor %}
            </ul>
        {% endmacro %}
        <!-- Рекурсивный вызов списка. Вызов макроса Twig -->
        {% import _self as tree %}
        {% set indent = 0 %}
        {{ tree.list(part.groups.items, indent) }}
    </div>
{% endspaceless %}
```

## css

**[html](#html), [css](#css), [indexslider](#indexslider), [ссылка](#ссылка)**

```css
.group-a1{
    height:100%;
    padding-left:0;
}

.group-a2{
    height:100%;
    padding-left:10;
}

.group-a3{
    height:100%;
    padding-left:20;
}

.group-a4{
    height:100%;
    padding-left:30;
}

.group-a5{
    height:100%;
    padding-left:40;
}

.group-li{
    color:undefined;
    background-color:undefined;
    padding:0;
    border:0;
}

.group-svg{
    width:20px;
    height:20px;
    enable-background:new 0 0 306 306;
}

.link {
    height:40px;
    min-width: 200px;
    flex: 1;
}

.link a {
    display: block; /* Ссылка как блочный элемент */
    height: 100%; /* Высота на весь слой */
}

.actions {
    text-align: right;
    margin: 10px;
}
```

# indexslider

**[html](#html), [css](#css), [indexslider](#indexslider), [ссылка](#ссылка)**

Шаблон подключения модуля

```html
<div class="container">
    <div class="row">
        <div class="col-4">{{ module('group.main', 'news') }}</div>
        <div class="col">{{ module('slider.main') }}</div>
    </div>
</div>
```

# ссылка

Разделы - Настройки - Шаблон ссылки категорий

    /index/cat/{code}
