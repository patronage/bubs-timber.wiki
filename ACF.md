We use [Advanced Custom Fields](https://www.advancedcustomfields.com/resources/) pretty heavily to provide custom UX for content editors. 

## Version Control 

ACF has a [JSON sync](https://www.advancedcustomfields.com/resources/synchronized-json/) functionality that we use to allow us to keep track of changes in version control. The way it works is it looks at in your database for `acf-field-group` post type entries in the `wp_posts` table, and then compares the modified timestamp to the value in the matching JSON file.

### Production

Our recommended workflow is to have the JSON files be the source of truth in production. To ensure this you need to maske sure no one ever edits in production using the ACF interface. This means zero production DB entries, and therefore JSON always wins out.

Should you inadvertently run sync in production, it's easy enough to use SQL to reset:

``` sql
DELETE FROM `wp_posts` WHERE `post_type` = 'acf-field-group' OR `post_type` = 'acf-field';
```

### Development

Locally, you'll frequently be pulling the DB down from production, so you'll have the same zero DB entries, and be unable to edit fields. In order to make things editable via the ACF editor, you need to sync the field group via the `Sync available` tab. After syncing, make your changes, then commit the resulting changes. Once deployed, there is nothing to do to make those changes viewable in production. There is a select all option that allows you to sync everything.

If for some reason you need to nuke everything, and reset the full DB to match your JSON, there is this plugin:
 [acf-pro-sync](https://wordpress.org/plugins/acf-pro-sync/).

One thing to make sure is that you're `acf-json` folder is writeable locally. You can use this command, which we also make happen automatically as a part of running composer install: `chmod -R 755 wp-content/themes/nextgen/acf-json/*`.

## Using ACF

### Naming conventions for field groups

We've settled on a naming convention to prefix field names that helps on larger sites where you might have many ACF fields.

* `Clone: ` A child group that is a part of other fields, but never used on its own.
* `Flex: ` A child group that is a part of a parent flex content field.
* `Template: ` A group of fields specific to a specific template.
* `Post Type: ` A group of fields specific to a single post type.
* `Shared: ` A group of fields used across multiple post types or templates.

### Field names

Timber has reserved names like `{{ post.link }}`. You can't name your acf fields using `link` for example:
https://timber.github.io/docs/reference/timber-post/#definitions

So in general if we're working on something like a issue that has a link field, we'll prefix so that with `issue_link`, `issue_hero`, etc.

### Flex Content and reusable fields

One approach that clients love is to have little modules/widgets that they can use to create flexible layouts. E.g. full-width image, quote, gallery, etc. We create these modules so that they can be reused using __, and then have one Flex Template page template composed of a single [Flexible Content field type](https://www.advancedcustomfields.com/resources/flexible-content/) that allows for these components to be used and reused.

### Images should be setup to return "Post ID", not "Post Object"

Per: https://timber.github.io/docs/guides/acf-cookbook/

We usually follow this same pattern for relationships, but might want to revisit (CC)

### Misc. Tips

* Keep in mind how basic ACF is. It only effects the interface for editing key/value pairs for future entries. If you change a field name in ACF, it won't apply to past entries.
* Timber has some really helpful built-ins for using ACF: http://timber.github.io/timber/#acf-cookbook