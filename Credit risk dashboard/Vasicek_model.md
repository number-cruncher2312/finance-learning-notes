


## Vasicek model


- A borrower's financial health is driven by two kinds of risk
    - Idiosyncratic Risk
    - Systematic Risk
$$
A_i = \sqrt{R}\,Y + \sqrt{1 - R}\,\varepsilon_i
$$

-  Where, Ai is the financial health of the borrower
    - Y is the systematic factor
    - $\epsilon$ is the idiosyncratic factor of the borrower
    - And R is the asset correlation factor

- ### Y: the systematic factor
    - Y is the overall state of the economy, it can be represented by
        - GDP
        - Interest rate
        - Unemployment
        - etc
    - If the economy enters a recession (Aka, Low Y), 
        - Many firms earn less
        - Unemployment rises
        - And defaults climb
    - This is why defaults become correlated during bad economic periods
- ### $\epsilon$: the idiosyncratic factor
    - Captures events specific to one borrower
        - Forest fires
        - Personal illness
    - Each borrower has their own individual $\epsilon$


- ### What about R?
    - R represents how much each source contributes
    - $\sqrt{R}$ multiplies common factor
        - Borrower's fortunes depend more on the economy
        - Borrowers tend to move together
        - Defaults become more correlated  
    - $\sqrt{1-R}$ multiplies idiosyncratic factor
        - Borrower specific events dominate
        - Borrowers behave more indepedently
        - Diversification works better

    - #### Why square roots?
        - The model assums Y and $\epsilon$ as standard normal variables with variance 1
        - Squaring and adding coefficients gives us 1, it makes the model mathematically convenient


