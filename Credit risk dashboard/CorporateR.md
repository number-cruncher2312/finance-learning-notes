# Corporate R

$$R = 0.12 \times \frac{1 - e^{-50 \times PD}}{1 - e^{-50}}
+ 0.24 \times \left[1 - \frac{1 - e^{-50 \times PD}}{1 - e^{-50}}\right]$$


- **PD = 0.1%:** R≈0.2341=23.41% 
- **PD = 1%:** R≈0.1928=19.28% 
- **PD = 5%:** R≈0.1299=12.99% 
- **PD = 20%:** R≈0.1200=12.00%

- ### Should a healthy company's chance of default depend more on the economy or on random firm-specific problems? Why?

    - A high-R company is more sensitive to the overall economy than to borrower-specific events.
    - A large well managed company finds it easier to absorbe idiosyncratic shocks, hence the role of idiosyncracy in its default is less


## Retail Exposure

- For corporates, R is PD-dependent via the formula we've been using. 
- But for retail asset classes, Basel instead assigns fixed, asset-class-specific R values that do not vary with the individual borrower's PD.

- R is essentially trying to capture how much the borrower's financial condition moves with the systematic factor

- Say there is a bank with about 50 loans
    - Each borrower represents about 2-5% of the total
    - if ONE borrower has a PD of 20%, he significantly contributes a lot of portfolio risk
    - A misestimation of PD here could lead to
        - Portfolio loss in recession
        - Wrong required capital    
    - Each individual borrower matters here
    - Hence Basel calibrates R at the borrower level for corporate exposures

- Now assume a retail portfolio 
    - 2 Million credit card users
    - Each account is less than a percent of a percent of the total 
    - If one borrower's PD changes from 1 to 5%
    - Nothing happens

- So what does Granularity even do?
    - When you average millions of borrower specific $\epsilon$ values. The positive and negative realisations cancel each other out
    - Basically, no individual $\epsilon$ matters when you average at this level
          