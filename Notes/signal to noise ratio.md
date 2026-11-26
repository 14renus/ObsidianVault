signal-to-noise


in s2s: low signal-to-noise means most of the day-to-day or week-to-week variation you are trying to predict behaves like unpredictable internal chaos ("noise"), while the genuinely predictable part ("signal") is small and easily drowned out.


**Watch out for overfitting / chasing noise:** When SNR is low, a flexible model (especially a generative one) can easily fit spurious correlations in finite training data and invent fake "signal" that looks good in-sample or on cherry-picked cases but fails out-of-sample.