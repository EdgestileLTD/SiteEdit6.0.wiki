**[YouTube](https://www.youtube.com/watch?v=qyfUhWLor4w)**
[
![YouTube](https://img.youtube.com/vi/qyfUhWLor4w/maxresdefault.jpg)
](https://www.youtube.com/watch?v=qyfUhWLor4w)


# registration

## template

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```html
<html lang="en">
    {% include 'head.html' %} <!-- <head> -->

    <body>
        {% include 'indexheader.html' %} <!-- шапка -->

        <main role="main">
            <section class="jumbotron text-center">
                <div class="container">
                    {{ module('registration.main') }} <!-- регистрация -->
                </div>
            </section>
        </main>

        <footer class="text-muted">
            {% include 'indexfooter.html' %} <!-- подвал -->
        </footer>
        
        {% include 'scripts.html' %} <!-- <script> -->
    </body>
</html>
```

## html

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```html
<!-- всплывающее окно-->
<div
    class="modal fade"
    id="exampleModalCenterHead"
    tabindex="-1"
    role="dialog"
    aria-labelledby="exampleModalCenterTitle"
    aria-hidden="true"
>
    <div class="modal-dialog modal-dialog-centered" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 id="dataSent" class="modal-title"></h5> <!-- сообщение пользователю -->
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-dismiss="modal">Закрыть</button>
            </div>
        </div>
    </div>
</div>


<!-- форма регистрации -->
<form
    class="form"
    id="formRegistration"
    method="post"
    action="{{ handler }}"
>

    <div class="form-group">
        <label for="exampleInputName1">ФИО*</label>
        <input type="name" class="form-control" placeholder="" name="name" required>
    </div>

    <div class="form-group">
        <label for="exampleInputEmail1">Email*</label>
        <input type="email" class="form-control" placeholder="" name="email" required>

        <small id="emailHelp" class="form-text text-muted">Мы не передадим вашу электронную почту кому-либо еще.</small>
    </div>

    <div class="form-group">
        <label for="exampleInputPassword1">Пароль*</label>
        <input type="password" class="form-control" placeholder="Минимум 6 символов" name="password" required>
    </div>

    <div class="form-group">
        <label for="exampleInputPassword1">Подтвердите пароль*</label>
        <input type="password" class="form-control" placeholder="Минимум 6 символов*" name="confirmpass" required>
    </div>

    <button type="submit" class="btn btn-primary">Регистрация</button>

</form>
```

## js

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```javascript
/** Обработчик формы
 *
 * @param {str} form[0].action   адрес для вызова метода handler
 * @param {str} form.serialize() данные формы
 * @param {obj} formarray        данные формы в массиве
 * @param {obj} data             данные ответа контроллера
 */

$("#formRegistration").on('submit', function(e){

    e.preventDefault()
    var form = $(this)

    let formarray = {}
    form.serializeArray().forEach(function(element) {
        formarray[element.name] = element.value
    })

    if (formarray.password == formarray.confirmpass) {
        formarray = {}

        $.ajax({
            url: form[0].action,
            type:"post",
            dataType: 'json',
            data: form.serialize(),
            success:function(data){
                console.log(data)
                //$(".form-control").val("")
                if (data.errorcode == 1) {
                    $("#dataSent").html("Пользователь с таким Email уже зарегистрирован!")
                } else if (data.confirm) {
                    $("#dataSent").html("Смотрите указанный Email для завершения регистрации!")
                } else {
                    $("#dataSent").html("Регистрация прошла успешно!")
                }
                $('.modal').collapse()
                $("#exampleModalCenterHead").modal()
            }
        });

    } else {
        formarray = {}
        $("#dataSent").html("Введенные пароли не совпадают!")
        $('.modal').collapse()
        $("#exampleModalCenterHead").modal()
    }

});
```

## controller

**[template](#template), [html](#html), [js](#js), [controller](#controller)**

```php
<?php

class Registration_Controller extends Controller
{

    /**
     * @method        Handler      Обработка запросов
     * @method        WriteUser    Запись пользователя в базу
     * @method        SendingEmai  Отправка письма на почту
     * @param  array  $_REQUEST    Оъект с входными данными
     * @param  array  $data        Массив данных для отправик в БД (одна запись)
     * @param  bool   $confirm     Отправка письма для подтверждения почтового ящика (работает только отправка)
     * @param  string $triggername Имя триггера
     * @return array  $response    Возвращаемые данные
     */

     /** @method SendingEmail
      *
      * Инициализируем системный мудуль Trigger
      * Вызываем метод run, вызываем тригер по уникальному Коду $this->triggername и передаем параметры массива $this->data
      * Настройки -> Уведомления -> Шаблоны
      *   - Получатель: `[EMAIL]` - обращение к $this->data['email']
      *   - Остальное стандартно
      * Настройки -> Уведомления -> Триггеры
      *   - Вводим уникальый Код 'regconfirm' ($this->triggername), для использования в методе $trigger->run
      *   - Ставим галочку напротив нашего шаблона
      *   - Остальное стандартно
      */

    private $response = array();
    private $data = array();
    private $confirm = true;
    private $triggername = 'regconfirm';
    private $userid = NULL;
    private $usererrorcode = NULL;


    public function Main($args = false)
    {
        parent::Main($args);
    }


    public function Handler()
    {
        $this->WriteUser();
        $this->SendingEmail();

        $this->response['confirm'] = $this->confirm;
        $this->response['id'] = $this->userid;
        $this->response['errorcode'] = $this->usererrorcode;
        echo json_encode($this->response);
    }


    private function WriteUser()
    {
        $name = trim($_REQUEST['name']);
        $email = trim($_REQUEST['email']);
        $password = trim($_REQUEST['password']);

        $this->data = array(
            'username' => $email,
            'password' => $password,
            'personName' => $name,
            'email' => $email
        );

        $auth = new auth();
        $user = $auth->registration($this->data);
        $this->userid = $user['idUser'];
        $this->usererrorcode = $user['errorCode']; // расшифровка ошибки в массиве $user
    }

    private function SendingEmail() {
        if ($this->confirm == true) {
            $trigger = new Trigger();
            $message = $trigger->run($this->triggername, array('id_user'=> $this->userid));
        }
    }

}
```