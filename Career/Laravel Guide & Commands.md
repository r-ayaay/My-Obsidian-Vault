#laravel 
Related:
- [[Installing Existing Laravel Projects]]

# Creating a laravel Project
```
composer create-project laravel/laravel app-name
or
curl -s https://laravel.build/new-sail-application | bash
```

# Php artisan serve
```terminal
php artisan serve --host=hostname  --port=port#
```

# Making a model (together with migrations)
```terminal
php artisan make:model modelName -m
```

# Migrating a Database
```terminal
php artisan migrate 
```

```terminal
php artisan migrate:fresh
```


# Middleware
Middleware provide a convenient mechanism for inspecting and filtering HTTP requests entering your application. 

For example, Laravel includes a middleware that verifies the user of your application is authenticated. If the user is not authenticated, the middleware will redirect the user to your application's login screen. However, if the user is authenticated, the middleware will allow the request to proceed further into the application.

Additional middleware can be written to perform a variety of tasks besides authentication. For example, a logging middleware might log all incoming requests to your application. There are several middleware included in the Laravel framework, including middleware for authentication and CSRF protection. All of these middleware are located in the `app/Http/Middleware` directory.

## Making Middleware

To create a new middleware, use the `make:middleware` Artisan command:

```terminal
php artisan make:middleware CheckAge
```

This command will place a new `CheckAge` class within your `app/Http/Middleware` directory. In this middleware, we will only allow access to the route if the supplied `age` input matches a specified value. Otherwise, we will redirect the users back to the `home` URI:

```php
<?php 
namespace App\Http\Middleware; 

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response; 
class CheckAge{    

	public function handle(Request $request, Closure $next): Response{ 
		$age = 12 //get from the user
		if ($age <= 14){
			return redirect()->route('home-page');
		}        
		return $next($request);
	}
}
```

After defining the middleware, it is necessary to register it in the any middleware array found in the `Kernel.php`

You can then use the middleware within `web.php`:
```php
Route::get('/about', [AboutUsController:class, 'index'])
	->middleware('checkAge')->name('about-us');
	// or ->middle('checkAge::class')
```

### Passing Parameters
```php
Route::get('/about', [AboutUsController:class, 'index'])
	->middleware('checkAge:param')->name('about-us');
	// or ->middle('checkAge::class')
```



# Making a Controller
```terminal
php artisan make:controller nameController
```

## Create a Resource Controller

Resource controllers are used to create CRUD options for routes.

Let’s say, I have a model for Books, and now I want to create a controller that will perform its CRUD methods for the route in the controller. Laravel provides an easy way of doing this. Using a single command, I can create a resource controller and define a Model with it (another great feature of Laravel).

I will use the following command for creating a resource controller:
```terminal
php artisan make:controller BookController --resource
```


Once the command is executed, you will be asked to create the **Book** model since it does not exists at the moment. Type **yes** for now and hit **Enter**. Once it finishes, a `BookController`will be created along with the model binded in it. You will get the following actions in the `BookController`:

- `index()` → To view all Book lists
- `create()` → To load a view to create a new book
- `store(Request $request)` → To save the newly created book
- `show($id)` → To view a single book
- `edit($id)` → To load a view for editing
- `update(Request $request, $id)` → To update a single book
- `destroy($id)` → To delete a book

Model binding is important because it reduces the lines of code and streamlines the overall design of the application. Take the example of getting a book by its id. When not using model binding, I would require the following steps to find the book details through the id.

```php
Route::resource('book', 'BookController');
```

This single declaration will create several routes to handle **BooksController** requests. The resource route will handle the following actions:

Verb URI Action RouteName

|   |   |   |   |
|---|---|---|---|
|GET|/books|index|books.index|
|GET|/books/create|create|books.create|
|POST|/books|store|books.store|
|GET|/books/{book}|show|books.show|
|GET|/books/{book}/edit|edit|books.edit|
|PUT/PATCH|/books/{book}|update|books.update|
|DELETE|/books/{book}|destroy|books.destroy|



# Events & Listeners

```
php artisan make:event EventName
```
Afterwards an `EventName.php` file will be added in the app/events folder

```
php artisan make:listener ListenerName --event=EventName
```
Listener will be created in the `app\listeners` folder

All the code within the `handle()` will run once the event that it was listening to will be triggered

Even you want to call the event, there is no need to call for the http request, but instead you can dispatch the event by `\App\Events\EventName::dispatch()` in web.php or somewhere, if there are arguments, laravel will pass it to the constructor of the events

Add the event and listener to the `app\Provider\EventServiceProvider.php`

under the `$listen` property, add both the event and listener like:
```php
protected $listen = [
	Registered:class =>[
		SendEmailVerificationNotification::class,
	],
	EventName:class => [
		ListenerName::class,
		Listener2Name::class
	}
	
]
```

If the event to be dispatched is an Eloquent model, manual dispatching isnt necessary. Laravel has built-in configurations for that. By defining a dispatchesEvents properties inside the model class.

```

protected $dispatchesEvent = [
'created' => OrderPlaced::Class
]
```