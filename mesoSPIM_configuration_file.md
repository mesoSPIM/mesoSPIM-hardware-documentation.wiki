# Setting up the microscope configuration file

At startup, [mesoSPIM-control](https://github.com/mesoSPIM/mesoSPIM-control)
prompts users for a configuration file. The configuration file is a python
file in which most parameters are represented in the form of dictonaries.
Example config files can be found [here](https://github.com/mesoSPIM/mesoSPIM-control/tree/master/mesoSPIM/config). 
Start with demo file to make sure installation is successful and all libraries are installed.

## Step-by-step guide

### General configuration of National Instruments hardware

```python
'''
PXI6733 is responsible for the lasers
PXI6259 is responsible for the shutters, ETL waveforms and galvo waveforms
'''

acquisition_hardware = {'master_trigger_out_line' : 'PXI6259/port0/line1',
                        'camera_trigger_source' : '/PXI6259/PFI0',
                        'camera_trigger_out_line' : '/PXI6259/ctr0',
                        'galvo_etl_task_line' : 'PXI6259/ao0:3',
                        'galvo_etl_task_trigger_source' : '/PXI6259/PFI0',
                        'laser_task_line' :  'PXI6733/ao0:7',
'laser_task_trigger_source' : '/PXI6259/PFI0'}
```
Adapt this section according to your device configuration.

:warning: The device names (i.e. `PXI6259` and `PXI6733`) have to match your device designations in NI MAX. You can rename your DAQ devices in NI MAX to match the names in the config file.

:warning: The `master_trigger_out_line` needs to wired to `/PXI6259/PFI0` for the triggering of both camera and ETL/galvo waveforms.  At time of writing that means the master trigger out is assumed `PXI6259/port0/line1`.

### Joystick and laser config
```python
sidepanel = 'FarmSimulator' # Demo

laser = 'NI' # Demo
```

### Configuration of the laser enable & intensity outputs

```python
'''The laserdict contains the digital enable lines for the SOLE-6'''
laserdict = {'405 nm': 'PXI6733/port0/line2',
             '488 nm': 'PXI6733/port0/line3',
             '515 nm': 'PXI6733/port0/line4',
             '561 nm': 'PXI6733/port0/line5',
             '594 nm': 'PXI6733/port0/line6',
             '647 nm': 'PXI6733/port0/line7'}

'''
Assignment of the analog outputs of the Laser card to the channels
The Empty slots are placeholders.
'''
laser_designation = {'405 nm' : 0,
                     '488 nm' : 1,
                     '515 nm' : 2,
                     '561 nm' : 3,
                     '594 nm' : 4,
                     '647 nm' : 5,
                     'Empty 0' : 6,
                     'Empty 1' : 7
}
```
