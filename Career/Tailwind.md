#laravel 

Related:
[[Laravel Guide & Commands]]
[[Laravel Sail Docker Guide]]
[[Installing Existing Laravel Projects]]
# Installation

```terminal
npm install
npm i tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm run dev
npm install -D @tailwindcss/forms
```

## Configuring template paths

Add the paths to all of your template files in your `tailwind.config.js` file.
```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./resources/**/*.blade.php",
    "./resources/**/*.js",
    "./resources/**/*.vue",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

## Add the Tailwind directives to your CSS

Add the `@tailwind` directives for each of Tailwind’s layers to your `./resources/css/app.css` file.

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Start your build process
Run your build process with `npm run dev`.
```terminal
npm run dev
```

## Add this bc idk
Within the < head > tag of the main layout
```html
@vite('resources/css/app.css')
```