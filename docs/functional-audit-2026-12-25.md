# Stochastic-Finite-Element-Method functional bug audit

2026-12-25 · [`master` at `b76235d41cb5`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/commit/b76235d41cb50f7de116bf9c83e040a35a3ca608)

**9 confirmed functional bugs.**

## Scope and evidence

Monte Carlo and stochastic collocation demo entry points, input options, random-field covariance/eigenmodes/truncation/sampling, sparse quadrature statistics, finite-element assembly, boundary conditions and mesh initialization. Reviewed the shipped mesh coordinates and triangle connectivity.

Source tracing and independent Python/NumPy arithmetic, with no MATLAB execution because MATLAB R2025b startup failed earlier. The normalized three-point Gaussian rule gives mean 1 for x squared versus unweighted mean 2, and the same rule gives variance 1 for x versus unweighted variance 2. Equal independent spectra can have zero cross covariance before grouping and unit cross covariance after sharing the random variables. The two-mode example with eigenvalues 9 and 1 has no index meeting the strict 100 percent precision comparison. Duplicate nodal values of 10 sum to 20. A clockwise unit right triangle yields signed area -0.5. Independently decoded 11 shipped MAT mesh files and verified that their triangles have positive area. The reversed-orientation defect applies to other valid mesh orderings. No registered test suite was found.

