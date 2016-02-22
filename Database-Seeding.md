**1. Create A PostgreSQL database**

```bash
$ psql -h localhost -U homestead

$ CREATE DATABASE suyabay;
```

**2. Run artisan migrations**
```bash
$ php artisan migrate
```

**3. Seed Database**
```bash
$ php artisan db:seed
```

**You can also add a new record from a factory using artisan tinker**

Open tinker

```bash
$ php artisan tinker
```
Create new record by referencing the relevant model class (User, Channel, Episode, Comment)

```bash
$ factory('Suyabay\User')->create();
```

To add 5 users, pass 5 as the second argument

```bash
$ factory('Suyabay\User', 5)->create();
```

To overwrite the faker data for specific columns, pass them as an array in the create method.

```bash
$ factory('Suyabay\User')->create(['username' => 'john']);
```
