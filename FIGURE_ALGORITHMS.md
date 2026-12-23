# Algorithms for the figures

Use the unrounded rows in [parameters.csv](parameters.csv). Time is in years. Unless specified otherwise take $Q=342$, $\alpha_0=0.30$, $S=Q(1-\alpha_0)=239.4$, $B_0=1.9$, $C=6.5$, $T_c=0.4$, $k=20$, $K=100$ and $\phi=10$. Use fourth-order Runge–Kutta, 12 steps per year for the historical integrations. Repeat with half the step to check the annual outputs. Use the observed states below only at initialization or at the specified comparison origins.

| Year | T (K) | G (Gt CO₂ equivalent per year) | W (reports per year) |
| --- | ---: | ---: | ---: |
| 1979 | 0.16561297 | 33.813142 | — |
| 2000 | 0.4030179 | 40.795378 | 342 |
| 2019 | 0.9648523 | 52.57134 | 353 |
| 2024 | 1.2469947 | 54.4334 | 393 |

## Equations and checks

$$H(T)=k^{-1}\log(1+\exp(k(T-T_c))),\quad D(W)=aW/(s+W^2),\quad R(T)=m_0+\lambda H(T).$$

$$C\dot T=S-(A_0+B_0T)(1-\gamma G),\quad \dot G=rG(1-G/K)-\mu H(T)G/(\phi+G),\quad \dot W=R(T)-D(W).$$

Use $u=\sqrt{s}$, $D_m=a/(2u)$, $\Theta(g)=[S/(1-\gamma g)-A_0]/B_0$. For $0<q\le D_m$ use $w_+(q)=(a+\sqrt{a^2-4sq^2})/(2q)$ and $w_-(q)=s/w_+(q)$. For a positive equilibrium solve $r(1-g/K)(\phi+g)=\mu H(\Theta(g))$ for $g$ in $(0,K]$. Always check the original residual and the sign of $1-\gamma g$.

### Figures 1–3. Records and formulation

1. Align the three World series by calendar year from 1979 to 2024. Plot the temperature anomaly after the stated shift and all-category counts against year. Regress counts on temperature with an intercept, colour observations by year and overlay the line. Plot annual G separately. For the joint panel scale each series by subtracting its minimum and dividing by its observed range. Check the temperature–count correlation of 0.832. Repeat only the association calculation over 2000–2024 for the five weather categories, giving 0.386.
2. Against absolute temperature plot the Stefan–Boltzmann flux, 55% of that flux and $200+2.5(T_a-283)$. Compare the positive part of $T_a-287.95$ with its softplus at k of 5 and 20 using the same zero. These are illustrations.
3. Draw the dependencies of the three equations. The emission proxy affects T through the outgoing flux. Temperature affects emission reduction and the input to W. Regulation acts on W alone.

### Figure 4. Temperature and emission observations, fitted solutions and residuals

