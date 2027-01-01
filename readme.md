# Themalizer

A small PHP framework for building custom WordPress themes. It wraps common theme tasks (settings pages, custom post types, taxonomies, sidebars, customizer sections, meta boxes, REST routes) in one `Themalizer` class, and includes a command-line tool that generates a starter theme.

**Status: not maintained.** Built in 2020 and changed from time to time until April 2024. It is kept here for reference. There are no automated tests and no releases.

## Before you use it

- It has known security weaknesses. Do not put it on a live site without your own security review and fixes.
- REST routes registered through it are public: the framework always allows access, so each callback must do its own permission check. It also registers public routes of its own; remove the ones you do not need.
- It reads a `.env` file from the theme's folder. Block web access to that file and to `vendor/` on your server, and do not keep secrets in `.env`.
- The libraries in `vendor/` date from 2022. Update them with Composer before relying on them. They are used by the command-line tool; the framework does not load them inside WordPress.

## Requirements

- WordPress
- PHP 7.4 or later for the framework
- PHP 8.1 or later for the command-line tool (required by the bundled libraries)

These come from reading the code and the Composer files. The steps below were not re-run for this README, and current WordPress and PHP versions have not been tested.

## Installation

From your theme's folder, add Themalizer as a submodule:

```bash
git submodule add https://github.com/estephanbe/Themalizer.git
```

Or clone it:

```bash
git clone https://github.com/estephanbe/Themalizer.git
```

The folder must be called `Themalizer`.

## Generate a starter theme

**Use this only in a new, empty theme.** It replaces files in the theme's folder without asking: `functions.php`, `index.php`, `style.css`, `.env`, `includes/custom_theme_functions.php`, `package.json`, `webpack.mix.js`, `assets/js/custom.js` and every template you select.

```bash
cd Themalizer
php themalizer init
```

The tool asks for the theme's name, prefix, author and the files you want, then writes them to the parent folder.

## Use it in an existing theme

1. Create a `.env` file in the theme's folder. Themalizer stops if the file or the `DEVELOPMENT` line is missing. For a live site leave the value empty (`DEVELOPMENT=`), because any text, even `false`, counts as true.

   ```
   DEVELOPMENT=true
   ```

2. Load and start the framework at the top of `functions.php`:

   ```php
   require_once 'Themalizer/autoload.php';

   Themalizer::init(
       array(
           'prefix'           => 'mytheme',
           'customizer_panel' => array(
               'title'       => 'My Theme',
               'description' => 'Theme options.',
           ),
       )
   );
   ```

   Starting it also turns off XML-RPC and the theme file editor in the dashboard, and loads `assets/main.js` from your theme, so create that file.

3. Register what the theme needs, for example a custom post type:

   ```php
   Themalizer::custom_post_type( 'Project', 'Projects', 'Portfolio projects' );
   ```

## Folders

| Folder | Contents |
|---|---|
| `Core/` | Start-up, constants and shared helpers |
| `Register/` | Post types, taxonomies, sidebars, settings pages, REST routes, theme header |
| `Luxury/` | Customizer, meta boxes, image sizes, sharing links, Mailchimp form |
| `Console/` | The command-line tool |
| `Helper/` | Sanitizing and checking helpers |
| `Custom/` | Older helpers, not loaded by the framework |
| `vendor/` | Third-party libraries, under their own licences |

## Licence

BSD 2-Clause, see [LICENSE](LICENSE). The libraries in `vendor/` keep their own licences.

## Author

Bisharah Estephan, [estephansoftware.com](https://estephansoftware.com)
