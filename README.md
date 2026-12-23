<a href="https://github.com/catalyst/moodle-mod_cms/actions">
<img src="https://github.com/catalyst/moodle-mod_cms/workflows/ci/badge.svg">
</a>

# Custom activity content types for Moodle

> **Installation:** Use Composer or a built plugin ZIP artifact. A Git checkout or GitHub source ZIP is not a
> ready-to-install package: it needs Composer dependencies and a generated `version.php`. See
> [Installation](#installation) for details.

An activity module for managing custom defined content types which are 'first class' concepts in Moodle. This is to enable course author to think in proper concepts that matter to them and not worry about the rendering of each content type which will be defined centrally.

## Branches ##
The following maps the plugin version to use depending on your Moodle version.

| Moodle version    | Branch            |
|-------------------| ------------------|
| Moodle 5.3 to 5.3 | MOODLE_503_STABLE |
| Moodle 4.1 to 5.2 | MOODLE_401_STABLE |
| Moodle 3.9 to 4.0 | MOODLE_39_STABLE  |

## Installation

Step 1: Install the activity module
-----------------------------------

Install either:

- The Composer release, using your Moodle project's Composer setup and the package
  `catalyst/moodle-mod_cms`. Configure a Composer repository that provides the built `composer-release`
  artifact; the package is not currently available from the default Packagist repository.
- The built `moodle-plugin.zip` artifact from a successful release workflow or a
  [GitHub release](https://github.com/catalyst/moodle-mod_cms/releases). Install the ZIP through Moodle
  or extract it into your Moodle installation's `mod/cms` directory. Do not use GitHub's automatically
  generated source ZIP: it does not include the built dependencies or `version.php`.

Direct Git checkouts are possible, but are not ready to install. They need Composer dependencies in
`vendor/` **and** a generated `version.php`; running `composer install` alone does not generate the latter.
To build a checkout, use the `composerfirst` branch of the
[Catalyst fork of moodle-plugin-ci](https://github.com/catalyst/moodle-plugin-ci/tree/composerfirst),
which provides `composer-build`, and run
`moodle-plugin-ci composer-build --vendor /path/to/mod/cms`. This modifies the checkout's
`composer.json` and generates `version.php`, `vendor/`, `composer.lock`, and `thirdpartylibs.xml`;
build a copy if you need to keep your Git working tree unchanged.

Then run the Moodle upgrade as normal. See the
[Moodle plugin installation documentation](https://docs.moodle.org/en/Installing_plugins).

Step 2: Create a new content type
-----------------------------------

Visit Admin > Plugins > CMS > Manage content types and create a new type. Each type has data
sources which can add which provide various data to your template, for example the
'Custom fields' data type will let you define custom fields which are editable in module
settings page and those fields will be availanle for use in your template. The 'Roles list'
source will provide a dynamic list of anyone who has a specified role in the course, eg
you could display a list of all the course teachers and tutors, and what role they have.

Once you have defined the data source then you configure a mustache template to display that data
on the course page. To see the raw data the `{{{debug}}}` mustache variable shows you the complete
copy of the templates input context. You can see a basic preview however it is likely easier
to go and create a new instance of your content type in a course. Turn on editing mode, add a
new activty, and you should see your new content type in the chooser.

## Data sources

Extra detail can be added to CMSs and CMS types via data sources. Within your plugin, add classes that derive from
<code>mod_cms\local\datasource\base</code>, and define a function in lib.php called
<code>&lt;component>_modcms_datasources()</code>, which returns an array of fully qualified class names for these
classes.

# Contributing and Support

Issues and pull requests using github are welcome and encouraged!

https://github.com/catalyst/moodle-mod_cms/issues

If you would like commercial support or would like to sponsor additional improvements to this plugin please contact us:

https://www.catalyst-au.net/contact-us

# Crafted by Catalyst IT
This plugin was developed by Catalyst IT Australia:

https://www.catalyst-au.net

<img alt="Catalyst IT" src="https://cdn.rawgit.com/CatalystIT-AU/moodle-auth_saml2/master/pix/catalyst-logo.svg" width="400">