1. Use the 1979 observed state. Estimate through 2019, excluding initialization from errors. Never add the occurrence error to the climate objective.
2. For the grid estimate, use each $\gamma$ from 0 to 0.0006 in increments of 0.000001. Hold G at each successive observed midpoint g. Advance T exactly by $\Theta(g)+(T-\Theta(g))\exp[-B_0(1-\gamma g)/C]$. The entire vector is affine in the intercept. Solve the one-dimensional least squares problem for the intercept and retain the minimum. For emissions regress annual differences on $g(1-g/K)$ and $-H(\bar T)g/(\phi+g)$ at observed interval means, with both coefficients non-negative.
3. For the direct fit, minimize the sum of the two mean square errors divided by their respective training variances, using free runs from 1979 and population standard deviations 0.24012957 and 6.47645643 through 2019. Use bounded damped Gauss–Newton from 24 starts including boundary points. Bounds for $(A_0,\gamma,r,\mu)$ are [235,245], [0,0.0006], [0,0.1], [0,10]. Screen with four steps per year and refine the best four with twelve. The direct objective is 0.208186.
4. Plot both continuous coupled solutions, observations and observed minus computed residuals. Start the dashed comparisons from observations in 2019 and run five years without updating. Compare with the 2019 levels held constant. For the direct fit check RMSEs of 0.14757 and 1.21264. Refit separately at 2009–2014 for overlapping five-year comparisons. Refit through 2024 only for retrospective experiments.
5. Separately initialize W in 2000. For conditional grid fits interpolate annual observed temperature linearly and use six steps per year. Use u in {400,500,700,1000,1500}, $\beta$ in {0.05,0.1,0.2,0.4,0.8,1.2,2}, U from 250 to 390 by 2 and $\lambda$ from 0 to 120 by 5. Put $s=u^2$, $a=\beta s$, $m_0=D(U)$. Compare all 62,125 choices with those satisfying $M=R(\max(T_{1979},T_{\rm end},\Theta(K)))<D_m$. In the staged fit use the directly fitted temperature trajectory, continuous ranges with the same endpoints and $\lambda H(T_{\max})\le c(D_m-m_0)$ at c of 0.99999 and 0.95. The 2019 occurrence estimates give zero temperature coefficient. With W reset in 2019 the five-year error is about 40.07 versus 34.58 for persistence.

### Figures 5–6. Sensitivity

Use the 2019 grid row and observed 2019 state. Order inputs as $\gamma,r,\mu,C,m_0,\lambda,a,s$. Use independent uniform ranges ±20% except [14,22] and [0,10] for the fifth and sixth entries. For each column independently permute the integers 0 to N−1, add independent uniform fractions and divide by N. Use a NumPy PCG64 generator with N=4096 and seed 388, then N=8192 and seed 389.

5. Integrate for 20 years, recording T, G, W and $D_m-R(T)$ annually. Rank each input and outcome separately. Regress each input rank and outcome rank separately on an intercept and the other seven input ranks. Correlate the residuals. Plot ten-year coefficients for G and W and the two annual sequences.
6. Plot the residual pairs at ten years in this order: r/G, γ/T, m₀/W, γ/W, C/T, a/W, s/W and γ/G. For the separate variance check use two independent uniform designs A and B with seed 217, 4096 and 16384 pairs, and six steps per year. Replace one column of A by B to give design J. For each outcome use the pooled sample variance V of outputs from A and B. First index is one minus the mean squared B–J output difference divided by 2V. Total index is the mean squared A–J difference divided by 2V.

### Figures 7–11. Illustrative parameter choices

7. Set $\Theta(0)$ to 0.10 then 0.50 by choosing $A_0=S-B_0\Theta(0)$. Use γ=0.00002, r=0.024, μ=0.01, m₀=16, λ=10, a=16000 and s=160000. For g=0 and the positive equilibrium, draw $T=\Theta(g)$ and the two roots at $q=R(T)$ wherever they exist.
8. For the Hopf example set $g_*=20$, $T^*=0.5$, $\gamma_H=0.0002$ and r=0.03. Compute $A_0=S/(1-\gamma_Hg_*)-B_0T^*$ and $\mu=r(1-g_*/K)(\phi+g_*)/H(T^*)$. Keep the occurrence parameters of Figure 7. At C=6.5 vary m₀ until the two roots merge at 18.9365. Return to m₀=16 and C=189.24. Continue the equilibrium in γ, evaluate the planar trace and determinant, and check the cubic coefficient in Appendix A. At each γ displace equilibrium T by +0.01 K with G and the lower W at equilibrium. Use a one-year time step for 30,000 years. Plot the W extrema over the last 1,000 years. Check again at half the step.
9. Vary g from 8 to 33. Invert H at $r(1-g/K)(\phi+g)/\mu$ to obtain $T_N$. Compute $\gamma(g)=[1-S/(A_0+B_0T_N)]/g$. With h the partial derivative of the G equation with respect to G at fixed T, solve zero trace by $C_H=B_0(1-\gamma g)/h$. Retain feasible positive determinant points. Show W at $1.05\gamma_H$ with C=189.24. Successive upward crossings of equilibrium T are about 211.6 years apart at the end.
10. For this same orbit, let f be the planar velocity and J the planar Jacobian. Use $\log(\Vert f(t)\Vert/\Vert f(0)\Vert)/t$, the average trace of J minus this quantity, and the time average of $-D'(W)$. Integrate by trapezoids and plot the last 1,200 years of the three state variables separately.
11. Plot the trajectory in three dimensions. Repeat with 2 added to the initial W alone. Compare the two curves with the same axes.

