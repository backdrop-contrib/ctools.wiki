In a module, implement `hook_layout_access_info()` and add the plugin array definition.

In the hook, key your required contexts appropriately.

Copy a LayoutAccess class from another file.

* In the __contstruct function, copy in the 'default' property of the plugin array definition.
* Copy the contents of each individual ctools function into the matching methods.
* Find/replace $conf with `$this->settings`
* Find/replace $context with `$this->contexts`
* Find/replace the numeric context keys with the keys specified in the info hook
* There is no ->identifier method on contexts in Backdrop, so you'll need to
  replace this with the property itself. Something like `->data->uid`
