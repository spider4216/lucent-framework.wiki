Sometimes you want to create breadcrumbs in views. CMF Lucent provide convenient way to do that. First of all you have to create public static method in your controller which name is “breadcrumbs”. It has to return array.

> Example:

> `public function breadcrumbs()`
> `{`
>     `return [`
>         `'main' => [`
>             `'title 1' => '/foo/bar’,`
>             `'title 2' => '-',`
>         `],`
>     `];`
> `}`

Where:

“main” is action method

“title 1” and “title 2” are your own titles for parts of breacrumbs

“/foo/bar” is url

type “-” if you don’t want to specify url for part of breadcrambs

To see the result use “%system_breadcrumbs%” token (for more information about tokens see todo link) in your view (for more information about view see todo link).