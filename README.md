# Parks Module Development Setup

The setup recipe for the Drupal 12 Module Development course. Apply it in Exercise 0.1.1, on a fresh Drupal 12 site with the Standard profile. It builds the Parks & Recreation site the course runs on. Trainees who are continuing on their Site Building site don't need it.

| Recipe | Adds |
| --- | --- |
| `parks_content_model` | The Program and Facility content types, their vocabularies and the Image media type |
| `parks_demo_content` | 12 Programs and 3 Facilities |
| `parks_theme_setup` | Parks Theme as the default theme, its blocks, and UI Patterns |

It also makes sure the Node and Block modules are installed, because the RSVP List module that trainees build depends on both.

## Applying

From the project root, the directory that holds `composer.json`:

```
composer config repositories.parks_content_model '{"type": "vcs", "url": "https://github.com/imrodmartin/parks_content_model", "no-api": true}'
composer config repositories.parks_demo_content '{"type": "vcs", "url": "https://github.com/imrodmartin/parks_demo_content", "no-api": true}'
composer config repositories.parks_theme '{"type": "vcs", "url": "https://github.com/imrodmartin/parks_theme", "no-api": true}'
composer config repositories.parks_theme_setup '{"type": "vcs", "url": "https://github.com/imrodmartin/parks_theme_setup", "no-api": true}'
composer config repositories.parks_module_dev_setup '{"type": "vcs", "url": "https://github.com/imrodmartin/parks_module_dev_setup", "no-api": true}'
composer require imrodmartin/parks_module_dev_setup:^1.0
vendor/bin/dr cr
vendor/bin/dr recipe:apply ../recipes/parks_module_dev_setup
vendor/bin/dr cr
```

Recipe paths are relative to the webroot, not to the directory you're in, which is why the path starts with `../`.

`no-api` makes Composer download from GitHub directly instead of through GitHub's API, which allows only 60 anonymous requests an hour per network. A classroom on one connection runs out fast.

On DDEV, run `ddev ssh` first.

## Checking the result

Log in and go to **Manage > Content** (`/admin/content`). The list shows 15 items: 12 Programs and 3 Facilities. Open any Program, and the page is in Parks Theme.

Recipes can't be un-applied. To start over, reinstall the site.
