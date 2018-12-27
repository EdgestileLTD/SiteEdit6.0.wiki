**[YouTube](https://www.youtube.com/watch?v=UyGMdVCNDE0&index=8&list=PLbUus6Y3ByKUrGuqa_cYgF3EWA_fEzsJp)**
[
![YouTube](https://img.youtube.com/vi/UyGMdVCNDE0/maxresdefault.jpg)
](https://www.youtube.com/watch?v=UyGMdVCNDE0&index=8&list=PLbUus6Y3ByKUrGuqa_cYgF3EWA_fEzsJp)

# slider.item

## html

**[html](#html), [css](#css)**

```html
{% set record=part.values.item %}
{# получаем список всех картинок записи по id #}
{% set images=collectionImages(record.id) %}
{# получаем список доп. свойств записи по id #}
{% set fields=collectionFields(record.id) %}


<!-- шапка -->
<section class="jumbotron">
    <div class="container container-margin">
        <div class="row">
            <div class="col-8">
                <h1 class="jumbotron-heading" id="exampleModalLongTitle">
                    {{record.name}}
                </h1>
            </div>
            <div class="col-4 text-right align-middle">
                <a href="/">
                    <button class="btn btn-outline-secondary btn-lg">
                        Главная
                    </button>
                </a>
            </div>
        </div>
    </div>
</section>


<!-- слайдер -->
<div class="container container-margin">
    <div id="carousel-example-generic" class="carousel slide" data-ride="carousel">
        <ol class="carousel-indicators">
            {% set active1 = 0 %}
            {% for image in images %}
                <li data-target="#carousel-example-generic"
                    data-slide-to="{{ active1 }}"
                    class="{% if active1 == 0 %}active{% endif %}"></li>
                {% set active1 = active1 + 1 %}
            {% endfor %}
        </ol>
        <div class="carousel-inner" role="listbox">
            {% set active2 = 0 %}
            {% for image in images %}
                <div class="carousel-item {% if active2 == 0 %}active{% endif %}">
                    <img src="{{ image.full }}" alt="{{ image.alt }}" class="carousel">
                    <div class="carousel-caption">
                        <h3>{{ image.title }}</h3>
                    </div>
                </div>
                {% set active2 = active2 + 1 %}
            {% endfor %}
        </div>
        <a class="left carousel-control" href="#carousel-example-generic" role="button" data-slide="prev">
            <span class="icon-prev" aria-hidden="true"></span>
            <span class="sr-only">Previous</span>
        </a>
        <a class="right carousel-control" href="#carousel-example-generic" role="button" data-slide="next">
            <span class="icon-next" aria-hidden="true"></span>
            <span class="sr-only">Next</span>
        </a>
    </div>
</div>


<!-- доп параметры -->
<div class="container container-margin">
    <div class="row" id="records">
        {% for field in fields.items %}
            <div class="col-md-4">
                <div class="mb-4 additionally">
                    <h4>{{field.name}}</h4>
                    <p>{{field.value}}</p>
                </div>
            </div>
        {% endfor %}
    </div>
</div>


<!-- описание -->
<div class="container container-margin">
    <p>{{record.note}}</p>
</div>


<!-- на главную -->
<div class="container container-margin text-right">
    <a href="/">
        <button class="btn btn-lg btn-outline-secondary">
            Главная
        </button>
    </a>
</div>
```

## css

**[html](#html), [css](#css)**

```css
/* шапка */
.jumbotron {
    padding-left: 0px;
    padding-right: 0px;
    width: 100%;
}

/* контейнеры */
.container-margin {
    margin-bottom: 20px;
}

/* слайдер */
.carousel {
    text-align: center;
    height: 600px;
}

/* доп. параметры */
.additionally {
    padding: 10px
}
```