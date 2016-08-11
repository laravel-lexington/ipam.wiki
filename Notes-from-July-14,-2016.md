Today, we reviewed git workflow and created a Laravel app. We added authentication, then began setting up the first database entity: subnets.

Pull requests

Git branch example
Git checkout example
OR
Git checkout -b example

Git stash
(make branch)
Git apply

Git commit -a -m “Example commit”

Get push --set-upstream origin example

[Compare & pull request] button in github

Composer create-project --prefer-dist laravel/laravel .
// installs laravel into current directory

In a directory with stuff already:
$ composer init
// follow prompts to set up basic composer.json file
$ composer require laravel/laravel

$ git checkout -- 
// pulls everything fresh

$ php artisan serve

Look at all those awesome artisan commands!

Created database.

Updated .env.

$ php artisan migrate

$ php artisan route:list

$ php artisan make:model Subnet -m

$ php artisan migrate

$ php artisan migrate:rollback

$ php artisan make:controller SubnetController --resource

Updated routes.php with resource for subnet

Created a development branch per http://nvie.com/posts/a-successful-git-branching-model/