### Figure 12. Critical rates

1. Use the 2024 grid climate estimates and the U and R occurrence rows. Multiply r and K by (0.15,0.45) and (0.30,0.60) in turn. Start the climate trajectory from the observed 2024 state. For the full five-case table also include (1,1), (1.8,1.4), (2.5,1.9). For the percentiles apply the same 500 independent triples of factors uniform on [0.9,1.1] to γ, λ, a in each case, drawing a 3 by 500 array with seed 182.
2. For Cases I and II record T at half-step intervals through horizon L. Step W backwards along that history from $w_+(R(T(L)))$. Repeat with terminal values u and $w_+(m_0)$. Compare (steps per year, L) of (12,400), (24,800), (48,1600), (24,3200). Keep negative values during the numerical continuation. Plot only non-negative values against starting time over the first 250 years.
3. Interpolate the crossings of 0 and 393. Independently integrate forward from 0 and 393. With U, even the initial zero trajectories exceed 640 within 100 years. With R, the two initial critical rates are 6724.70 and 6143.14. See [thresholds.csv](thresholds.csv).

### Figures 13–15. Conditional scenarios

13. Read the three warming means and both endpoints of their assessed ranges from IPCC AR6 WGI Table SPM.1 for SSP1-1.9, SSP1-2.6, SSP2-4.5, SSP3-7.0 and SSP5-8.5. Interpolate to annual values from 1.5114113055 K in 2024 through the period midpoints 2030.5, 2050.5 and 2090.5. Hold the last value through 2100. Add −0.2644166055 K to obtain the model anomaly. Use linear interpolation between the resulting annual inputs and advance only W from 393 with the 2024 restricted grid parameters. Plot the warming, rates and separate IPCC net CO₂ emissions. Net CO₂ is never substituted for G.
14. Use fixed warming from 1 to 4.5 K by 0.01, the same translation, initial W and coefficients. Integrate for 30 years. For 500, 750 and 1000 compute the Poisson probability of a count strictly greater than the threshold at the terminal mean. Use a survival function or sum the upper tail on a log scale. Plot probabilities and their reciprocals up to 100,000 years. At 3 K the mean is 886.645 and the 1000 tail is 0.00008793.
15. Select the 3290 complete HadEX3 cells, weights proportional to cosine of latitude. For each cell estimate slope b by regression of annual TXge30 on global anomaly with an intercept for 1979–2018. Let d be its 1995–2014 mean and h the 2081–2100 warming above 1850–1900 minus 0.85 K. Truncate d+bh to [0,365]. Map the last four pathways on the same scale, marking missing land grey. Difference panel e subtracts SSP1-2.6 from SSP5-8.5. For panel f set p=d/365 and subtract the truncated SSP5-8.5 value from $365/(1+[(1-p)/p]\exp[-bh/(365p(1-p))])$, holding endpoints fixed. Use the same ±150 days per year difference scale with out-of-range colours saturated. Compute weighted means using the actual values, plus weighted areas at or above 180. For the historical check refit slopes over 1979–2008, replace d by the training mean and h by the observed warming difference between 2009–2018 and training. Compare predicted and observed cell means with the square root of the weighted mean squared error. Expect 15.20 days for persistence, 10.55 for the truncated response and 10.36 for the bounded response.
