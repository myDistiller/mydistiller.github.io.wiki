# myDistiller's extraction language

## Operators

| Operator   | Function                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| .          | The dot indicates strong sequence (followed by). The information item indicated before the dot must be located before the item indicated after the dot.                                                                                                                                                                                                                                                                                                                                                                  |
| ,          | Comma means weak sequence. The elements indicated must be located in the data. However, they may appear in any order (inclusive combination).                                                                                                                                                                                                                                                                                                                                                                            |
| ;          | The semicolon is used to indicate an exclusive combination. Just one of the elements ought to be located.                                                                                                                                                                                                                                                                                                                                                                                                                |
| :          | Labeling operator: The name after the colon is assigned to elements or a group of elements. Labeling serves the implicit introduction of (local) nested patterns.                                                                                                                                                                                                                                                                                                                                                        |
| ( ... )    | Parentheses serve to indicate a group of elements. Grouping only makes sense together with the labeling operator.                                                                                                                                                                                                                                                                                                                                                                                                        |
| ?          | The question mark indicates that an element can be optional, that is, the corresponding item can but must not be located in the data sources.                                                                                                                                                                                                                                                                                                                                                                            |
| "constant" | Expressions indicated between double quotation marks are treated as fixed terms or key words. An expression can be a simple word, a sequence of words or a phrase. Please be aware that any expression in quotes is treated as written. myDistiller just translates it into Regular Expressions, but **it does not treat key words as Regular Expressions**! That is, myDistiller escapes all regex characters between quotes. **Please be also aware** that myDistiller is case-insensitive when it comes to constants. |
| 'regex'    | Expressions indicated between simple quotation marks are treated as **Regular Expressions**. Please be careful when using groups please mark them as non-capturing groups (using `?:`)! myDistiller internally uses capturing groups and named capturing groups. Your groups may interfer with myDistiller's groups resulting in irritating results. For myDistiller, dots also include line breaks.                                                                                                                       |
| #          | Comment: any statement after the hash sign is ignored as instruction and thus treated as comment.                                                                                                                                                                                                                                                                                                                                                                                                                        |

## Variables

Variable names can only contain uppercase letters, lowercase letters and numbers.
Variables starting with `!` are invisible, meaning that they don't show up in the output.
Invisible variables are often used in combination with the labeling operator.

``` myDistiller
test1 = "test"                # Will show up in output
!test2 = "test"               # Will not show up in output
test3 = "test".test2:test4    # Now test2 will show up as "test4", but only nested in test3
```

## Examples

``` myDistiller
!year = '\b\d{4}\b'
yearRange = year" - "year
!day = '\b\d{1,2}\b'
!month = "January","February","March","April","May","June","July","August","September","October","November","December"
date = day:day.month:month.year:year
dateRange = date" - "date
```

Pablo Picasso's work is often categorized into periods. These periods can be extracted by the following mydistiller statements. Consider using `\p{L}` and derivatives if you want to support other unicode characters instead of `[A-Za-z]` or `\w`.
``` myDistiller
!year = '\d{4}'
!yearRange = year:from"–"year:to
!noun = '(?:[A-Z][a-z-]+ *)+'
period = noun:name"("yearRange")"
```
Text extracted from wikipedia [https://en.wikipedia.org/wiki/Pablo_Picasso](https://en.wikipedia.org/wiki/Pablo_Picasso).
Text is available under the [Creative Commons Attribution-ShareAlike License](https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License); additional terms may apply
```
Picasso's work is often categorized into periods. While the names of many of his later periods are debated, the most commonly accepted periods in his work are the Blue Period (1901–1904), the Rose Period (1904–1906), the African-influenced Period (1907–1909), Analytic Cubism (1909–1912), and Synthetic Cubism (1912–1919), also referred to as the Crystal period. Much of Picasso's work of the late 1910s and early 1920s is in a neoclassical style, and his work in the mid-1920s often has characteristics of Surrealism. His later work often combines elements of his earlier styles.
```

# Migrating guide

## What changed

- No `Connector patterns`, `Basic named entities` and `Named entities`
- One single input field
- No `;;` in regular expressions

## Additions

`!` before variable names will make it "invisible"

``` myDistiller
test1 = "test"                # Will show up in output
!test2 = "test"               # Will not show up in output
test3 = "test".test2:test4    # Now test2 will show up as "test4", but only nested in test3
```

## Connector patterns

**Before**

``` myDistiller
numeric,numerics=\d+([-.\,]\d+)*
```

**After**

``` myDistiller
!numeric, !numerics = '\d+([-.\,]\d+)*'
```

## Basic named entities

**Before**

``` myDistiller
date,dates=\d{4}-\d{1,2}-\d{1,2};;\d{1,2}[/.]\d{1,2}[./]\d{4};;\d{4}-\d{1,2}
```

**After**

``` myDistiller
date, dates = '\d{4}-\d{1,2}-\d{1,2}';'\d{1,2}[/.]\d{1,2}[./]\d{4}';'\d{4}-\d{1,2}'
```

## Named entities

**Before**

``` myDistiller
lifetime,lifetimes="(".date:birthdate.date:death.")"
```

**After**

``` myDistiller
lifetime, lifetimes = "(".date:birthdate.date:death.")"
```
