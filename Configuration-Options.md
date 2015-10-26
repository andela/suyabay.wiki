You first need to add a .env file to the root of your cloned copy of this project.

It should look like the one below:

    APP_ENV=local
    APP_DEBUG=true
    APP_KEY=someRandomKey

    DB_HOST=localhost
    DB_DATABASE=database
    DB_USERNAME=user
    DB_PASSWORD=******

    CACHE_DRIVER=file
    SESSION_DRIVER=file
    QUEUE_DRIVER=sync

    MAIL_DRIVER=smtp
    MAIL_HOST=mailhost
    MAIL_PORT=port
    MAIL_USERNAME=null
    MAIL_PASSWORD=null
    MAIL_ENCRYPTION=null `

###Database:

