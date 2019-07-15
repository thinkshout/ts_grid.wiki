## Base Theme Setup - **Brand New Theme**
### Once you've cloned the project's repository, follow these steps:

* `cd web/themes`
* `mkdir custom`
* `cd custom`
* `git clone git@github.com:thinkshout/ts_grid.git project_name` (replacing the "project_name" with your own theme directory name).
* `rm -rf web/themes/custom/project_name/.git` (this removes the `.git` file, thus severing the remote GitHub connection from the ts_grid repo so it can be tied to the project's remote GitHub connection).
* Run `./update_theme_name.sh project_name` to string replace all instances of 'ts_grid' with your project name.
* Carefully inspect each file, remove any unnecessary files or code, and edit items like descriptions and such. 
  * For example: regions are specified in the `ts_grid.info.yml` file. These regions will likely be different from project to project.

### Set your custom theme as the default theme:

* `drush uli` to login to your Drupal project.
* Go to the `/admin/appearance` path.
* Find your theme and click on "Set as default".
* Make sure to commit any configuration changes that may have taken place after setting the theme as default.
  * Namely the `config/core.extension.yml` and `config/system.theme.yml` files. 

## Base Theme Setup - **Adding to Existing Theme**

Copy and paste the following files into the project:
* `package.json` (Change name and description to match the project)
* `package-lock.json`
* `webpack.config.js`
* `postcss.config.js`
* `.prettierignore`

Add to the  /* autoprefixer grid: autoplace */ to the top of the style.scss file.

In the theme root add the following directory and files:
`dist\main.css`
`dist\main.min.js`

Run `npm run build` to see if the new theme applies. Note: You may need to remove `@import 'components/*;` from the `style.scss` file, and create a `global` directory for any free floating files in the `components` folder. `@import "components/*/*";` will work just fine. 

Remove the old theme from the project:
* Remove the following files:
  * `Gemfile`
  * `Gemfile.lock`
  * The old `style.css` file.
  * `Rakefile`

Change the file references in the `libraries.yml` file to point to the new theme's minified files:

```
css:
  theme:
      dist/main.css: { media: all, preprocess: false }
  js:
    dist/main.min.js: {}
```

Add `*/dist/*` to the list of ignored files in the `.circleci/config.yml` file.

Follow the setup instructions below.
Once `npm run start:dev` is run, go to your project's local url, make an obvious change in a sass file and watch the style change upon auto refresh.

Update the project README to account for the updated theme.

***



## Setup and use

- Run `npm install` to install dependencies.
- Run `npm run build` to run the production build.
- Run `npm run build:dev` to run the development build.
- Run `npm run start -- --proxy=http://drupal.localhost/` to start a
  development server, where `drupal.localhost` is the domain of your local site.
- Run `npm run start:dev` to run a development server using the development
  webpack mode. **Note: Do not commit changes from development mode! Commit changes from `npm run build` instead.**
- Run `npm run prettier` to fix styling errors in js/scss files. This is ran
  automatically if you commit files while inside the theme directory.