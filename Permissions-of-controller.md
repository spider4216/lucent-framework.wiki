Sometimes you need to specify some permission to action in controller, for instance you need to forbid access to “Main” action for every unauthorized users or some particular roles. To do things like that there is “permission” method which you have to specify in controller. This method has to return array.

Example:

`public static function permission()`
`{`
    `return [`
        `['main', 'user'],`
    `];`
`}`

Where “main” is action name and user is role
You can specify some kind of flag instead username. For instance you should specify “-” to forbid access to “Main” action for all unauthorized users.

Example:

`public static function permission()`
`{`
    `return [`
        `['main', '-'],`
    `];`
`}`
