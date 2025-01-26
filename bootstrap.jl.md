Receives the same inputs from `fitmodel`, plus the number of bootstrap replicas to run.

The replicas all run in parallel, and perform the following steps:

1. Create a bootstrap sample, which is a set of experimental curves randomly drawn with replacement from the available experiments, with the same number of experiments as the original data. For example, if we have 20 curves, we create a bootstrap sample by randomly selecting a curve from this set 20 times and adding it to the bootstrap set. Some curves will appear multiple times, some only once, and some not at all.
1. Create the concentration and time matrices considering the drawn experiments
1. Adjust batch numbers to contain sequential values starting at 1
1. Run `fitmodel`
1. Save the output in a result matrix, eventually correcting the enzyme reestimates according to its original batch number. Each row in the matrix corresponds to a different bootstrap replica. Each column is a parameter

This step was implemented separately instead of using an already existing library, because, although it uses the concept and theory of bootstrapping, the program uses it over whole experiments, not experimental points, which is what is usually implemented in existing libraries.

After running all the bootstrap replicas, it may be necessary to correct some enzyme amount reestimates. The problem is the following: `𝑉𝑚𝑎𝑥` and `𝑒𝑛𝑧` always appear multiplying each other, which would allow infinite solutions for these two variables. This is resolved as follows:

* When there are no batches, we define `𝑒𝑛𝑧=1`, and only `𝑉𝑚𝑎𝑥` is optimized
* When there are multiple batches, `𝑒𝑛𝑧=1` is defined for the first batch. `𝑉𝑚𝑎𝑥` is optimized as a global variable (that is, a parameter of the enzyme, not the experiment), considering all experiments, and `𝑒𝑛𝑧` from each batch is optimized considering only the experiments of its batch, so that everything is well defined

When running the bootstrap, it may happen that no experiments from batch 1 are drawn, in which case the next batch becomes the reference (it literally becomes batch 1 for that bootstrap replica). Thus, `𝑉𝑚𝑎𝑥` and the various `𝑒𝑛𝑧` from this replica are not directly comparable with the values obtained from replicas that include batch 1.

To adjust them, the following post-processing procedure is performed:

1. The average value of each `enz` is calculated considering all replicas in which batch 1 experiments were included. This generates a vector called `target`, which has a length equal to the number of batches minus 1 (the first batch doesn't count, since it's always 1)
1. For each replica that does not include experiments from batch 1, a correction factor α is calculated, defined as:
```
𝛼 = 𝑡𝑎𝑟𝑔𝑒𝑡⋅𝑏𝑎𝑡𝑐ℎ_𝑎𝑚𝑜𝑢𝑛𝑡𝑠 / (𝑏𝑎𝑡𝑐ℎ_𝑎𝑚𝑜𝑢𝑛𝑡𝑠⋅𝑏𝑎𝑡𝑐ℎ_𝑎𝑚𝑜𝑢𝑛𝑡𝑠)
```
Where `⋅` is the scalar product, and `𝑏𝑎𝑡𝑐ℎ_𝑎𝑚𝑜𝑢𝑛𝑡𝑠` is the vector of enzyme amount reestimates for the bootstrap replica in question.

3. Multiply all enzyme amount estimates by α
4. Divide `𝑉𝑚𝑎𝑥` from the replica by α

Now `𝑉𝑚𝑎𝑥` and the enzyme amount estimates are comparable across all replicas, and in a noiseless case, they result in the same value.

Two matrices are returned by the `bootstrap` function: one with the parameters found for each replica, as described above, and one with the experiments chosen for each replica (each row a replica, each column the number of the experiment drawn, noticing that there may be repetitions). The second output is really more for debugging purposes, but it can still be interesting and useful to explore the choice of experiments of a replica whose obtained parameters are very different from those of the others.

With the first matrix, it is possible to calculate mean and standard deviation, or even plot a histogram of the estimated values for each parameter.

**Note:** If a batch has not had any experiments selected for a given bootstrap replica, its corresponding enzyme reestimate will be marked as `-1`. This allows for easy removal of these values when calculating statistics by just taking care to exclude negative values, while maintaining the use of a simple matrix of type `Float64` instead of `Union` with other types, such as `nothing`, which has no direct correspondence in other languages.