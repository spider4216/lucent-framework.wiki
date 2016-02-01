Nothing is easier than display your own view in controller (for more information about view see todo link). First of all you have to create folder in view directory whose name is totally equal name of controller where you are going to display view. For instance: if you are going to display your view in TestController, you have to create “test” directory in view folder:

`app/view/test/view_name.php`

Put some information in view which you have been creating a few minutes ago:

`<p>Hello World</p>`

After that you have to create instance of SysView in your controller and use “display” method to show particular view. Keep in mind, you must specify name of view as argument in display method

> Example:

> `public function actionMain()`
> `{`
>    `$view = new SysView();`
>    `$view->display('main');`
> `}`

But sometimes you need to pass some variables in view. SysView class give you perfect tool to do that.

> In controller:

> `public function actionMain()`
> `{`
>    `$view = new SysView();`
>    `$content = 'Hello world';`

>    `$view->title = $content;`
>    `$view->display('main');`
> `}`

> In view:

> `<?= $title; ?>`
