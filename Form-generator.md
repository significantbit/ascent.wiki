## Form generator
Ascent have a custom built form generator to automatically generate a form with all its attributes. To customize it use the following methods below

### Exclude fields
These fields are automaticly excluded from being generated
```
id, created_at, updated_at
```
To exclude fields from being automatically generated define the `excluded_fields` method in your model class.
Example:
```ruby
def excluded_fields
 ['column_name1', :column_name2]
end
```