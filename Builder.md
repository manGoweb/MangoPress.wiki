# Common builder core

- lives in: https://github.com/manGoweb/MangoPress/blob/master/theme/admin/builder.php
- adds settings page, but only if function `mango_deploy_getDataset` exists
- triggers deploy on a builder instance
- shows status
- provides `mango_expandPaths` fnc to simplify data structure (by `__` delimiter)
- requires https://github.com/manGoweb/builder running instance

## How-To

1. Implement a payload contruction in the `theme/functions.php` file:

```php
function mango_deploy_getDataset() {
	return [
		'templates' => [
			'src/templates/*.jade',
		],
		'data' => [
			'site' => mango_expandPaths(get_option('site_settings')),
		],
	];
}
```

2. Fill in configuration paremeters:builder options

```
parameters:
	builder:
		url:
		remote:
		revision:
		mango-cli:
		aws:
			bucket:
			key:
			secret:
			subfolder:
```

3. Test it and profit