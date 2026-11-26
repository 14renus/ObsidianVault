
[#geosciences](https://zimbra.inria.fr/zimbra/mail#geosciences) [#course](https://zimbra.inria.fr/zimbra/mail#course)  
Energy balance

- ~ 340 W/m2 of solar energy on average
    
- Sun = 5000K blackbody, Earth=255K bb, outgoing IR energy : F = sigma * T^4
    
- Albedo: alpha = ~0.30 on earth
    
- But but but: with the given alpha and solar incoming energy, we get the 255K blackbody temperature of the earth. But ofc the Earth isn't -18°C at its surface on average (it's actually 288K, or 15°C)
    
- Simple One-layer greenhouse model:
    
    - Assumptions:
        - Atmo transparent to shortwave (solar)
        - Atmo absorbs fraction **eps** of longwave (IR)
        - **eps** represents the IR opacity of the atmosphere
        - Surface emissivity = 1
        - Absorptivity = emissivity
    - We reach the energy balance equations
    - We get Surface temp = 2 * Atmosphere temp
    - With this basic model and inputting the estimate **eps=0.78** we get Ts = 288K
        - For ref, with eps=0.8, we get 290K (~17°C) (corresponds to about twice the concentration of CO2).
        - WITH FEEDBACKS: 2xCO2 leads to +3K (~18°C) instead of +2K.
        
- Multi-layer model:
    
    - If we don't consider the thickness of the layers
        - T_s=(n + 1)^{1/4}*T_e (we just stack identical layers)
        - Idea: the earth has to be ever hotter to send enough heat through many layers (each layer acts as an insulation)
        - This is called **optical thickness**: the atmo's IR opacity.
    - But in practice: the layers interact (**convection**)
        - Below tropopause (~12km): convection dominates
            - ~ -6.5K/km towards the top
            - Moist adiabatic: no transition
        - Above: radiative equilibrium holds
        - In the stratosphere: T _increases_ with height
        - \implies You can't consider energy balance without considering dynamics.
- Albedo
    
    - Worst albedo: oceans (0.06) and dark soil (0.10). Forest=0.10-0.20 depend on dark or clear leaves, grassland=0.25
    - Thick coulds: 0.6-0.8, sea ice/fresh snow: 0.5 to 0.9
    - Daisyworld: a fictional planet with increasing solar luminosity and two species of daisies
        - White daisies: \alpha_{w}=0.75
        - Black daisies: \alpha_{b}=0.25
        - Bare ground: \alpha_{g}=0.5
        - 4 situations:
            - no daisies: temperature rises linearly with luminosity, no feedback
            - Black only: collapse when too hot
            - White only: collapse when too cold
            - Both: Self-regulation over a wide range of luminosities !
    - Daybreak board game checkout ?
- Circulation
    
    - Multiple latitude cells: 0-30° (Hadley cells), 30-65° (Ferrel Cells), Polar cells (north and south for each)
    - Inverse wind directions between Hadley and Ferrel cells
    - Wind diffculty crosses across cells