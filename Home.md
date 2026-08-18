# String Processor

String Processor is a lightweight template processing library for replacing placeholders with dynamic values in text and template strings.
It is built to be simple, flexible, and type-safe, with a TypeScript implementation that supports custom placeholder formats and runtime switching between them.

## Why use it?

- Replace values in templates without complex formatting logic
- Support multiple placeholder styles
- Use TypeScript generics for safer data handling
- Reuse the same processor for multiple template runs
- Keep the library dependency-free

## Main features

- Type-safe placeholder and value handling
- Built-in data map management
- Regex-based template replacement
- Multiple wrapper formats such as:
  - {{value}}
  - %%value%%
  - ::value::
  - etc...

- Runtime placeholder switching with `switchPlaceholderWrapper()`
- Easy template reuse with `reInitData()`

## Installation

### TypeScript

```bash
npm i @prabhath2007/string-processor
```

## Quick example

```typescript
import { TemplateProcessor } from '@prabhath2007/string-processor';

const processor = new TemplateProcessor<string, string>(
  'Hello {{name}}, welcome to {{place}}!'
);

processor
  .putData('name', 'John')
  .putData('place', 'String Processor');

console.log(processor.getFormatedTemplate());
// Hello John, welcome to String Processor!
```

## Placeholder switching example

```typescript
import {
  TemplateDataMap,
  TemplateProcessor,
  PLACEHOLDERS,
  PLACEHOLDERS_VALUE
} from '@prabhath2007/string-processor';

const template = `--------------------
value 01 : {{value_1}} 
value 02 : {{value_2}} 
value 03 : {{value_3}}

value 04 : %%value04%%
value 05 : ::value05::
`
const data_map = new TemplateDataMap<string, number>();

data_map.put("value_1", 10);
data_map.put("value_2", 20);
data_map.put("value_3", 30);

const template_processor = new TemplateProcessor(
    template,
    PLACEHOLDERS_VALUE.DEFAULT,
    PLACEHOLDERS.COLON
);

template_processor.setTemplateData(data_map);

console.log(template_processor.getFormatedTemplate());

template_processor.putData("value05","Hallo world!");
console.log(template_processor.getFormatedTemplate());


template_processor.putData("value04",100);
template_processor.switchPlaceholderWrapper(PLACEHOLDERS.DEFAULT);
console.log(template_processor.getFormatedTemplate());

template_processor.switchPlaceholderWrapper(PLACEHOLDERS.PERCENT_SIGN);
console.log(template_processor.getFormatedTemplate());
```

Output 
```text
--------------------
value 01 : {{value_1}} 
value 02 : {{value_2}} 
value 03 : {{value_3}}

value 04 : %%value04%%
value 05 : ::value05::

--------------------
value 01 : {{value_1}} 
value 02 : {{value_2}} 
value 03 : {{value_3}}

value 04 : %%value04%%
value 05 : Hallo world!

--------------------
value 01 : 10 
value 02 : 20 
value 03 : 30

value 04 : %%value04%%
value 05 : ::value05::

--------------------
value 01 : {{value_1}} 
value 02 : {{value_2}} 
value 03 : {{value_3}}

value 04 : 100
value 05 : ::value05::
```

## Supported formats

The default placeholder wrapper is:

```typescript
{{placeholder}}
```

Other supported examples include:

```typescript
export enum PLACEHOLDERS {
  DEFAULT = `\\{\\{${PLACEHOLDERS_VALUE.DEFAULT}\\}\\}`, // {{placeholder}}

  PERCENT_SIGN = `\\%\\%${PLACEHOLDERS_VALUE.DEFAULT}\\%\\%`, // %%placeholder%%
  HASH_SIGN = `\\#\\#${PLACEHOLDERS_VALUE.DEFAULT}\\#\\#`, // ##placeholder##
  AMPERSAND_SIGN = `\\&\\&${PLACEHOLDERS_VALUE.DEFAULT}\\&\\&`, // &&placeholder&&
  AT_SIGN = `\\@\\@${PLACEHOLDERS_VALUE.DEFAULT}\\@\\@`, // @@placeholder@@
  QUESTION_MARK = `\\?\\?${PLACEHOLDERS_VALUE.DEFAULT}\\?\\?`, // ??placeholder??
  EXCLAMATION_MARK = `\\!\\!${PLACEHOLDERS_VALUE.DEFAULT}\\!\\!`, // !!placeholder!!
  SEMICOLON = `\\;\\;${PLACEHOLDERS_VALUE.DEFAULT}\\;\\;`, // ;;placeholder;;
  COLON = `\\:\\:${PLACEHOLDERS_VALUE.DEFAULT}\\:\\:`, // ::placeholder::
  ASTERISK = `\\*\\*${PLACEHOLDERS_VALUE.DEFAULT}\\*\\*` // **placeholder**
}
```
## Documentation

- Repository root: [README](https://github.com/Tprabath/String-Processor)
- TypeScript implementation: [TypeScript README](https://github.com/Tprabath/String-Processor/tree/main/TypeScript)

## License

See the project repository for the license details.