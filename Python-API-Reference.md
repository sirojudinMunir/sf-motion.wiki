The sf-motion Python API provides a simple interface for configuring, controlling, and monitoring the FOC motor controller.
All motor commands are exposed as Python methods.

# Plotter API
sf-motion provides plotter channels that can be used to monitor motor variables.

## plotter_add_line('channel_name')
Add a variable to the plotter.
The `channel_name` parameter can be specified using a plotter channel name if supported by the Python API.

Example:
``` python
motor.plotter_add_line('iq')
```

## plotter_remove_line('channel_name')
Remove a variable from the plotter.

Example:
``` python
motor.plotter_remove_line("iq")
```

The available channel names are:
| Channel | Description |
|---|---|
| `ia` | Phase A current |
| `ib` | Phase B current |
| `ic` | Phase C current |
| `i_alpha` | Alpha-axis current |
| `i_beta` | Beta-axis current |
| `id` | d-axis current |
| `iq` | q-axis current |
| `va` | Phase A voltage |
| `vb` | Phase B voltage |
| `vc` | Phase C voltage |
| `v_alpha` | Alpha-axis voltage |
| `v_beta` | Beta-axis voltage |
| `vd` | d-axis voltage |
| `vq` | q-axis voltage |
| `e_rad` | Electrical angle |
| `actual_rpm` | Actual motor speed |
| `actual_angle` | Actual motor angle |
| `Is_ref` | Current reference |
| `rpm_ref` | Speed reference |
| `pos_ref` | Position reference |
| `m_angle_rad` | Mechanical angle |
| `m_angle_rad_comp` | Compensated mechanical angle |
| `v_bus` | DC bus voltage |


