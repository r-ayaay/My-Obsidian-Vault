#laravel 
Related: 
- [[Laravel Guide & Commands]] 
- [[Installing Existing Laravel Projects]]
# Installation
```terminal
composer require livewire/livewire
```

# Create Layout

```terminal
php artisan livewire:layout
```

# Create Component
```terminal
php artisan make:livewire ComponentName
```

# Two way Bind between an input value and a PHP property
```html
<input type="text" wire:model="phpVar">
```

