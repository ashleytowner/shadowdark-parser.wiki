Here's a set of different templates for common use-cases

## Markdown

### Monster

```hbs
# {{{name}}}
{{#if description}}
*{{{description}}}*{{/if}}

**AC** {{ac}}{{#if armor}} ({{{armor}}}){{/if}}, **HP** {{hp}}, **ATK** {{#each attacks}}{{#each this}}{{#if quantity}}{{quantity}} {{/if}}{{{name}}}{{#if range}} ({{range}}){{/if}} {{bonus}}{{#if damage}} ({{{damage}}}){{/if}}{{#unless @last}} and {{/unless}}{{/each}}{{#unless @last}} or {{/unless}}{{/each}}, **MV** {{movementDistance}}{{#if movementType}} ({{{movementType}}}){{/if}}, **S** {{signedNumber strength}}, **D** {{signedNumber dexterity}}, **C** {{signedNumber constitution}}, **I** {{signedNumber intelligence}}, **W** {{signedNumber wisdom}}, **Ch** {{signedNumber charisma}}, **AL** {{firstChar alignment}}, **LV** {{level}}

{{#each traits}}
**{{{name}}}.** {{{description}}}

{{/each}}
```

### Spell
```hbs
# {{{name}}}

*Tier {{tier}}{{#each classes}}, {{{this}}}{{/each}}*

**Duration:** {{duration}}
**Range:** {{range}}

{{{description}}}
```

### Magic Item
```hbs
# {{{name}}}

{{#if description}}*{{{description}}}*{{/if}}

{{#each traits}}
**{{{name}}}.** {{{description}}}
{{/each}}
```

## HTML

### Monster
```hbs
<h1 id="name">{{{name}}}</h1>
<p>{{#if description}} <em>{{{description}}}</em>{{/if}}</p>
<p><strong>AC</strong> {{ac}}{{#if armor}} ({{{armor}}}){{/if}}, <strong>HP</strong> {{hp}}, <strong>ATK</strong> {{#each attacks}}{{#each this}}{{#if quantity}}{{quantity}} {{/if}}{{{name}}}{{#if range}} ({{range}}){{/if}} {{bonus}}{{#if damage}} ({{{damage}}}){{/if}}{{#unless <span class="citation" data-cites="last">@last</span>}} and {{/unless}}{{/each}}{{#unless <span class="citation" data-cites="last">@last</span>}} or {{/unless}}{{/each}}, <strong>MV</strong> {{movementDistance}}{{#if movementType}} ({{{movementType}}}){{/if}}, <strong>S</strong> {{signedNumber strength}}, <strong>D</strong> {{signedNumber dexterity}}, <strong>C</strong> {{signedNumber constitution}}, <strong>I</strong> {{signedNumber intelligence}}, <strong>W</strong> {{signedNumber wisdom}}, <strong>Ch</strong> {{signedNumber charisma}}, <strong>AL</strong> {{firstChar alignment}}, <strong>LV</strong> {{level}}</p>
<p>{{#each traits}} <strong>{{{name}}}.</strong> {{{description}}}</p>
<p>{{/each}}</p>
```

### Spell

```hbs
<h1 id="name">{{{name}}}</h1>
<p><em>Tier {{tier}}{{#each classes}}, {{{this}}}{{/each}}</em></p>
<p><strong>Duration:</strong> {{duration}} <strong>Range:</strong> {{range}}</p>
<p>{{{description}}}</p>
```

### Magic Item
```hbs
<h1 id="name">{{{name}}}</h1>
<p>{{#if description}}<em>{{{description}}}</em>{{/if}}</p>
<p>{{#each traits}} <strong>{{{name}}}.</strong> {{{description}}} {{/each}}</p>
```
