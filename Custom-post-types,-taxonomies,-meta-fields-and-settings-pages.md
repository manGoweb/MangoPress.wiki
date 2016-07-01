# How to use custom post types

See the `theme/define` directory. That's where the magic happens.

There are four important sample files:

## post_types.neon

[WordPress Codex about post types](https://codex.wordpress.org/Post_Types)

Here you define custom post types for your website. You should get used to WordPress architecture, this is just a better way to define it.

It should be pretty straight-forward. The icon names get from [here](https://developer.wordpress.org/resource/dashicons/) without the `dashicons-` prefix.

## taxonomies.neon

[WordPress Codex about taxonomies](https://codex.wordpress.org/Taxonomies)

Here you define taxonomies (categories) for post types, terms are not necessary to define - they will be visible in the admin.

## settings.neon

You need [MB Settings Page](https://metabox.io/plugins/mb-settings-page/) plugin (paid).

You define the title, icon and identificator to use in `meta_fields.neon`

## meta_fields.neon

[WordPress Codex about custom fields](https://codex.wordpress.org/Custom_Fields)

[How to output meta fields in MangoPress](Template-filters)

You need the [MetaBox](https://metabox.io/) plugin (free).

Here you define the custom meta fields - inputs for custom properties for your post types, templates or settings pages. See the [MetaBox documentation](https://metabox.io/docs/), NEON structure just simplify manual calling of its functions.

There are some useful paid plugins, which manGoweb has bought. So see their documentation.

- Repeatable groups of inputs via [MB Group](https://metabox.io/plugins/meta-box-group/)
- Conditional logic to show/hide inputs on other inputs change [MB Conditional Logic](https://metabox.io/plugins/meta-box-conditional-logic/).