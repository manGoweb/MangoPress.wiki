# MangoPress

## MVC-ish

Best practices and the life-cycle of the requests. Coming soon...

## Templating

- Basics: [Latte templating](https://doc.nette.org/en/2.3/templating)
- [Macros](Template-macros)
- [Filters](Template-filters)

## MangoPress + mango-cli = :heart:

The tight cooperation with [mango-cli](https://github.com/mangoweb/mango-cli). Coming soon...

## Custom post_types

Declaration via NE-ON config files in `theme/define/post_types.neon`. More info coming soon...

## Custom taxonomies

Declaration via NE-ON config files in `theme/define/taxonomies.neon`. More info coming soon...

## Custom meta_fields

Declaration via NE-ON config files in `theme/define/meta_fields.neon`. Dependent on the [metabox.io plugin](http://metabox.io). More info coming soon...

## Forms

How to use Nette\Forms in MangoPress. Coming soon...

## Translation

Best practices on how to have multilingual website. Coming soon...

## Deployment

In DeployHQ we have prepared a MangoPress template. Beware to make writable the dirs `public/wp-core/wp-content` and maybe some other dirs.

- `php composer.phar install`
- `npm install mango-cli`
- `./node_modules/.bin/mango install`
- `./node_modules/.bin/mango build`
- `rm -rf ./temp/cache/*`
