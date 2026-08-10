
## Worst Case Default Rate

- PD: 
    - How risky the borrower is usually
    - Determines where the default line is drawn
    - Default when $A < \phi^{-1}(PD)$

- R: 
    - Determines how much the economy influences this borrower
- Confidence Level (99.9%):
    - An economy worse tha 99.9% of all possible outcomes
    - Deep left tail of a bell curve
- TWO inverse normal functions??:
    - $\phi^{-1}(PD)$ 
        - What is the borrower's default threshold?
    - $\phi^{-1}(0.999)$
        - Which economy are we pretending has happened?


- This is basically the Vasicek model, but in the absolute worse case scenario possible


## Derivation of the WCDR


- Start with the Vasicek model
$$
A = \sqrt{R}\,Y + \sqrt{1-R}\,\varepsilon
$$
- Add a condition
$$
A < \Phi^{-1}(PD)
$$
- Rewrite according to condition. 
- The borrower defaults if the combination of the economy and its own idiosyncratic shock falls below the default threshold.
$$
\sqrt{R}\,Y + \sqrt{1-R}\,\varepsilon < \Phi^{-1}(PD)
$$

- Normally, Y is random, but here, we want an economy worse than 99.9% of economies. So....
$$
\sqrt{1-R}\,\varepsilon < \Phi^{-1}(PD) - \sqrt{R}\,Y
$$
- Algebraic manipulation
$$
\varepsilon < \frac{\Phi^{-1}(PD) - \sqrt{R}\,Y}{\sqrt{1-R}\,}
$$

- So , given the economy Y, the borrower defaults if his idiosyncratic risk is below this specific cutoff
    - Notice, if Y is very high, its much harder for $\epsilon$ to be bad enough to warrant a default
    - And Vice versa if Y is very low
$$
P(\text{Default} \mid Y) = \Phi\!\left(\frac{\Phi^{-1}(PD) - \sqrt{R}\,Y}{\sqrt{1-R}}\right)
$$
- We get this by Phi ing both sides
$$
P(\text{Default} \mid Y) = \Phi\!\left(\frac{\Phi^{-1}(PD) - \sqrt{R}\,\Phi^{-1}(0.001)}{\sqrt{1-R}}\right)
$$

OR

$$
P(\text{Default} \mid Y) = \Phi\!\left(\frac{\Phi^{-1}(PD) + \sqrt{R}\,\Phi^{-1}(0.999)}{\sqrt{1-R}}\right)
$$


$$K = LGD* (WCDR - PD) $$

- As you only need extra K for the unexpected WDCR losses, the expected losses can be planned for




