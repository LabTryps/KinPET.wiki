Given a model and an experimental dataset, this module obtains the parameters that best approximate curves simulated by it to the real data, minimizing the L2 distance between simulations and real experiments.

Inputs: `(𝑚𝑜𝑑𝑒𝑙,𝑓𝑖𝑥𝑒𝑑_𝑝𝑎𝑟𝑎𝑚𝑒𝑡𝑒𝑟𝑠,𝑖𝑛𝑖𝑡𝑖𝑎𝑙_𝑐𝑜𝑛𝑐,𝑡,𝑐𝑜𝑛𝑐,𝐵0,𝐿𝐵,𝑈𝐵; exp_𝑏𝑎𝑡𝑐ℎ𝑒𝑠,𝑚𝑒𝑡𝑎𝑏𝑜𝑙𝑖𝑡𝑒𝑠_𝑡𝑜_𝑜𝑢𝑡𝑝𝑢𝑡,𝑠𝑐𝑎𝑙𝑒,𝑜𝑝𝑡𝑖𝑜𝑛𝑠)`

`𝑚𝑜𝑑𝑒𝑙` is a handle for the model to be used.

`𝑓𝑖𝑥𝑒𝑑_𝑝𝑎𝑟𝑎𝑚𝑒𝑡𝑒𝑟𝑠` is a vector with fixed parameters, in the same order that they appear in the `parameters` variable of the `𝑚𝑜𝑑𝑒𝑙`.

`𝑖𝑛𝑖𝑡𝑖𝑎𝑙_𝑐𝑜𝑛𝑐` and `𝑡` are equivalent to `𝑐0𝐴𝑙𝑙𝐸𝑥𝑝` and `𝑡𝐴𝑙𝑙𝐸𝑥𝑝` from `kinetics`.

`𝑐𝑜𝑛𝑐` is a matrix of progress curves that follows the same structure as the output of `kinetics`, but contains the actual data to be compared with the output of the simulations. It should have `𝑙𝑒𝑛𝑔𝑡ℎ(𝑡)` rows, but not necessarily as many columns as `𝑖𝑛𝑖𝑡𝑖𝑎𝑙_𝑐𝑜𝑛𝑐`, as the progress curves of some metabolites may be impossible to obtain or infer by stoichiometry.

`𝐵0`, `𝐿𝐵` and `𝑈𝐵` are, respectively, the starting point of the algorithm for the parameters to be estimated, their lower and upper bounds.

`𝑒𝑥𝑝_𝑏𝑎𝑡𝑐ℎ𝑒𝑠` It is the same as its counterpart in `kinetics`.

`𝑚𝑒𝑡𝑎𝑏𝑜𝑙𝑖𝑡𝑒𝑠_𝑡𝑜_𝑜𝑢𝑡𝑝𝑢𝑡` is the same as the corresponding parameter in `kinetics`. It should inform for which metabolites curves are known, so that only those are compared with `𝑐𝑜𝑛𝑐`. `𝑐𝑜𝑛𝑐` should have as many columns as there are `𝑡𝑟𝑢𝑒` elements in `𝑚𝑒𝑡𝑎𝑏𝑜𝑙𝑖𝑡𝑒𝑠_𝑡𝑜_𝑜𝑢𝑡𝑝𝑢𝑡`.

`𝑜𝑝𝑡𝑖𝑜𝑛𝑠` Reports settings to the algorithm. See available options in the Optim module documentation (https://julianlsolvers.github.io/Optim.jl/stable/#user/config/).

Internally, the algorithm `𝐵𝐹𝐺𝑆` is being used, in combination with `𝐹𝑚𝑖𝑛𝑏𝑜𝑥`, which enables lower and upper bounds.

The output of `fitmodel` is a vector of parameters that minimize the L2 distance between simulations of the experiments and the experimental curves provided. In addition to the parameters, a reestimate of the amount of enzyme is reported for each batch in addition to the first. **Warning:** the amount of enzyme is always relative to the first batch, which is assumed to be unitary. If batch `1` uses `5 μg` of enzyme, and the algorithm gives `0.5` as an estimate for the amount of enzyme in batch `2`, it means that there actually seems to be `0.5*5=2.5 μg` of enzyme in it.