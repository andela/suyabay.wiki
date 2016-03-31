#Gulp Tasks
Laravel provides elixir, a fluent js API that enables one to perform gulp tasks such as compiling less and sass to CSS, running tests automatically in `PHPUnit` and `phpspec`, compiling CoffeeScript, copying and minifying files.

###Minifying Javascript files

For a faster loading time, it is recommended that we remove the white spaces, block delimiters and new lines in js files during production.

When working on a new javascript dependent feature, create a new js file in `public/js`.

Once you are done, open `gulpfile.js` and add the file accordingly (**in alphabetical order**) to the scripts mix

```javascript
    /**
     * Merge all suyabay js files into scripts.js in public/js
     *
     * run gulp --production to minify
     */
    mix.scripts([
        'admin.js',
        'audio.min.js',
        'audioplayer.js',
        'comment.js',
        'commentupdate.js',
        'dashboard.js',
        'like.js',
        'loginAndSignup.js',
        'main.js',
        'NewPassword.js',
        'PasswordReset.js',
        'socialmediashare.js'
    ],'public/js/scripts.js', 'public/js');
```

Proceed to run `gulp --production` on your terminal.

Include the `scripts.js` file (**if not included**) on your layout

```html
<script src = "{!! load_asset('/js/scripts.js') !!}"></script>
```