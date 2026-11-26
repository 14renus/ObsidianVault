atmospheric & oceanic circulation

ocean is 10 x slower at a given resolution than atmosphere
- due to viscosity of ocean

rossby waves: incursions from one cell to another 
- airmass can be blocked and blocking locally 


[#geosciences](https://zimbra.inria.fr/zimbra/mail#geosciences) [#course](https://zimbra.inria.fr/zimbra/mail#course)

# The Coriolis force

- Smaller speed at higher latitudes
- So the ground moves slower at higher latitudes !
    - If you're a cannon ball moving upwards, the ground beneath moves progressively slower
        - But you **conserve** your initial eastward speed !
        - Therefore, you're moving progressively eastward from the point of view of the ground.
- On the contrary: Any air mass moving equatorward is deflected westward
- **Moving away from the equator: deviated eastward, moving towards the equator: deviated westward**
- Poleward-moving air in the upper Hadley cell deflect eastward (subtropical jet)
- Equator-moving suface air defletcs westward (trade winds)
- Without Coriolis, would be one giant thermally direct cell from equator to pole. (probably no atmosphere).
- Pasted image 20260604112455.png

# The equator-to-pole temp gradient

- Earth tilted at 17° on average + spherical shape
    - Incoming solar radiation per unit area is ~4x higher at equator than at the poles
    - **Without circulation: tropics would be ~40°C hotter and poles ~40°C colder**
    - The atmo and ocean transport ~5.5PW of energy towards the poles.
        - Atmo dominates in mid-latitudes, ocean dominates in the tropics
        - This is reason why mid-latitudes are habitable
        - For ref: Human consumption is 0.02PW  (before ai takes over at least)
- The Hadley cell: direct thermal circulation
    - Warm air rises in the eq (**Intertropical convergence zone, ITCZ**)
    - Flow poleward in the upper tropo, cools, sinks around 30°.  
        Only circulation that's thermally direct (warm air rises and cool air sinks)
    - Lots of clouds created at the dew point
    - Deflected westward in the tropo
    - At the surface, flow return westward (_trade winds_)
    - Creates at 30° a pressure belt that generates deserts (eg sahara)
    - The ITCZ migrates seasonally to follow the zenith, and **widens with climate change, pushing arid zones poleward (~0.5°/decade)**
- The Ferrel Cell
    - Thermally indirect: **driven mostly by eddies (storms)**
        - Driven by pressure differences + coriolis force
    - AIr moves equatorward at the surface, warm air moeves poleward above
        - But the work is done by baroclinic eddies
            - "Baroclinic" = difference of pressure
    - Boundary Hadley - Ferrel: subtropical jets
        - **The longest air displacements happens in the jets**
        - NOT smooths: meandering, which conditions what happens below !
            - Meanderings are called **Rossby waves**
- Rossby waves
    - Large-scale undulations of the jet stream (wavelengths ~4000-6000km), driven by variations of Coriolis with latitude
    - Appear almost stationary because they move eastwards much slowlier than the overall eastward movement (westerlies)
- Blocking, heat waves, predictability
    - Blocking pattern due to Rossby waves amplifying and stalling
    - Responsible for historical heat waves (eg 2003 in France)
    - Poorly predicted by NWP / AIWP
        - Non-linear wave-wave interactions
        - Rare in datasets
    - Still debated but plausible: arctic amplification reduces the equator-to-pole temp gradient
        - Weakens jets ==> Makes blocks more frequent
- Monsoon dynamics
    - Where the Hadley cell meets continents
    - **Monsoon = Seasonal migration of ITCZ, made extreme by land-ocean thermal contrast**
        - In summer, continents heat faster than oceans
            - ==> low pressure over land
            - ==> moist oceanic air is drawn inland
            - ==> massive rainfall
        - In winter, the opposite
        - **Because continental air is dryer, and that dryer air heats and cools down faster** (cf adiabatic dry lapse rate vs moist lapse rate in Session 2.)
        - Indian monsoon is the most dramatic
            - Tibetan plateau is very dry --> source of heat in summer
                - ==> Pulls moist air very well and cools it down fast with elevation
                - **In general: mountains rise air much faster, making it reach dew point faster and creating unstability**
        - For ML and GCMs: Monsoon is one of the hardest challeges: require right param of SST, land-surface heating, convection and large-scale circul .. all at the same time !
            - Small bias in any one them ==> big errors propagated
            - but only 2+ billion people leaving in monsoon-prone areas