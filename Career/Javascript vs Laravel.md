#javascript #laravel 

They are both scripting languages, meaning that they are interpreted instead of compiled. This means that they are translated into machine code via a third party instead of directly, which affects the runtime.

PHP and Javascript are "weakly typed" i.e. you do not need to assign it's data type.

PHP is a server-side scripting language - this means that it runs on the web server as opposed to a client machine. It is useful for delivering dynamic content, usually from a database. PHP is a backend language, as part of the LAMP stack (Linux, Apache, MySQL PHP)

Javascript is a client-side scripting language - which means that it runs on the user's computer/phone/tablet. javascript can manipulate the DOM. Javascript used to ran on the front-end til the advent of node.js was launched. As of today, javascript is a full stack language.

# Case Sensitivity
PHP is partially case-sensitive. It is sensitive with variables but not with functions.
Javascript is completely case-sensitive

# Arrays
In PHP, arrays are associative arrays/ordered maps. The items within the array have related `key => value` pairs. Javascript can only have arrays with numbered indexes.

# Threading
PHP is multithreaded. Javascript is single threaded, can only handle one command at a time. 

In general, JS executes faster than PHP on the same hardware. However since JS is client-sided, if the client machine is old and sluggish, it would have an effect on the execution time.