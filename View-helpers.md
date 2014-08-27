# View helpers

## String helpers

| Helper | Template | Output |
|--------|----------|--------|
| str_plural | `{{ str_plural "hook" }}` | `hooks` |
| str_singular | `{{ str_singular "hooks" }}` | `hook` |
| uppercase | `{{ uppercase "hook" }}` | `HOOK` |
| lowercase | `{{ lowercase "HOOK-Platform" }}` | `hook-platform` |
| camel_case | `{{ camel_case "hook_platform" }}` | `hookPlatform` |
| snake_case | `{{ snake_case "HookPlatform" }}` | `hook_platform` |

## URL helpers

### link_to

Generate a HTML link to the given URL.

```hbs
{{ link_to "about" "About page" class="featured" }}
```

## Form helpers

### input

Generate HTML input tag.

```hbs
{{ input "username" placeholder="Username" class="inline" }}
```

### select

Generate HTML select tag.

```hbs
{{ select "country" options=countries }}
```

### form

Generate HTML form tag.

```hbs
{{#form method="post"}}
  {{ input "username" }}
  {{ input "password" type="password" }}
{{/form}}
```

### form_for

Same as `form`. Plus generated field names will have a namespace. Example: `<input name="item[name]" />`

```hbs
{{#form_for "item"}}
  {{ input "name" }}
  {{ input type="submit" value="Create!" }}
{{/form}}
```

## Miscelaneous

### count

Count number of items in array.

```hbs
{{ count items }}
```

### paginate

Generate pagination links.

```hbs
{{#items}}
  <p>{{ name }}</p>
{{/items}}

{{ paginate items }}
```