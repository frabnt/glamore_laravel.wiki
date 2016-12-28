#Glamore Project

GlamOre is a talent matching platform that offers real job opportunities to late career professionals through Corporate Social Responsibility and knowledge-based projects. 

#Used dev tools

* Laravel 5.2 (PHP framework)
* Bootstrap (Web Template)
* Backbone js (JS framework)
* AngularJS (JS framework)

#System Requirements

* Apache
* Mysql
* PHP >= 5.5.9
* Git [( Download from official site )](https://git-scm.com/)


#Setting up the environment

1) Install Laravel 5.2 Following the [official guide](https://laravel.com/docs/5.2)

2) Clone this git repo

3) Go to the local project folder

4) Create your own branch

5) Run 
```
$ composer install
```
6) Create the .env from .env.sample with proper db settings

7) Do the migration
```
$ php artisan migrate --seed
```
8) Generate the key
```
$ php artisan key:generate
```
9) Run application
```
$ php artisan serve
```

#Update dev branch (bring back the code)

## Push your local branch to the remote repo
```
$ git push -u origin your_branch_name
```
##Create Pull requests 

1) Create Pull requests from your_branch_name to dev branch

2) Wait our approving

3) Merge after approving