[`Monte-Carlo/T_main.m:19-38`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/T_main.m#L19-L38) · [`Stochastic-Collocation/TSC_main.m:19-38`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/TSC_main.m#L19-L38) · [`Monte-Carlo/input/Input_lshape.m:10-78`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/input/Input_lshape.m#L10-L78) · [`Stochastic-Collocation/input/Input_lshape.m:10-87`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_lshape.m#L10-L87) · [`Monte-Carlo/functions/RF_getCovariance.m:20-69`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getCovariance.m#L20-L69) · [`Monte-Carlo/functions/RF_getEigen.m:20-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getEigen.m#L20-L46) · [`Monte-Carlo/functions/RF_getTruncate.m:27-47`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getTruncate.m#L27-L47) · [`Monte-Carlo/functions/RF_getField.m:31-75`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getField.m#L31-L75) · [`Stochastic-Collocation/functions/RF_getField.m:31-73`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getField.m#L31-L73) · [`Stochastic-Collocation/functions/TSC_solveProblem.m:22-61`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_solveProblem.m#L22-L61) · [`Monte-Carlo/functions/T_getBoundary.m:28-75`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getBoundary.m#L28-L75) · [`Monte-Carlo/functions/T_getAugment.m:22-36`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getAugment.m#L22-L36) · [`Monte-Carlo/functions/T_getRHS.m:21-50`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getRHS.m#L21-L50) · [`functions/mesh_basics/getBasics.m:28-73`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getBasics.m#L28-L73) · [`functions/mesh_basics/getGramElement.m:25-52`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getGramElement.m#L25-L52) · [`functions/mesh_basics/getStiffness.m:24-48`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getStiffness.m#L24-L48) · [`functions/NameSequence.m:24-53`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/NameSequence.m#L24-L53)

## 1. Collocation demo plots incorrect mean and variance

[`Stochastic-Collocation/TSC_main.m:35-38`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/TSC_main.m#L35-L38) · [`Stochastic-Collocation/functions/RF_getField.m:50-58`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getField.m#L50-L58) · [`Stochastic-Collocation/functions/nwspgr.m:132-133`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/nwspgr.m#L132-L133) · [`Stochastic-Collocation/functions/nwspgr.m:280-282`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/nwspgr.m#L280-L282) · [`Stochastic-Collocation/functions/TSC_solveProblem.m:50-61`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_solveProblem.m#L50-L61)

**Reproduction** Run the collocation demo with a nonuniform Gaussian quadrature rule. For a minimal check, use a one-dimensional level-3 GQN integration grid with nodes -sqrt(3), 0 and sqrt(3), and weights 1/6, 2/3 and 1/6.

**Observed behavior** The displayed statistics use equal-weight mean and variance over quadrature responses. With response x squared, the correct mean is 1 and the plotted mean is 2. With response x, the correct variance is 1 and the plotted variance is 2. The solver already retains the quadrature weights for its polynomial projection.

**Recommended fix** Calculate moments from normalized XiWeights or the projected polynomial coefficients, using the same stochastic measure as the solver.

**Regression test** Check the weighted moments of x and x squared on GQN level 3 and verify that the demo plotting inputs match them.

## 2. Independent fields with identical spectra share random variables

[`Monte-Carlo/functions/RF_getEigen.m:38-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getEigen.m#L38-L46) · [`Monte-Carlo/functions/RF_getField.m:31-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getField.m#L31-L46) · [`Monte-Carlo/functions/RF_getField.m:59-72`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getField.m#L59-L72) · [`Stochastic-Collocation/functions/RF_getEigen.m:38-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getEigen.m#L38-L46) · [`Stochastic-Collocation/functions/RF_getField.m:31-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getField.m#L31-L46) · [`Stochastic-Collocation/functions/RF_getField.m:58-70`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getField.m#L58-L70)

**Reproduction** Use two independent normal fields with the same covariance parameters and variances, C = eye(2), and block-supported eigenmodes. For an isolated sampler check, supply two modal matrices equal to eye(2) and both spectral matrices equal to diag([2,1]).

**Observed behavior** The sampling code uses equality of the eigenvalue matrices to assign fields to common random-variable blocks. The two example fields receive identical samples at corresponding nodes despite independent block eigenvectors and a configured cross covariance of zero. Equal spectra do not identify global eigenmodes.

**Recommended fix** Carry the retained global eigenmode indices through splitting and truncation and sample a single global vector with distinct variables for distinct modes. Select each field's columns by those indices.

**Regression test** Sample the two equal-spectrum independent fields and check near-zero empirical cross covariance, or use collocation to check exact second-order cross moments. Also check a genuinely correlated pair that shares global modes.

## 3. Eigenmode truncation rejects full precision and can exceed available modes

[`Monte-Carlo/input/Input_lshape.m:71-76`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/input/Input_lshape.m#L71-L76) · [`Monte-Carlo/functions/RF_getTruncate.m:29-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getTruncate.m#L29-L46) · [`Stochastic-Collocation/input/Input_lshape.m:68-73`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_lshape.m#L68-L73) · [`Stochastic-Collocation/functions/RF_getTruncate.m:29-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getTruncate.m#L29-L46)

**Reproduction** Call RF_getTruncate with two retained eigenvalues [9,1], N_rv_prec = 1, and N_rv = 2. Alternatively set N_rv_prec = 0.8 and N_rv = 10 on the same spectrum.

**Observed behavior** The documented 100 percent precision setting requires residual variance <= 0, but the code looks for residual variance < 0 and obtains an empty mode count. In the second case the threshold is met at one mode, then the code indexes ten modes in a two-mode matrix, causing an out-of-bounds error.

**Recommended fix** Use an inclusive retained-variance threshold, bound the selected count by the available eigenmodes, and validate zero-total-variance and out-of-range precision explicitly.

**Regression test** Use eigenvalues [9,1] and both configurations above. Assert that the first retains all modes and the second stays within two modes while meeting the precision target.

## 4. Prescribed Dirichlet values are added at shared boundary nodes

[`Monte-Carlo/functions/T_getBoundary.m:48-53`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getBoundary.m#L48-L53) · [`Monte-Carlo/functions/T_getRHS.m:44-49`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getRHS.m#L44-L49) · [`Monte-Carlo/functions/T_solveProblem.m:24-26`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_solveProblem.m#L24-L26) · [`Stochastic-Collocation/functions/TSC_getBoundary.m:48-53`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_getBoundary.m#L48-L53) · [`Stochastic-Collocation/functions/TSC_getRHS.m:44-49`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_getRHS.m#L44-L49) · [`Stochastic-Collocation/functions/TSC_solveProblem.m:24-26`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_solveProblem.m#L24-L26)

**Reproduction** Prescribe temperature 10 on two adjacent boundary segments meeting at a corner node.

**Observed behavior** Both segment records include the same corner node. Sparse assembly sums repeated indices, so the solver fixes that node to 20 instead of the consistently prescribed value of 10.

**Recommended fix** Deduplicate constrained node IDs, retain a single value when prescriptions agree, and diagnose conflicting values using a documented rule.

**Regression test** Constrain all four edges of a square to temperature 10 and assert every nodal solution is 10, including each corner. Test inconsistent duplicated prescriptions separately.

## 5. Documented Neumann boundary conditions are silently ignored

[`Monte-Carlo/input/Input_lshape.m:13-21`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/input/Input_lshape.m#L13-L21) · [`Monte-Carlo/functions/T_getBoundary.m:54-69`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getBoundary.m#L54-L69) · [`Monte-Carlo/functions/T_getRHS.m:37-40`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_getRHS.m#L37-L40) · [`Stochastic-Collocation/input/Input_lshape.m:13-21`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_lshape.m#L13-L21) · [`Stochastic-Collocation/functions/TSC_getBoundary.m:54-69`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_getBoundary.m#L54-L69) · [`Stochastic-Collocation/functions/TSC_getRHS.m:37-40`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_getRHS.m#L37-L40)

**Reproduction** Use BC type neumann exactly as documented in the input scripts, with flux 4 on a boundary edge of length 1 and a Dirichlet constraint elsewhere.

**Observed behavior** The parser only recognizes flux, warns about an unknown BC type for neumann and leaves the flux RHS at zero. The requested edge should contribute 2 at each endpoint.

**Recommended fix** Recognize neumann as an alias of flux and reject unsupported boundary condition names before solving.

**Regression test** Assemble the same unit-edge load using neumann and flux and assert equal RHS vectors with contributions of 2 at the two edge nodes.

## 6. Isotropic random materials are reshaped as anisotropic tensors

[`Monte-Carlo/input/Input_lshape.m:32-35`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/input/Input_lshape.m#L32-L35) · [`Monte-Carlo/functions/RF_getField.m:63-75`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/RF_getField.m#L63-L75) · [`Monte-Carlo/functions/T_solveProblem.m:33-37`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/functions/T_solveProblem.m#L33-L37) · [`Stochastic-Collocation/input/Input_lshape.m:29-32`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_lshape.m#L29-L32) · [`Stochastic-Collocation/functions/RF_getField.m:61-73`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getField.m#L61-L73) · [`Stochastic-Collocation/functions/TSC_solveProblem.m:33-37`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_solveProblem.m#L33-L37) · [`functions/mesh_basics/getStiffness.m:24-31`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getStiffness.m#L24-L31)

**Reproduction** Select anisotropy=false and define one scalar conductivity random field on a valid mesh, such as the supplied 64-element simple mesh.

**Observed behavior** The solver always reshapes the element conductivity vector to three columns. A vector of 64 elements cannot be reshaped to this shape, so the solve errors before the intended isotropic stiffness branch is called. With an element count divisible by three, the output still has the wrong number of rows for the mesh.

**Recommended fix** Choose the conductivity layout from the material configuration and validate the field count against the mesh before stiffness assembly.

**Regression test** Run both solvers with one scalar conductivity field on the 64-element mesh and compare against a direct isotropic stiffness solve. Retain the three-field anisotropic case.

## 7. The simple demo input changes the working directory before loading its mesh

[`Monte-Carlo/input/Input_simple.m:2-4`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/input/Input_simple.m#L2-L4) · [`Monte-Carlo/input/Input_simple.m:88-90`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Monte-Carlo/input/Input_simple.m#L88-L90) · [`Stochastic-Collocation/input/Input_simple.m:2-4`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_simple.m#L2-L4) · [`Stochastic-Collocation/input/Input_simple.m:101-103`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_simple.m#L101-L103) · [`functions/NameSequence.m:24-28`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/NameSequence.m#L24-L28) · [`functions/NameSequence.m:43-53`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/NameSequence.m#L43-L53)

**Reproduction** Start in Monte-Carlo or Stochastic-Collocation and select Input_simple in the main script instead of Input_lshape.

**Observed behavior** NameSequence is called with level_up=1 and permanently changes the current directory to the project root. The following relative load for mesh/simple_1x05_64e.mat then resolves outside the demo directory, where there is no mesh directory, and fails before solving.

**Recommended fix** Construct the parent-directory path without changing process working directory, or resolve the mesh relative to the demo directory before constructing the output filename.

**Regression test** Run Input_simple from each demo directory and assert it loads the supplied mesh and leaves pwd unchanged.

## 8. Clockwise triangle connectivity produces negative finite-element area

[`functions/mesh_basics/getBasics.m:32-46`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getBasics.m#L32-L46) · [`functions/mesh_basics/getGramElement.m:31-42`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getGramElement.m#L31-L42) · [`functions/mesh_basics/getENT.m:32-42`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/functions/mesh_basics/getENT.m#L32-L42)

**Reproduction** Supply a valid triangle with nodes (0,0), (0,1), (1,0) and connectivity [1,2,3], then assemble the mesh.

**Observed behavior** The signed area formula returns -0.5. The mass entries become negative, isotropic stiffness is sign-reversed, and the square root used for anisotropic stiffness becomes complex. Reversing node order should only permute local basis indices for the same physical triangle.

**Recommended fix** Use positive geometric area and consistently handle vertex orientation in the derivative formulas. Reject degenerate zero-area triangles.

**Regression test** Assemble the same triangle with clockwise and counterclockwise connectivity and verify identical real global positive semidefinite stiffness and positive mass matrices.

## 9. Uniform quadrature rules change the distribution of normal random fields

[`Stochastic-Collocation/input/Input_lshape.m:55-57`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_lshape.m#L55-L57) · [`Stochastic-Collocation/input/Input_lshape.m:80-87`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/input/Input_lshape.m#L80-L87) · [`Stochastic-Collocation/functions/nwspgr.m:13-15`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/nwspgr.m#L13-L15) · [`Stochastic-Collocation/functions/RF_getField.m:50-69`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/RF_getField.m#L50-L69) · [`Stochastic-Collocation/functions/TSC_solveProblem.m:50-61`](https://github.com/janhavelka/Stochastic-Finite-Element-Method/blob/b76235d41cb50f7de116bf9c83e040a35a3ca608/Stochastic-Collocation/functions/TSC_solveProblem.m#L50-L61)

**Reproduction** Choose documented GQU or KPU quadrature for one standard normal random variable and a zero-mean normal field with a unit mode.

**Observed behavior** The quadrature nodes are in [0,1] but are used directly as standard Gaussian coordinates. The integrated field mean becomes 0.5 and variance 1/12 instead of 0 and 1. The Hermite projection also assumes the standard normal measure.

**Recommended fix** Either transform uniform quadrature nodes to the intended Gaussian coordinates before field generation and projection, or restrict these normal/lognormal field modes to Gaussian quadrature rules.

**Regression test** Integrate a zero-mean unit-variance one-mode field and verify the first two moments for valid selected rules. Verify that unsupported combinations fail explicitly.
