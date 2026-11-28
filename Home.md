# What is IDR(_s_)?
IDR(_s_) is a family of Krylov subspace methods for solving large and sparse nonsymmetric square linear systems of equations
<p align="center" width="100%">
</b>Ax=b.</b>
</p>
The "IDR" in the names denotes Induced Dimension Reduction. The "_s_" stand for the iteration parameter _s_. This parameter determines the amount of vector operations and storage required by the method. A larger _s_ normally increases the rate of convergence, but comes at the price of more memory usage and computations per iteration. For most problems a small value of _s_ (for example 2 or 4) gives the best compromise. IDR(_s_) methods are Krylov subspace methods that use a recursion depth of _s_+2. This in contrast to most popular Krylov methods for solving nonsymmetric linear systems: BiCGSTAB and GMRES. BiCGSTAB uses three-term recursions while GMRES uses long recursions (recursion depth is equal to the iteration number plus one). IDR(_s_) methods terminate using at most _N+N/s_ iterations, with _N_ the problem size. By comparison, BiCGSTAB terminates within _2N_ iterations and GMRES within _N_ iterations. IDR(s) bridges between BiCGSTAB and GMRES, and in fact IDR(_s_) methods can be obtained that are mathematically equivalent to BiCGSTAB and GMRES.
Next to the standard linear system, specialized versions of IDR(_s_) have been developed for solving sequences of shifted problems

