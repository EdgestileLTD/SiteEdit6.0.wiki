![](http://cms.siteedit.ru/wiki/img/SE6_auth.png)

# authorization

## template.html

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```html
<!-- подключение страницы авторизации (например к index-странице) -->
{% if isAuth() %}                                           <!-- проверка авторизации -->
    <li><a href="?logout" class="text-white">Выйти</a></li> <!-- разлогиниться -->
{% else %}
    <li><a href="{{ url('aauthorization') }}" class="text-white">Авторизация</a></li>
    <li><a href="{{ url('aregistration') }}" class="text-white">Регистрация</a></li>
{% endif %}


<!-- страница авторизации -->
<html lang="en">
    {% include 'head.html' %}                              <!-- <head> -->

    <body>
        {% include 'indexheader.html' %}                   <!-- шапка -->

        <main role="main">
            <section class="jumbotron text-center">
                <div class="container">
                    {% if isAuth() %}                      <!-- проверка авторизации -->
                        <p>{{ seUserName() }}</p>          <!-- имя пользователя -->
                        <p>Вы авторизованны!</p>
                    {% else %}
                        {{ module('authorization.main') }} <!-- авторизация -->
                    {% endif %}
                </div>
            </section>
        </main>

        <footer class="text-muted">
            {% include 'indexfooter.html' %}               <!-- подвал -->
        </footer>

        {% include 'scripts.html' %}                       <!-- <script> -->
    </body>
</html>
```

## html.html

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```html
<!-- Сообщение об ошибке-->
<div
    id       = "alertDanger"
    tabindex = "-1"
    class    = "alert alert-danger"
    role     = "alert"
    style    = "display: none;"
>
    <h4>Неверный логин/пароль</h4>
    <p>Введен неверный пароль, повторите попытку</p>
</div>


<!-- форма авторизации -->
<form
    class  = "form"
    id     = "formAuthorization"
    method = "post"
    action = "{{ handler }}"
>

    <div class="form-group">
        <label for="exampleInputEmail1">Email*</label>
        <input type="email" class="form-control" placeholder="" name="email" required>
    </div>

    <div class="form-group">
        <label for="exampleInputPassword1">Пароль*</label>
        <input type="password" class="form-control" placeholder="" name="password" required>
    </div>

    <button type="submit" class="btn btn-primary">Войти</button>

</form>
```

## js.js

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```javascript
/** Обработчик формы
 *
 * @param {str} form[0].action   адрес для вызова метода handler
 * @param {str} form.serialize() данные формы
 * @param {obj} data             данные ответа контроллера
 */

$("#formAuthorization").on('submit', function(e){

    e.preventDefault()
    var form = $(this)

    $.ajax({
        url      : form[0].action,
        type     : "post",
        dataType : 'json',
        data     : form.serialize(),
        success  : function(data){
            //$(".form-control").val("") // очистка формы
            if (data.status == 'error') {
                $('#alertDanger').show();
            } else if (data.status == 'success') {
               $(location).attr('href', '/');
            }
        }
    });

});
```

## controller.php

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```php
<?php

class Authorization_Controller extends Controller
{

    /**
     * @method        Handler      Обработка запросов
     * @method        AuthUser     Авторизация пользователя
     * @param  array  $_REQUEST    Оъект с входными данными
     * @return array  $response    Возвращаемые данные
     */

    /*
     * https://github.com/EdgestileLTD/SiteEdit6.0/wiki#authmodulephp
     *
     * checkSession или isAuth() - проверка авторизации пользователя, передача переменных не требуется
     * logout                    - разлогиниться
     * seUserName                - получить имя
     */

    private $response = array();

    public function Main($args = false)
    {
        parent::Main($args);
    }

    public function Handler()
    {
        $this->AuthUser();
        echo json_encode($this->response);
    }

    private function AuthUser()
    {
        if (isAuth() == false) {
            $login                       = trim($_REQUEST['email']);
            $password                    = trim($_REQUEST['password']);

            $auth                        = new auth();
            $user                        = $auth->login($login, $password);
            $this->response['status']    = $user['status'];
            $this->response['errorcode'] = $user['errorCode']; // расшифровка ошибки в массиве $user
        }
    }

}
```