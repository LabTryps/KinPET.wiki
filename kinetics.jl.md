Given a model, its parameters, and a collection of pairs `[time points, initial conditions]`, it generates progress curves for each requested experiment.

The structure of the function is: `(𝑚𝑜𝑑𝑒𝑙,𝑝𝑎𝑟𝑎𝑚𝑒𝑡𝑒𝑟𝑠,𝑓𝑖𝑥𝑒𝑑_𝑝𝑎𝑟𝑎𝑚𝑒𝑡𝑒𝑟𝑠,𝑐0𝑎𝑙𝑙𝐸𝑥𝑝,𝑡𝐴𝑙𝑙𝐸𝑥𝑝; 𝑒𝑥𝑝_𝑏𝑎𝑡𝑐ℎ𝑒𝑠,𝑚𝑒𝑡𝑎𝑏𝑜𝑙𝑖𝑡𝑒𝑠_𝑡𝑜_𝑜𝑢𝑡𝑝𝑢𝑡)`

`𝑚𝑜𝑑𝑒𝑙` is a handle for the model to be used in the simulations.

`𝑝𝑎𝑟𝑎𝑚𝑒𝑡𝑒𝑟𝑠` and `𝑓𝑖𝑥𝑒𝑑_𝑝𝑎𝑟𝑎𝑚𝑒𝑡𝑒𝑟𝑠` are the parameters of the model. Strictly speaking, it is not necessary for this function to separate the parameters into fixed ones and ones to be optimized, but this is done because those two groups are already used in the other files, so adopting the separation here as well increases the consistency of use between the functions and avoids errors.

`𝑐0𝑎𝑙𝑙𝐸𝑥𝑝` is a matrix of initial conditions. Each row is an experiment, and each column is a metabolite, which must follow the same order as the metabolites in the `𝑥` variable of `𝑚𝑜𝑑𝑒𝑙`.

`𝑡𝐴𝑙𝑙𝐸𝑥𝑝` it is a vector with the time points to simulate, concatenating all experiments. Each progress curve must start at instant zero, and so `𝑡𝐴𝑙𝑙𝐸𝑥𝑝` must contain as many zeros as lines in `𝑐0𝑎𝑙𝑙𝐸𝑥𝑝`.

For example:

![image](https://github.com/user-attachments/assets/0e10f7b8-577f-487d-af8f-8eed522aea97)

Above, is an illustration of how the data should be organized to request the simulation of three experiments using the `kinetics` module (each color meaning one experiment): the time points should be concatenated one after the other in the vector `𝑡𝐴𝑙𝑙𝐸𝑥𝑝`, always starting from zero. The initial conditions of each experiment should be provided as lines in the matrix `𝑐0𝐴𝑙𝑙𝐸𝑥𝑝𝑥`. It must have as many columns as chemical species to be simulated, following the same order defined in the model vector (see above, section "model"). The user can define custom models, just by maintaining consistency between the order of the metabolites in the model and in this matrix.

`𝑒𝑥𝑝_𝑏𝑎𝑡𝑐ℎ𝑒𝑠` is an optional parameter to inform the use of different batches. It is a vector of sequential integers starting at `1` that identifies the batch number associated with each experiment. It must have as many elements as there are lines in `𝑐0𝑎𝑙𝑙𝐸𝑥𝑝`.

`𝑚𝑒𝑡𝑎𝑏𝑜𝑙𝑖𝑡𝑒𝑠_𝑡𝑜_𝑜𝑢𝑡𝑝𝑢𝑡` is an optional `Boolean` vector that informs which metabolites should be reported in the output. This is useful when curves for all metabolites are not known. For example, consider an experiment with two enzymes, of reactions: 
```
𝑅1: 𝐴 + 𝐵 ⟷ 𝑃 + 𝐼
𝑅2: 𝐼 + 𝐶 ⟷ 𝑄 + 𝑅
```

Suppose that it is possible to measure only `Q`. In this case, `R` and `C` can be inferred by stoichiometry, but the curves of `A`, `B`, `P`, and `I` cannot be known.

Suppose that the metabolites were reported in `𝑐0𝑎𝑙𝑙𝐸𝑥𝑝` in the order `[A B P I C Q R]`. If you want to obtain only curves that can be compared with the experimental data, the following vector can be informed `𝑚𝑒𝑡𝑎𝑏𝑜𝑙𝑖𝑡𝑒𝑠_𝑡𝑜_𝑜𝑢𝑡𝑝𝑢𝑡`: `[𝑓𝑎𝑙𝑠𝑒 𝑓𝑎𝑙𝑠𝑒 𝑓𝑎𝑙𝑠𝑒 𝑓𝑎𝑙𝑠𝑒 𝑡𝑟𝑢𝑒 𝑡𝑟𝑢𝑒 𝑡𝑟𝑢𝑒]`. This option seems to be just a convenience to the user, but it is important for the internal use of the algorithm (see section on `fitmodel`), which should only consider in the optimization curves for which there is experimental data to compare to.

The output of `kinetics` is a matrix with `𝑙𝑒𝑛𝑔𝑡ℎ(𝑡𝐴𝑙𝑙𝐸𝑥𝑝)` rows and the same number of columns as `𝑐0𝑎𝑙𝑙𝐸𝑥𝑝`. Each column corresponds to a metabolite, and each row to a time point, as reported in `𝑡𝐴𝑙𝑙𝐸𝑥𝑝`.