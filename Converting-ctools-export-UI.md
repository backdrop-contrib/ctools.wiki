The Ctools export UI provided a list of [thingies provided by your module], where each one had an import / export / revert option. These options are already provided by config now, so if your module already provides the list of all its [thingies], you can simply leverage the config import / export / revert iotions. 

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

If, however, your module does not already provide a list of it's thingies, and you don't want to build that User Interface, you might consider using [Preset API](https://github.com/backdrop-contrib/preset) to help you build that list. 