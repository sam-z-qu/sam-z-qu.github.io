---
title: "Bayesian Statistics for ExSyn"
---

Linear mixed-effects (LME) models have become a standard stats tool in ExSyn, usually fit with frequentist methods (`lme4` in R), which can fail to converge with maximal random effects when data are limited. So random slopes or intercepts sometimes have to be trimmed -- false positive inflated. 

Fitting the same model with Bayesian methods (e.g. `brms` in R) often gets around this. Priors keep the random-effect estimates in a reasonable range so we can often keep the maximal RC even with limited data (ofc the 95% credible intervals might be wider). Still need to check convergence tho (R-hat, divergent transitions).

I say I'd prefer keeping maximal random effects. 
