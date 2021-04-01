

```
hydAttributes::
  write_restart = true
  read_restart = false
  input_directory = HYD_INPUT
  output_directory = HYD_OUTPUT
::
```



```
medAttributes::
  DataInitialization = INIT_MODELS
::

hydAttributes::
  write_restart = false
  read_restart = true
  input_directory = HYD_INPUT
  output_directory = HYD_OUTPUT
::

lndAttributes::
  import_dependency = true
  output_directory = LND_OUTPUT
::
```

