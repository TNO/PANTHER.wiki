# **Initial pressure in the reservoir, seal, and base**

## **Hydrostatic pressure gradient (p_grad)**

Gradient used to set the initial hydrostatic pressure. See [Figure 1](https://github.com/TNO/PANTHER/assets/28303421/72beb3d4-24d4-41dd-8db0-e4b2da467550) <br />
p(z) = [p_grad](#hydrostatic-pressure-gradient-p-grad) * z + [p_offset](https://github.com/TNO/PANTHER/wiki/4-Initial-pressure/_edit#offset-of-hydrostatic-pressure-gradient-p_offset) <br />
Default value 10.5 MPa/km <br />

![image](https://github.com/TNO/PANTHER/assets/28303421/72beb3d4-24d4-41dd-8db0-e4b2da467550) <br />
_Figure 1 Hydrostatic pressure gradient specified by p_grad and p_offset_

## **Offset of hydrostatic pressure gradient (p_offset)**

Pressure offsetting the hydrostatic gradient. See [Figure 1](https://github.com/TNO/PANTHER/assets/28303421/5e156e7b-8328-4f9e-b6ff-97f6b0a91af7) <br />
Pressure offset can be positive or negative. <br />
Default value 0 MPa. <br />

## **Pressure gradient within the reservoir (p_grad_res)**

In some cases a hydrocarbon is present in the reservoir formation, e.g. oil or gas. A different pressure gradient can be prescribed within the reservoir interval, p_grad_res. At the base of the reservoir this will connect to the water pressure gradient. Within the reservoir, the water pressure is also computed, assuming a mobile water phase. Optionally, the water pressure can be assumed in the fault, rather than the gas pressure (REF). <br \>
At the moment, it is assumed the reservoir fluid occupies the entire reservoir height. In a future release, it will be possible to specify a reservoir fluid-water contact depth within the reservoir. <br \>

![image](https://github.com/TNO/PANTHER/assets/28303421/d8992436-6894-4621-9615-e2b8ab0e26ff) <br \>
_Figure 3 Pressure gradient for a different reservoir fluid density. Note that the water pressure gradient will also be present in the reservoir (dotted line)_








