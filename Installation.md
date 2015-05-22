Installation
============
Begin by installing the package through Composer. Simply add the following to your `composer.json` **require** config array, and run `composer update`:

```
"caffeinated/seo": "~1.0@dev"
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file.

## Service Provider

```php
'Caffeinated\SEO\SEOServiceProvider'
```

## Facade

```php
'Meta' => 'Caffeinated\SEO\Facades\Metadata'
```

And that's it! With your coffee in reach, start building up your SEO!
