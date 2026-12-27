# Methods and scope

## Interactive simulator

The simulator illustrates a hypothetical network process and a delayed-peak recurrence. The network links and weights are user-configurable assumptions, not estimates from the historical event study. Financial responses are encoded according to the simulator's sign convention. Random shocks are synthetic.

The manuscript recurrence shown in the simulator is:

\[
x_0=A,\qquad x_{h+1}=\lambda x_h+B\rho^h,
\qquad A,B\geq 0,\quad 0<\lambda,\rho<1.
\]

The simulator's network experiment and the recurrence illustration are separate views. Neither should be interpreted as a causal estimate of market transmission.

## Empirical study

The manuscript's empirical analysis uses historical market series and selected event windows. It distinguishes signed joint-downside co-occurrence, matched controls, delayed-peak classifications, benchmark sensitivities, pseudo-event reference cohorts, volatility standardization, Bayesian-network summaries, and a separate two-session forecast.

The 19 December 2026 archive in `supplementary/legacy-model-comparison/` is an earlier analysis package. It covers a two-state recurrence model comparison over nine events and several sensitivity specifications. It does not contain all assets described in the later manuscript.

## Reproducibility status

The current repository does not yet claim complete reproduction of the later manuscript. The missing final-version empirical code and outputs must be added and checked before making that claim. In particular, the complete accepted pseudo-event cohort records and controls, shared-date and volatility-adjusted event outputs, Bayesian-network model-class calculations, and Appendix F forecast input/code/output bundle need explicit verification.
