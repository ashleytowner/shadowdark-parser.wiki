# Shadowdark Parser Library

A TypeScript/JavaScript library for parsing Shadowdark RPG content from plaintext into structured JSON data.

## Installation

```bash
npm install shadowdark-parser
```

## Quick Start

```typescript
import { parse } from 'shadowdark-parser';

const monsterText = `
STINGBAT
Darting, orange insect-bat with
four wings and needlelike beak.
AC 12, HP 4, ATK 1 beak +2 (1d4 +
blood drain), MV near (fly), S -2,
D +2, C +0, I -2, W +0, Ch -2, AL N,
LV 1
Blood Drain. Attach to bitten
target; auto-hit the next round.
DC 9 STR on turn to remove.
`;

const monster = parse(monsterText);
console.log(monster.name); // "STINGBAT"
console.log(monster.type); // "monster"
```

## Core Functions

### `parse(entity: string)`

Automatically identifies the type of entity and parses it accordingly.

**Parameters:**
- `entity` (string): The plaintext content to parse

**Returns:** One of `Monster`, `Spell`, `MagicItem`, or `Table`

**Example:**
```typescript
import { parse } from 'shadowdark-parser';

// Will automatically detect this is a spell
const spell = parse(`
INVISIBILITY
Tier 2, wizard
Duration: 10 rounds
Range: Close
A creature you touch becomes invisible.
`);
```

### `identify(entity: string)`

Identifies what type of entity the text represents without parsing it.

**Parameters:**
- `entity` (string): The plaintext content to identify

**Returns:** `"MONSTER" | "TABLE" | "SPELL" | "MAGICITEM" | undefined`

**Example:**
```typescript
import { identify } from 'shadowdark-parser';

const type = identify("AC 12, HP 4, ATK 1 sword +2 (1d6)...");
console.log(type); // "MONSTER"
```

### `bulkParse(entities: string, strategy: EntryIdentifierStrategy)`

Parses multiple entities from a single text block.

**Parameters:**
- `entities` (string): Text containing multiple entities
- `strategy` (EntryIdentifierStrategy): Function that determines where one entity ends and another begins

**Returns:** Array of parsed entities

**Example:**
```typescript
import { bulkParse, allCapsStrategy } from 'shadowdark-parser';

const multipleMonsters = `
SPIDER
AC 13, HP 9, ATK 1 bite +3 (1d4)...
STINGBAT  
AC 12, HP 4, ATK 1 beak +2 (1d4)...
`;

const monsters = bulkParse(multipleMonsters, allCapsStrategy);
```

## Specific Parsers

### `parseStatblock(statblockText: string): Monster`

Parses monster statblocks.

**Example:**
```typescript
import { parseStatblock } from 'shadowdark-parser';

const monster = parseStatblock(`
BASILISK
Massive, muscled lizards with six legs and gray, tough hide.
AC 14, HP 25, ATK 2 bite +4 (2d6 + petrify), MV near, 
S +3, D +1, C +3, I -3, W +1, Ch -3, AL N, LV 5
Petrify. Any creature that touches the basilisk or meets its
gaze, DC 15 CON or petrified.
`);
```

### `parseSpell(spellText: string): Spell`

Parses spell descriptions.

**Example:**
```typescript
import { parseSpell } from 'shadowdark-parser';

const spell = parseSpell(`
MAGIC MISSILE
Tier 1, wizard
Duration: Instant
Range: Far
You create three glowing darts of magical force.
`);
```

### `parseMagicItem(itemText: string): MagicItem`

Parses magic item descriptions.

**Example:**
```typescript
import { parseMagicItem } from 'shadowdark-parser';

const item = parseMagicItem(`
BOOTS OF HOVERING
Brown, sturdy boots polished to a sheen.
Benefit. You can walk on an insubstantial surface for 1 turn.
`);
```

### `parseRollTable(tableText: string, tableName?: string): Table`

Parses roll tables.

**Example:**
```typescript
import { parseRollTable } from 'shadowdark-parser';

const table = parseRollTable(`
01-02 First Event
03-04 Second Event  
05-06 Third Event
`, "Random Encounters");
```

## Handlebars Template Processing

The library includes built-in support for processing parsed data through Handlebars templates, making it easy to format output for various use cases.

### `getTemplateFromFile(filename: string)`

Loads and compiles a Handlebars template from a file.

**Parameters:**
- `filename` (string): Path to the template file

**Returns:** Compiled Handlebars template function

**Example:**
```typescript
import getTemplateFromFile from 'shadowdark-parser/handlebars';
import { parseStatblock } from 'shadowdark-parser';

const template = getTemplateFromFile('./monster.hbs');
const monster = parseStatblock(monsterText);
const formattedOutput = template(monster);
```

