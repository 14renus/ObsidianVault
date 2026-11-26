Session 2:  what moves energy around 
  

[#atmosphericsciences](https://zimbra.inria.fr/zimbra/mail#atmosphericsciences) [#course](https://zimbra.inria.fr/zimbra/mail#course)

# About absorption

- The most difficult part of Earth models ?
    
- Surface absorption: 168 Wm2 from the sun, 324 Wm2 from GH
    
- Amotspheric emission: 235 Wm2 from IR radiation, 107 Wm2 from albedo
    
- Emission: 390 Wm2 of radiation, 24 Wm2 sensible heat & 78 by evaporation / latent heat)
    
- Absorption == Emission == 492 W/m2
    
- Current imbalance due to GHG: 0.9W/m2, the equivalent of 4 Hiroshima bombs per second !
    
- Impact of GHG: H2O: $\epsilon$=0.5, $\text{CO}_2$=0.2,  $\text{O}_2$ and  $\text{O}_3$=8%, CO2 and N2O = 4% each
    
    - 1KG of CH4 = 80x the effect of CO2
    - 1KG of NO2 = 270x the effect !
    - **CO2 dominates because there's lots of it and it is processed faster by the atmo**
- The Earth mostly emits between 5 and 25 µm
    
- CO2 has its peek of absorptivity near 25µm !
    
- CH4 and N2O have their peeks at currently non-saturated bandwiths of the atmosphere's absorptivity spectrum, therefore a lot of margin due to these two gases
    
- e-folding time:
    
    - Time for a perturbation to decay to ~37% (1/e ) of its initial value
    - Example: for CH4, $\tau\approx 9 years
        - **CH4 reduction can therefore lead to rapid decay of GHE**
    - N2O and CO2: _Much longer_
        - N2O: 120 yrs
        - CO2: different mechanisms:
            - oceanic absorption (30-50 yrs, removes ~half)
            - Silicate weathering (100k-1M yrs, removes the last ~20%)
            - **20 to 25% of emitted CO2 is still in the atmo 10,000yrs after**
- Radiative forcing: log law
    
    - Double the CO2 lead to +3.7W/m2 no matter the current concentration
        - _Adding CO2 widens the absorption bandwith of CO2, as the peak is already saturated_
        - **The effect of adding CO2 is indeed reducing due to the log scale, but we compensate by adding it faster ....
    - For N2O and CH4: $\Delta$ F is proportional to $\sqrt{ concentration }$
        - Stronger effect cause absorption peak wavelength not saturated yet

# Air masses and water masses

- Air mass = large volume of her with about uniform temp and humidity, acquired from its source region
    
- **Doesn't mix with neighboring masses easily** -- they slide over or under each other
    
    - Due to difficulty of mixing at the boundary between the masses
- Temperature-salinity diagrams
    
    - Potencial Temperature (Y axis, degrees) vs Salinity (psu)
    - Fingerpring of a water mass
    - Gives clues on the mass' origin
- **Parcel model**: considers masses as parcels moving around
    
    - No heat / moisture exchanges (**adiabatic relationship**)
        
    - Alright approx cause horizontal motion is slower than vertical motion
        
    - Air rising and Lapse rates
        
        - Loses density --> Creates a vacuum --> Replaced by denser and cooler mass that gets sucked down
            
        - Dry adiabatic lapse rate (the simplification) \Gamma_d
            
            - Loses ~10°C per Km up, due to the first law of thermo applied to an ideal gas in a gravity field (for a dry parcel !)
            - If it actually cools faster: it will be warmer than the surrounding --> **Unstable atmo**
            - If it cools down slower: stable
            - **The relative speed of cooling down of air masses determines whether convection happens**
                - Unstable ==> Convection
        - The moist adiabatic lapse rate (in practice) \Gamma_m
            
            - At some point, the air masses actually hit the **dew point**
                - Condensation starts
                - Latent heat is released back into the parcel
                    - Slowing its cooling rate
            - Moist adiab lapse rate: 5 to 6 °K / km
            - Why flat cloud bottoms ?
                - 0 To 1Km of height: about dry adiabatic
                - Then layers of condensation
            - Clausius-Claperyon: Temp. dependence of pressure at a discontinuous phase transition within a single consistuent  
                * dP/dT = (P\Delta H)/ (RT²)
        - **The gap between dry and moist adiabatic lapse rates (9.8K/Km vs 5-6K/Km) is the energy source for thunderstorms etc
            
        - Between 6 and 7
            
        - From condensatio to rain:
            
            - Condens. creates too small droplets to fall (air rising pushes harder than graivity)
                - ~ 10µm
                - Rain after ~100µm
            - Two pathways:
                - Collision-coalescence: large droplets collide and merge (thunderstorms and tropics)
                - Bergeron - Findeisen process: ice crystals grow continuously from initial dust
                    - Most rain worldwide, smaller droplets than thunderstorms
            - Individual clouds **are not resolved by GCMs**
                - Rainfall is parameterized --> **Rain is one of the largest sources of inter-model disparity in CMIP**
        - Why convection limits GHE
            
            - **Convection provokes temperature changes much faster than radiative transfer**
            - Thus in the troposhpere, convection reigns
            - While in the stratosphere, radiative transfer dominates
            - Thus, important switch in the tropopause (12 to 17km)
        - The problem of convection in GMCs:
            
            - Conection cells are ~1 to 10km across
            - GCM grid cells are 50 to 100km --> you must parameterize convection
            - **Convective parameterizations are the #1 source of disagreement between GMCs**
                - "Families" of models \approx due to convection parameterization !
                - Controls cloud cover, tropical circulation, rain, ...
                - Get that wrong, get everything wrong 
                - _Learning sub-grid convection with ML ?_
                    - Helps but problems with stability