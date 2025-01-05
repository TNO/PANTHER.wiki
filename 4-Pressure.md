# **Initial pore pressure in the reservoir, seal, and base and fault**

In PANTHER the initial pore pressure needs to be prescribed in the reservoir, seal, base, and in the fault. Overpressures can be accounted for, and to allow modeling of hydrocarbon reservoirs, it is possible to specify different pressure gradients within the reservoir. Note that these are relatively simple pressure scenario's, in reality the pressure gradient may be more complex depending on hydrocarbon column height, capillary pressure effects, water mobility, and fault and seal properties. On this page, first a description is given how pressure are prescribed in the rock formations, in a case where the formations are not offset. In the second section, a description is given on how these pressures are prescribed for an offset geometry, and how the pressures within the fault zone can be specified based on the formation pressures. 

## **Hydrostatic pressure gradient (Input parameter: P_grad)**
Default: 10.5 MPa/km <br />

Gradient used to set the initial hydrostatic pressure. See [Figure 1](https://github.com/TNO/PANTHER/assets/28303421/72beb3d4-24d4-41dd-8db0-e4b2da467550) <br />
P(y) = [P_grad](#hydrostatic-pressure-gradient-p-grad) * y + [p_offset](https://github.com/TNO/PANTHER/wiki/4-Initial-pressure/#offset-of-hydrostatic-pressure-gradient-p_offset) <br />


![image](https://github.com/TNO/PANTHER/assets/28303421/72beb3d4-24d4-41dd-8db0-e4b2da467550) <br />
_Figure 1 Hydrostatic pressure gradient specified by P_grad and P_offset_

## **Offset of hydrostatic pressure gradient (Input parameter: P_offset)**
Default: 0 MPa. <br />

Pressure offsetting the hydrostatic gradient. See [Figure 1](https://github.com/TNO/PANTHER/assets/28303421/5e156e7b-8328-4f9e-b6ff-97f6b0a91af7) <br />
Pressure offset can be positive or negative. <br />

## **Hydrostatic overpressure (Input parameter: P_over)**
Default: 0 MPa. <br />

Oftentimes, reservoirs and underlying formations are overpressured. Overpressure is defined as the excess pressure with respect to the hydrostatic gradient. A constant overpressure value can be assigned to the reservoir and base formation, which is added to the hydrostatic gradient, giving the water pressure gradient (blue line in Figure 2). <br />

![image](https://github.com/TNO/PANTHER/assets/28303421/22c447a5-3ad2-4131-8cd2-e49ef0a404dc) <br />
_Figure 2 Water pressure profile for hydrostatic gradient and an overpressure p_over_

## **Pressure gradient within the reservoir (Input parameter: P_grad_res)**
Default: 10.5 MPa/km <br />

In some cases a hydrocarbon is present in the reservoir formation, e.g. oil or gas. To account for the presence of a hydrocarbon, a different pressure gradient can be prescribed within the reservoir interval, P_grad_res. At the base of the reservoir this gradient will connect to the water pressure gradient. As the density of hydrocarbons is lower than that of water, this situation will lead to an additional overpressure at the top of the reservoir, the so-called buoyancy effect. Within the reservoir the water pressure is also computed, here assuming a mobile water phase. Optionally, the water pressure can be assumed in the fault, rather than the gas pressure (REF). <br />
At the moment, it is assumed the reservoir fluid occupies the entire reservoir height. In a future release, it will be possible to specify a reservoir fluid-water contact depth within the reservoir. <br />

![image](https://github.com/TNO/PANTHER/assets/28303421/19d7fdeb-c9ce-4e71-bf0a-82a2c214c35e) <br />
_Figure 3 Two examples of the pressure gradients (solid lines) for a different reservoir fluid density (green line). Left: pressure gradient for a hydrostatic gradient (blue) and different reservoir fluid gradient (green). Right: pressure gradient (solid line) for a water pressure gradient which is overpressure below the reservoir and different reservoir fluid gradient (green). Note that the water pressure gradient will also be present in the reservoir (dotted line)_

## **Water pressure gradient for offset reservoir compartments**

In case the reservoir compartments are offset, and a non-zero P_over is prescribed, there will be a mismatch between pressures on either side of the fault. It is assumed that the water pressure is the same in both compartments between the lowermost extent of either reservoir block. In the example shown in Figure 4, this means that the pressure at the top of the FW block will be higher than that in the adjacent seal of the HW block. 

![image](https://github.com/TNO/PANTHER/assets/28303421/a33035e7-412b-4097-ad3e-be7f75a88893) <br />
_Figure 4 Example of water pressure gradients in two offset reservoir compartments, for a non-zero overpressure. Solid blue line: water pressure gradient in the HW block. Dashed dark blue line: water pressure gradient in the FW block_

## **Water pressure gradient and reservoir pressure gradient for offset reservoir compartments (Run setting: P_res_mode)**
Default: 'same' (opt: 'different')

The reservoir fluid - water contacts are variable across the fault, as it is assumed that the reservoir fluid occupies to full reservoir formation. This can lead to different reservoir pressures on either side of the fault. With p_res_mode the reservoir fluid - water contact can be specified, where 'same' sets the base of both the HW and FW reservoir fluid columns to the lowermost reservoir position. This effectively means that the reservoir fluid pressure continues into the top part of the seal on one of the sides of the fault, see example in Figure 5. p_res_mode = 'different' places the base of the reservoir pressure column at the base of the FW and HW, which may be at different depths across the faults and hence leads to a different reservoir pressure on either side of the fault. <br />

![image](https://github.com/TNO/PANTHER/assets/28303421/c4e477cc-e475-4505-92f6-cbcda50db276) <br />
_Figure 5 Example of water pressure gradients in two offset reservoir compartments, for a non-zero overpressure and different reservoir pressure gradients. Solid blue line: water pressure gradient in the HW block. Dashed line: pressure gradient in the FW block. Dotted lines: water pressure gradient in the reservoir. Left: p_mode_res = 'same', right: p_mode_res = 'different'_

## **Fault pressure modes for initial pressure (Run setting: P0_fault_mode)**
Default: 'min' (opt: 'min', 'max', 'mean', 'FW', 'HW')

The pressure in the fault must also be specified. For variable pressures on either side of the fault, as is the case for offset reservoir compartments in combination with overpressure and/or different reservoir pressure gradients, this is non-trivial. Fault pressures may depend on fault zone lithology for example, with more clay-rich faults tending to have a higher capillary pressure and a higher water saturation, versus more sandy faults with larger grains having a lower capillary pressure, and can be largely gas-filled, in case gas is the reservoir fluid. Various pressure modes can be specified on how to set the fault pressure, depending on the water and reservoir pressures in the footwall and hanging wall. 
- min: take the minimum of the pressure gradients on either side of the fault
- max: take the maximum of the pressure gradients on either side of the fault
- mean: take the mean of the pressure gradients on either side of the fault
- FW: take the footwall pressure gradient
- HW: take the hanging wall gradient


# *Pressure in the reservoir compartments, seal, and base and fault during load steps*

Pressure changes in the footwall (FW) and hanging wall (HW) are prescribed via the run settings > load_table. If diffusion is active (run setting: diffusion_P = 1) pressure diffusion to the seal and base is included, assuming steady state vertical diffusion. The pressure within the fault can be set relative to the pressures in the FW and/or HW. 

Note that in case the width of the FW or HW is 0, P_grad_res in that compartment is set equal to P_grad, and the pressure changes are set to 0. 

## **Applying load steps (load_table)**
In the PantherInput object, there is a load_table. It contains the following columns:
- time_steps    [years] Time of the load step, with respect to t = 0
- P_steps       [MPa] Pressure change at time step
- P_factor_FW   [-] Factor with which P_steps is multiplied for setting the FW pressure
- P_factor_HW   [-] Factor with which P_steps is multiplied for setting the HW pressure
- P_factor_fault[-] Factor with which the fault pressure during load stepping is multiplied

The first row should always be t = 0 (load_table.time_step(1) = 0). If this is not the case, the row will be added. 

## **Activate calculation for poro-elastic stress changes (Run setting: load_case)**
Default: 'P' (opt: 'P','PT','T')
The load case can be used to specify that only poro-elastic stress changes are computed ('P'), only thermo-elastic stress changes ('T') or a combination of both 'PT')

## **Fault pressure modes during load stepping (Run setting: P_fault_mode)**
Default: 'min' (opt: 'min', 'max', 'mean', 'FW', 'HW')

As for the initial pressure, the pressure in the fault during load stepping is based on the pressure in the FW and HW compartments. Naturally, this is a simplified approach; for actual pressures reservoir simulations need to be performed. Through the run setting P_fault_mode the user can choose to adopt the minimum pressure observed on either side of the fault, the maximum, the mean, or that of the footwall or hanging wall. In addition, using the load_table column P_factor_fault, the pressure in the fault reduced or increased with respect to the fault pressure obtained from P_fault_mode. 

Below are some examples for different P0_fault_mode and P_fault_mode, for a 200 m thick reservoir, 50 m offset, P_over = 2 MPa, P_grad_res = 0.2 MPa/km

![Fig_LargethrowDiff1_p0mode_max_pmode_min_dp_-30_wFW_Inf_wHW_Inf](https://github.com/user-attachments/assets/715d8cc2-18a7-45e0-8d2d-91fd7cd51ffa)

width of the HW = 0
![Fig_LargethrowDiff1_p0mode_max_pmode_mean_dp_-30_wFW_Inf_wHW_0](https://github.com/user-attachments/assets/60b512f5-18b4-4a4b-b400-a2b3d8525271)

See also the script examples > example_pressure.m

  








