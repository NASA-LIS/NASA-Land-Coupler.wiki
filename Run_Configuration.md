#  NASA Land Coupler Runtime Configuration  #
### Components
```
lnd: yes|no
hyd: yes|no
med: yes|no
```

### PET lists

if not set, use all PETS

```
pets_lnd: BEGIN END
pets_hyd: BEGIN END
pets_med: BEGIN END
```

### global clock
```
time_step:  SECONDS
start_time: YYYY MM DD HH MM SS
stop_time:  YYYY MM DD HH MM SS
```

### run sequence
```
runSeq::
  @COUPLING_SECONDS

  @
::
```

### component attributes
```
driverAttributes::
  Verbosity = high
  Profiling = 0
::

connectorAttributes::
  Verbosity = 0
  Profiling = 0
::

medAttributes::
  Verbosity = 1
  Profiling = 0
  DataInitialization = INIT_DEFAULTS
  RemapLND = FLD_REMAP_BILINR
  RemapHYD = FLD_REMAP_BILINR
  MaskFrLND = FLD_MASK_NNE
  MaskToLND = FLD_MASK_NNE
  MaskFrHYD = FLD_MASK_NNE
  MaskToHYD = FLD_MASK_NNE
::

lndAttributes::
  Verbosity = 1
  Diagnostic = 0
  Profiling = 0
  realize_all_export = false
  config_file = lis.config
  nest_to_nest = false
  import_dependency = false
  output_directory = LND_OUTPUT
::

hydAttributes::
  Verbosity = 1
  Diagnostic = 0
  Profiling = 0
  realize_all_export = false
  config_file = hydro.namelist
  das_config_file = namelist.hrldas
  time_step = 0
  forcings_directory = NONE
  domain_id = 1
  nest_to_nest = false
  import_dependency = false
  write_restart = false
  read_restart = false
  input_directory = HYD_INPUT
  output_directory = HYD_OUTPUT
::
```