### Custom Helpers

#### `signedNumber`
Ensures numbers always display with a + or - sign.

```handlebars
Strength: {{signedNumber strength}}
<!-- Output: Strength: +3 or Strength: -2 -->
```

#### `firstChar`
Returns the first character of a string.

```handlebars
Alignment: {{firstChar alignment}}
<!-- Output: Alignment: N (for Neutral) -->
```

#### `eq`
Tests equality between two values.

```handlebars
{{#if (eq type "monster")}}
This is a monster!
{{/if}}
```

### Template Example

Here's an example template that formats a monster statblock:

```handlebars
# {{{name}}}
{{#if description}}*{{{description}}}*{{/if}}

**AC** {{ac}}{{#if armor}} ({{{armor}}}){{/if}}, **HP** {{hp}}, **ATK** {{#each attacks}}{{#each this}}{{#if quantity}}{{quantity}} {{/if}}{{{name}}}{{#if range}} ({{range}}){{/if}} {{bonus}}{{#if damage}} ({{{damage}}}){{/if}}{{#unless @last}} and {{/unless}}{{/each}}{{#unless @last}} or {{/unless}}{{/each}}, **MV** {{movementDistance}}{{#if movementType}} ({{{movementType}}}){{/if}}, **S** {{signedNumber strength}}, **D** {{signedNumber dexterity}}, **C** {{signedNumber constitution}}, **I** {{signedNumber intelligence}}, **W** {{signedNumber wisdom}}, **Ch** {{signedNumber charisma}}, **AL** {{firstChar alignment}}, **LV** {{level}}

{{#each traits}}
**{{{name}}}.** {{{description}}}

{{/each}}
```

This would output formatted markdown for a monster like:

```markdown
# STINGBAT
*Darting, orange insect-bat with four wings and needlelike beak.*

**AC** 12, **HP** 4, **ATK** 1 beak +2 (1d4 + blood drain), **MV** near (fly), **S** -2, **D** +2, **C** +0, **I** -2, **W** +0, **Ch** -2, **AL** N, **LV** 1

**Blood Drain.** Attach to bitten target; auto-hit the next round. DC 9 STR on turn to remove.
```

## Data Types

### Monster

```typescript
type Monster = {
  type: "monster";
  name: string;
  description: string;
  ac: number | string;
  armor?: string;
  hp: number | string;
  attacks: Attack[][];
  movementDistance: string;
  movementType?: string;
  strength: number;
  dexterity: number;
  constitution: number;
  intelligence: number;
  wisdom: number;
  charisma: number;
  alignment: Alignment;
  level: number | string;
  traits: Trait[];
};
```

### Attack

```typescript
type Attack = {
  type: "attack";
  quantity?: string;
  name: string;
  range?: string;
  bonus?: string;
  damage?: string;
};
```

### Spell

```typescript
type Spell = {
  type: "spell";
  name: string;
  tier: number;
  classes: {
    class: string;
    alignment: "Lawful" | "Neutral" | "Chaotic" | "*";
  }[];
  duration: string;
  range: string;
  description: string;
};
```

### MagicItem

```typescript
type MagicItem = {
  type: "magicItem";
  name: string;
  description: string;
  traits: Trait[];
};
```

### Table

```typescript
type Table = {
  type: "table";
  name: string;
  results: {
    type: "text";
    text: string;
    range: [number, number];
  }[];
};
```

### Trait

```typescript
type Trait = {
  type: "trait";
  name: string;
  description: string;
};
```

## Parsing Strategies

### `allCapsStrategy`

The built-in strategy for splitting bulk entries. It identifies new entries by looking for lines in all caps that follow lines that aren't in all caps.

**Example:**
```typescript
import { allCapsStrategy } from 'shadowdark-parser';

// This strategy would split at "SECOND MONSTER" because:
// - Previous line ends normally (not all caps)  
// - Current line is all caps
const text = `
FIRST MONSTER
Some description here.
SECOND MONSTER  
Another description.
`;
```

## Advanced Usage

### Custom Entry Identification Strategy

You can create custom strategies for splitting bulk entries:

```typescript
type EntryIdentifierStrategy = (
  prevLine: string | undefined,
  currentLine: string,
  nextLine: string | undefined,
) => boolean;

// Example: Split on lines starting with "***"
const customStrategy: EntryIdentifierStrategy = (prev, current, next) => {
  return current.startsWith("***");
};
```

### Error Handling

All parsing functions can throw errors if the input doesn't match the expected format:

```typescript
try {
  const monster = parseStatblock("Invalid statblock text");
} catch (error) {
  console.error("Failed to parse:", error.message);
}
```
