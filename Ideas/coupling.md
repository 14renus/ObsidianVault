## asynchronous coupling (dlesym)
stepping forward one component with constant values from other component

why?
- simplification since SST evolves slowly?
- how traditional models do this

pros
- computational efficiency --> 
- stability --> rapid error accumulation maybe

cons
- - **The 5-Day Lag Issue:** If SST is locked for 5 days, the atmosphere keeps pumping heat into a "cold" surface without receiving that immediate thermal counter-push.
- **The 5-Day Lag Issue:** The 6-hourly atmospheric emulator (ACE2) running on static SST cannot "see" the ocean cooling down under a storm. It will continue to extract thermal energy as if the ocean surface were an infinite, unchanging heat bath.

lose high-frequency air-sea feedback (like diurnal warming or storm-induced cooling).

