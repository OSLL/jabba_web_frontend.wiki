This is the documentation page about `/analysis`

## Repository
Link to repository to be analyzed. For example, https://github.com/mariadb-corporation/maxscale-jenkins-jobs

## Yaml root
[Yaml root](https://github.com/OSLL/jabba/wiki/Basic-usage#what-is-yaml-root) of your project

## Synonyms
[Synonyms](https://github.com/OSLL/jabba/wiki/Analysis#synonyms) for your call parameters. For example, `{same-node, node-parameters}`

## Analysis functions
You can choose any number of analysis functions to be ran

### Depends on
You can list all configs that [depend on given configs](https://github.com/OSLL/jabba/wiki/Analysis#what-depends-on-this-config). Requires you to specify list of configs.

### Unused configs
List all configs that are [never included](https://github.com/OSLL/jabba/wiki/Analysis#unused-configs) in your project. All job configs are considered used. No additional parameters required.

### Missing parameters
List what calls [don't have specified parameters](https://github.com/OSLL/jabba/wiki/Analysis#missing-call-parameters) or their synonyms. Requires you to specify list of 

### Cyclic dependencies
Check whether you have [cyclic dependencies](https://github.com/OSLL/jabba/wiki/Analysis#cyclic-dependencies) in your project. No additional parameters required.

## Update repository
If checked, delete the cache of your repository and download it from the given link again.
