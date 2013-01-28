### Description

Return HTML select, with appropriate class, type, name, id and values.

### Usage

```
aq_field_select($field_id, $block_id, $options, $selected);
```

  
### Parameters

**$field_id**  
(string)(required) The field id e.g. 'categories'

**$block_id**  
(string)(required) The id of the block. You can get this from the $instance variable of the block.

**$options**  
(array)(required) Associative array of options

**$selected**  
(array)(required) The selected array of values saved by the block, extracted from $instance

  
### Return

Return HTML select string, with appropriate values selected

  
### Example

```
<?php 

$my_options = array (
   'one' => 'One',
   'two' => 'Two'
);

echo aq_field_select('categories', $block_id, $my_options, $categories);

 ?>
```

This will display a select input

  
### Notes

  
### Changelog

Since 1.0