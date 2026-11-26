# Navier stokes equations on rotating sphere

traditional models rely on these primitive equations

### continuity equation

### momentum equation
p: density
change of velocity over time
convective term

p: inverse of pressure gradient 
- give force pushing things in one direction (from high to low)

body force term: 
- gravitational force, can be friction or electrostatic force

diffusion term
- if liquid is not homogenous, you have diffusion
- ie. in ocean, salinity, temperature can diffusion
- big part of ocean circulation is diffusion term

atmosphere has 2 boundary terms: 
- 1. limit of gravity where you have no atmosphere
- 2. surface

### state equation
pressurre * volume = density * constant * temp

# approximations
hydrostatic balance: change in pressure over height, depends mostly on gravity
- vertical accelerations are negligible
- but only valid for scales > 10km

shallow atmoshpere (<< radiues)

coriolis: neglect horizontal component of the force

geostrophic balance: 
- if coriolis = pressure gradient, we follow the contours of pressure 
- strongest winds are where two fronts (one with high and one with low pressure) meet
- holds away from equator and outside of boundary layers
	- term f is 2 * omega * sin of latitude --> so near equator, this approximation doesn't work
	- near surface, friction can take over and can break these rules

thermal wind: things that are happening at the boudnaries between cells
- if combine geostrophy with hydrostatic balance
- forces wind to change height
- change in direction of wind movement depending on the coriolis term

weather vs climate
 - climate = full distribution of weather over time
 - weather is one instantiation
# resolved & parameterized

typical resolution: 50-100km

ML models can learn things that resolved: large scale processes

what is not being learned: things that are parameterized (ie. convection, turbulence, ...)
- each gcm model family has  different paramaterizations, and grids

paramaterization: map grid state to subgrid tendancy
- ML good at this - very apt at learning non linear relationships from one state to the other

# the scale-setter: rossby radius of deformation

scale depends on coriolis parameter
- the bigger the parameter, the smaller the resolution where this phenomenon happens

rossby wave: permanent wave, because of the Earth's rotation and shape - directed by Coriolis effect
- what is rare is for it go far into another cell and then get separated

in atmosphere, only need low res to resolve: (10 deg)

in ocean, need much smaller resolution
- --> eddies are not well resolved, 
- mixing layer: waves that make ocean homogeneous 50cm-100/200m (depending on location around the world)
- eddies are important for understanding mixing layer

can use this term as contraint/regularization in ML

# general circulation
big scale circulations --> define : precip, temp, wind --> define regional climate

1. hadley cell at the equator: gets heated at equator, go up, cool, go back down

2. mid latitude cell: 
- eddies (rossby waves)

3. ocean overturning

ML challenge: how to learn it consistently , have we overfit


# ocean overturning circulation
- temperature changes ability to retain salt
- dense water is cold and salty: 
- cold water fom poles, cools hot water, drops salt, salt goes to lower layer, makes denser,  water starts to sink
- upwelling: motion pulls water up
	- nutrient rich water pulled up --> biodiversity

AMOC
- atlantic meridial ocean circulation
- transports huge amounts of heat which heats europe more than canada

emulating different modes of variability is hard: ocean much slower than atmosphere

# equilibrium
- chaotic systems can be at equilibrium or not
- attractors : close to these, unstable because moves towards to the other attractor
- some feedback systems can go into specific equilibrium, hard to get out
- in the past earth was frozen (most sunlight reflected), needed volcanic activity to pull out of this state 
- now, no ice, catastropic albedo
	- we are in unstable equilibrium: doesn't take us a lot to move 

amoc collapse: 
- circulation can be on (active) and off = bistable
- if it stops, europe will loose 5-10 deg in winter
- more heat incursions in the summer
- why
	- freshwater coming from greenland that is melting
	- low density water won't sink --> blocking water coming
- tipping point uncertainty: expect collapse between 1.4 and 8 deg C 
	- we are already close to 1.4 (compared to preindustrial revolution)