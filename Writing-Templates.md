When using the cli, you can pass in the `-t, --template <templatefile>` parameter with a [Handlebars](https://handlebarsjs.com/) file to have the output in a format other than JSON.

When you are parsing just one entity (monster, spell, magic item, etc) the data passed into the template will be an object, but when you are doing bulk processing, an array will be passed in. 

Some example templates are listed in [Example Handlebars Templates](https://github.com/ashleytowner/shadowdark-parser/wiki/Example-Handlebars-Templates) 

## Custom Helpers

This tool implements a few custom helpers to make things a bit easier, here they are listed & explained:

### `eq`

Checks whether two values are equal, can be used like this:

```hbs
{{#if (eq type "monster")}}
<p>This is a monster statblock!</p>
{{/if}}
```

### signedNumber

This takes in any number, and returns it as a string with a positive/negative sign, so if you pass in `3`, it'll return `'+3'`, and if you pass in -2 it'll return `'-2'`

```hbs
<b>Strength:</b> {{signedNumber strength}}
```

### firstChar

This returns the first character of any string, e.g. `Lawful` => `L`

```hbs
<b>Alignment:</b> {{firstChar alignment}}
```

## Spell Classes

Spell `classes` are an array of objects with a `class` and `alignment` property. An `alignment` of `"*"` means the spell is available to that class regardless of alignment.

```hbs
Tier {{tier}}{{#each classes}}, {{class}}{{#unless (eq alignment "*")}} ({{firstChar alignment}}){{/unless}}{{/each}}
```

## Bulk Templates

Since bulk data is an array, the template needs to iterate through all of the items with an `{{#each this}}`, and since bulk data can have multiple types of data in the array, checking which type of entry you're dealing with can be helpful. Here's a skeleton of a bulk template, see the [Example Handlebars Templates](https://github.com/ashleytowner/shadowdark-parser/wiki/Example-Handlebars-Templates) page for more fleshed-out versions:

```hbs
{{#each this}}
	{{#if (eq type "monster") }}
	{{/if}}
	{{#if (eq type "spell") }}
	{{/if}}
	{{#if (eq type "magicItem") }}
{{/each}}
```
