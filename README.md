# Akawaka Symfony recipes

Symfony Flex recipes for the Akawaka packages.

| Package | Recipe |
|---------|--------|
| [akawaka/sylius-security-plugin](https://github.com/akawaka/SyliusSecurityPlugin) | [1.0](akawaka/sylius-security-plugin/1.0) |

## Usage

Add this endpoint to your project, before requiring an Akawaka package:

```bash
composer config --json extra.symfony.endpoint '["https://api.github.com/repos/akawaka/symfony-recipes/contents/index.json?ref=flex/main","flex://defaults"]'
```

`flex://defaults` keeps the official Symfony recipes (main and contrib) enabled.

## Adding a recipe

Recipes follow the [symfony/recipes format](https://github.com/symfony/recipes#creating-recipes):
`<vendor>/<package>/<version>/manifest.json`, where `<version>` is the lowest package version the recipe applies to.

On every push to `main`, the `Update Flex endpoint` workflow regenerates the Flex endpoint (`index.json` and one JSON
file per recipe) on the `flex/main` branch.
