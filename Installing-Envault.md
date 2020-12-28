The Envault server is built on [the Laravel PHP framework](https://laravel.com). This makes installation very simple. It requires a minimum PHP version of 7.4 and [Composer](https://getcomposer.org) installed.

1) Clone this repository onto your server.
2) Copy .env.example to .env. Generate a new `APP_KEY` using `php artisan key:generate`. Make sure that your `APP_URL` matches the address of your Envault server.
3) Create a new database. For more details on the databases supported, please refer to [the Laravel documentation](https://laravel.com/docs/master/database#introduction). Fill out any connection details in your `.env` file, then run `php artisan migrate`.
4) Set up outgoing mail from your Envault server. For more details on the mail drivers supported, please refer to [the Laravel documentation](https://laravel.com/docs/master/mail#introduction). Fill out any connection details in your `.env` file.
5) Set up a scheduled task to run `php artisan schedule:run` every minute. For more details, please refer to [the Laravel documentation](https://laravel.com/docs/master/scheduling#introduction).
6) Create your first user account using the `php artisan make:user -o` command. It will be granted owner permissions.
7) Visit your Envault server URL and sign in.

You can find installation guides for specific platforms like [Laravel Forge](https://vimeo.com/414958726) and [Vapor](https://github.com/envault/envault/wiki/Installing-Envault-on-Laravel-Vapor).