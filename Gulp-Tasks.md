#Gulp Tasks
Laravel provides elixir, a fluent js API that enables one to perform gulp tasks such as compiling less and sass to CSS, running tests automatically in `PHPUnit` and `phpspec`, compiling CoffeeScript, copying and minifying files.

###Getting Started

You need to have Node installed onto your computer before you can install Gulp.

If you do not have Node installed already, you can get it by downloading it via this link: http://nodejs.org.

After installation, `run node -v` on your terminal to verify that node is properly installed. Also, verify npm by `running npm -v`. After these have being verified, run `npm init` to initialize package.JSON file.

### Installing Gulp

To install gulp, simply run `npm install -g gulp`. To verify if gulp is installed, run `gulp -v`. 
Finally, run `npm install --save-dev gulp` to install gulp locally.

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

###Minify CSS files

Laravel elixir is strict on the CSS syntax. An error will be thrown when you try to merge and minify an errored CSS file.

To maintain best CSS practices, it is best to compile `CSS from SASS`. 

####working on a new stylesheet

1. If you are working on a new stylesheet, **DO NOT CREATE THE CSS file, in `public/css`**, Instead, create a SASS file in `resources\assets\sass`

2. Chain a new `sass` function in `gulpfile.js` and pass the name of the SASS file.

```javascript
mix.sass('main.scss')
   .sass('audioplayer.scss')
   .sass('mysassfile.scss');
``` 

3. Run `gulp` to compile

This will create a css file in `public/css` that matches the same name.

####working on an existing stylesheet

1. make the changes in the SASS file.
2. Run `gulp` to compile


When your are satisfied with the changes you have made, run `gulp --production` to minify the files.


You may also want to run `gulp watch` to reflect any changes made in the SASS or JS files as they happen.