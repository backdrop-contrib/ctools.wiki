Remove all instances of:

`ctools_include('export');`


Replace:

`$configs = ctools_export_crud_load_all('metatag_config');`

with:
```
$names = config_get_names_with_prefix('metatag.instance');
$configs = config_load_multiple($names);
```

Replace:

`ctools_export_load_object('field_validation_rule', 'conditions', array('entity_type' => $entity_type, 'bundle' => $bundle, 'field_name' => $field_name));`

With:

`$config = config_get('field_validation.rule.' . $entity_type . '.' . $bundle . '.' . $field_name);`