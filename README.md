<p align="center">
    <img src="doc/logo-akawaka.png" style="width: 500px;">
</p>

<p align="center">
AKAWAKA is a software development company specializing in e-commerce platforms and custom web applications. 
We help businesses evolve or rebuild their platforms with a pragmatic approach: improving existing solutions or starting from scratch, notably with Sylius. 
Our team also handles data migration, SEO preservation, and business continuity. 
With strong expertise in PHP and Symfony, Akawaka builds web solutions tailored to our clients’ business needs.
</p>

# Akawaka Symfony recipes

Symfony Flex recipes for the Akawaka packages.

| Package | Recipe |
|---------|--------|
| [akawaka/sylius-security-plugin](https://github.com/akawaka/SyliusSecurityPlugin) | [1.0](akawaka/sylius-security-plugin/1.0) |
| [akawaka/sylius-cms-plugin](https://github.com/akawaka/SyliusCMSPlugin) | [1.0](akawaka/sylius-cms-plugin/1.0) |
| [akawaka/sylius-mega-menu-plugin](https://github.com/akawaka/SyliusMegaMenuPlugin) | [1.0](akawaka/sylius-mega-menu-plugin/1.0) |
| [akawaka/sylius-seo-plugin](https://github.com/akawaka/SyliusSEOPlugin) | [1.0](akawaka/sylius-seo-plugin/1.0) |
| [akawaka/sylius-open-search-plugin](https://github.com/akawaka/SyliusOpenSearchPlugin) | [1.0](akawaka/sylius-open-search-plugin/1.0) |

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
