# Installing the package
## Downloading and installing
First make a clone of the package on your local machine. The directories with examples contain makefiles. Modify the makefiles to have them call the correct compiler. The package requires a Fortran compiler that supports the 2018 standard. It has been tested with gfortran and with the intel-compilers ifort and ifx. The latter two compilers have built-in support for co-arrays. The gfortran compiler with the option coarray=single allows you to correctly compile the package but does not enable parallelization. Parallelization can be enabled using an opencoarrays library, which can be downloaded from http://www.opencoarrays.org. The package has been tested with the opencoarrays libraries for Linux and for macOS. Graphical output can be obtained using gnuplot, which can be downloaded from https://gnuplot.sourceforge.net. 
Note that the opencoarrays library and gnuplot extend the functionality of the package, but they are not required. In fact, no external packages, programs, or libraries are required other than a Fortran compiler that supports the 2018 standard.

## Directory structure
Downloading the package on your computer will create the following directory structure: 

> **IDRS** root directory

> > **MODULES** The source code of the package. 

> > > **IDRS_ALGORITHMS** Contains:
> > > * idrs_module.f90: the source code of the IDR(s) algorithms
> > > * dense_la_module.f90: basic linear algebra routines used by idrs_module.f90
> > > * precision_module.f90: to set the working precision
> > > **IDRS_DRIVER** Contains:
> > > * idrs_driver_module.f90: wrapper routines that combine preconditioners, solvers, and plotting routines

> > > **INTERFACE** Contains:
> > > * interface_module.f90: routines to pass command line parameters

> > > **MATRIX_OPERATIONS** Contains:
> > > * matrix_module.f90: matrix operations that are not specific for a certain format: preconditioned matrix-vector multiuplication, polynomial preconditioning and deflation. Needs routines for matrix-vector multiplication, and preconditioning operations.
> > > * user_module.f90: matrix-vector multiplication, preconditioning operations and LU decomposition in CRS, COO, DENSE and CDS formats. Also contains routines to convert standard matrix formats into the user_matrix data structure used in the package.

> > > **RECYCLE** Contains:
> > > * recycle_module.f90: routines to compute a spectral recycling subspace

> > **EXAMPLES** The set of examples to test the algorithms.

> > > **MATRIX_MARKET** Test problems in matrix-market format. Contains:
> > > * pagerank.f90: pagerank problem
> > > * room_impedance.f90: room acoustics
> > > * room_neumann.f90: room acoustics
> > > * sag.f90: ocean circulation
> > > * stommel.f90: ocean circulation
> > > * wedge_neumann.f90: geoacoustics
> > > * wedge_sommerfeld.f90: geoacoustics 

> > > > **DATA** Data in matrix-market format needed by the test problems. Contains:

> > > > > **OCEAN_DATA** for ocean problems sag and stommel.

> > > > > **PAGERANK_DATA** for ranking problem pagerank.

> > > > > **ROOM_DATA** for acoustic problems room_neumann and room_impedance.

> > > > > **WEDGE_DATA** for Helmholtz problem wedge_neumann and wedge_sommerfeld.

> > > **STENCIL** Stencil based test problems. Contains:
> > > * cdr.f90: convection-diffusion-reaction problem.
> > > * room.f90: room acoustics, 3D version of the matrix-market test problem room_impedance.f90.

> > > **TEST_FORMAT** Random integer, real and complex test problems in the four data format DENSE, CRS, COO, and CDS. Contains:
> > > * test_complex.f90: complex version
> > > * test_integer.f90: integer version
> > > * test_real.f90: real version

> > > **TOEPLITZ** Test problems with Toeplitz matrices. Contains:
> > > * toeplitz.f90: two Toeplitz test problems: one real and one complex

> > > **TOP** Finite Elements topology optimization problems. Contains:
> > > * top_opt.f90: four different topology optimization problems.

# Using the package, combining it with your own software
## Setting the precision
The precision with which the package calculates is determined by the parameters rp for real numbers, and cp for complex numbers. These parameters set the kind of real and complex numbers, and they should match the precision of the user routines that calls the routines in the package. The parameters rp and cp are set in the module precision_module, which is in the directory **IDRS**. By default, both the kind parameters are set to real64 (double precision).
## Using the package
The package can be used in different ways depending on the functionality that is wanted:

1. Only the basic IDR algorithms will be used. The matrix-vector multiplication and preconditioning operation need to be supplied by the user. A matrix type also needs to be provided.

2. The complete functionality of the package is used, including the command line interface, the build-in preconditioners and the graphical output. If the data is supplied in one of the four standard formats DENSE, COO, CRS, or CDS then the full functionality is unlocked using two simple function calls: one to convert the data to a matrix of TYPE(USER_MATRIX), and one function call to solve the system(s). If the matrix is given in a user defined format then the user has to supply the definition of TYPE(USER_MATRIX), and routines for setting up the preconditioner and performing the matrix-vector multiplication and the preconditioning operation.

### Using only the basic IDR algorithms
If only the basic IDR algorithms are used, only the modules contained in the directory **IDRS/MODULES/IDRS_ALGORITHMS** are needed.
#### What needs to be supplied by the user?
The user must supply a module MATRIX_MODULE that defines the matrix-vector multiplication and the preconditioning operation. It should have the following structure:

```
MODULE MATRIX_MODULE
   USE PRECISION MODULE
   IMPLICIT NONE
   TYPE:: MATRIX

! Put here user defined variables needed to perform the matrix-vector
! and preconditioning operation.

   END TYPE MATRIX

! Overload * to define the matrix-vector multiplication using the matrix type
   INTERFACE OPERATOR(*)
      MODULE PROCEDURE RMATVEC, CMATVEC
   END INTERFACE
! Overload / to define the preconditioning operation using the matrix type
   INTERFACE OPERATOR(/)
      MODULE PROCEDURE RPRECON, CPRECON
   END INTERFACE

CONTAINS

   FUNCTION CMATVEC( A, V ) RESULT(W)
      TYPE(MATRIX), INTENT(IN)          :: A
      COMPLEX(KIND=CP), INTENT(IN)      :: V(:)
      COMPLEX(KIND=CP)                  :: W(SIZE(V))

! Add declarations and statements for the complex matrix-vector multiplication

   END FUNCTION CMATVEC

   FUNCTION RMATVEC( A, V ) RESULT(W)
      TYPE(MATRIX), INTENT(IN)          :: A
      REAL(KIND=RP), INTENT(IN)         :: V(:)
      REAL(KIND=RP)                     :: W(SIZE(V))

! Add declarations and statements for the real matrix-vector multiplication

   END FUNCTION RMATVEC

   FUNCTION CPRECON( A, V ) RESULT(W)
      TYPE(MATRIX), INTENT(IN)          :: A
      COMPLEX(KIND=CP), INTENT(IN)      :: V(:)
      COMPLEX(KIND=CP)                  :: W(SIZE(V))

! Add declarations and statements for the complex preconditioning operation

   END FUNCTION CPRECON

   FUNCTION RPRECON( A, V ) RESULT(W)
      TYPE(MATRIX), INTENT(IN)          :: A
      REAL(KIND=RP), INTENT(IN)         :: V(:)
      REAL(KIND=RP)                     :: W(SIZE(V))

! Add declarations and statements for the real preconditioning operation

   END FUNCTION RPRECON

END MODULE MATRIX_MODULE
```

#### Calling the IDR algorithms
With the MATRIX_MODULE available, the routines in the IDRS_MODULE can be used. The module IDRS_MODULE is at the heart of the package. It contains the four IDR-algorithms: IDRS, QMRIDR, MSIDRS and MSQMRIDR. IDRS and QMRIDR solve the equation
```math
  AP^{-1}y = b ~~~~ x = P^{-1}y,
```
with $A$ the system matrix, $b$ the known right-hand side vector, $x$ the solution and $P$ the preconditioner. The system is iteratively solved until the norm of the residual $b-Ax^k$ after $k$ iterations satisfies
```math
     \|b-Ax^k\| < \|b\| \epsilon
```
with $\epsilon$ the required tolerance, or until $k$ reaches a maximum allowed number of iterations.


MSIDRS and MSQMRIDR solve the sequence of shifted equations
```math
  (AP^{-1} - \sigma ) y = b ~~~~ x = P^{-1}y,
```
for a number of shifts $\sigma$. Here $I$ is the identity matrix, and $P$ should be viewed as the shift matrix, rather than the preconditioner. These systems are iteratively solved until the norms of the residuals satisfy
```math
     \|b-(A-\sigma P)x^k\|/\|b\| < \epsilon
```
or until $k$ exceeds the maximum number of iterations that is allowed.
To make the four IDR functions available, add the statement  
```
use idrs_module
```
to the program unit that calls the functions. The functions are called as follows:

_Function IDRS_
```
x = IDRS( A, b, s, M1, tolerance, maximum_iterations, variant, flag, relres, iterations,  &
          x0, U0, omega, resvec, H )
```
The result vector x is a real(kind=rp) or complex(kind=cp) assumed shape array of dimension n, with n the local problem size, i.e. the number of unknows on a processor. The parameters are as follows:

Parameter | Type | Meaning
-- | -- | --
A | type(matrix), required, input | System matrix
b | real(kind=rp) or complex(kind=cp), required, assumed shape array of size n | Right-hand-side vector
s | integer > 0, required, input | Size of shadow space
M1 | type(matrix), optional, input | Preconditioner
tolerance | real(kind=rp), optional, input, default: square root of relative machine precision | Termination criterion
maximum_iterations | integer, optional, input, default: min(2*n,1000) | Maximum number of iterations
variant | integer, optional, input, default: 1 | Variant = 1: idrs, 2: bicgstab
flag | integer, optional, output | flag=0: normal termination<br/>flag=1: maximum iterations reached<br/>flag=2: accuracy above tolerance<br/>flag=3: break down
relres | real(kind=rp), optional, output | Relative residual norm
iterations | integer, optional, output | Number of iterations to converge
x0 | real(kind=rp) or complex(kind=cp), optional, input, assumed shape array of size n | Initial guess
U0 | real(kind=rp) or complex(kind=cp), optional, input, assumed shape array of size n*s | Initial search space. 
omega | real(kind=rp)   or complex(kind=cp), optional, input, assumed shape array of size n_omega | User specified values for omega. 
resvec | real(kind=rp), assumed shape array of size maximum_iterations+1, optional, output | Residual norm for every iteration
H | real(kind=rp) or complex(kind=cp), optional, output, assumed shape array of size (nritz+1)*nritz, with nritz the number of wanted ritz values. | Hessenberg matrix whose eigenvalues are the ritz values

**Table 1: Parameter list IDRS**


_Function QMRIDR_
```
x = QMRIDR( A, b, s, M1, tolerance, maximum_iterations, variant, flag, relres, iterations, &
            inner_s, inner_tolerance, inner_iterations, x0, omega, resvec )
```
The result vector x is a real(kind=rp) or complex(kind=cp) assumed shape array of dimension n, with n the problem size. The parameters are as follows:

Parameter | Type | Meaning
-- | -- | --
A | type(matrix), required, input | System matrix
b | real(kind=rp) or complex(kind=cp), required, assumed shape array of   size n | Right-hand-side vector
s | integer > 0, required, input | Size of shadow space
M1 | type(matrix), optional, input | Preconditioner
tolerance | real(kind=rp), optional, input, default: square root of relative machine precision | Termination criterion
maximum_iterations | integer, optional, input, default: min(2*n,1000) | Maximum number of iterations
variant | integer, optional, input, default: 1 | Variant = 1: qmridr, 2: qmrcgstab
flag | integer, optional, output | flag=0: normal termination<br/>flag=1: maximum iterations reached<br/>flag=2: accuracy above tolerance<br/>flag=3: break down
relres | real(kind=rp), optional, output | Relative residual norm
iterations | integer, optional, output | Number of iterations to converge
inner_s | integer, optional, input | Parameter s for inner iterations. Default: inner_s = 4
inner_tolerance | real(kind=rp), optional, input | Tolerance for inner iterations. Default: inner_tolerance = 1.e-1
inner_iterations | integer, optional, input | Maximum number of inner iterations. Default: inner_iterations = 0
x0 | real(kind=rp) or complex(kind=cp), optional, input, assumed shape   array of size n | Initial guess
omega | real(kind=rp)   or complex(kind=cp), optional, input, assumed shape array of size n_omega | User specified values for omega. 
resvec | real(kind=rp), assumed shape array of size maximum_iterations+1, optional, output | Residual norm for every iteration

**Table 2: Parameter list QMRIDR**


_Function MSIDRS_
```
x = MSIDRS( A, b, sigma, s, M1, tolerance, maximum_iterations, variant, flag, relres, iterations,  &
            omega, resvec, colfac )
```
The result vector x is a real(kind=rp) or complex(kind=cp) assumed shape array of dimension n x n_sigma, with n the problem size, and n_sigma the number of shifts. The parameters are as follows:

Parameter | Type | Meaning
-- | -- | --
A | type(matrix), required, input | System matrix
b | real(kind=rp) or complex(kind=cp), required, assumed shape array of size n | Right-hand-side vector
sigma | real(kind=rp) or complex(kind=cp), required, assumed shape array of size n_sigma | The shifts
s | integer > 0, required, input | Size of shadow space
M1 | type(matrix), optional, input | Preconditioner
tolerance | real(kind=rp), optional, input, default: square root of relative machine precision | Termination criterion
maximum_iterations | integer, optional, input, default: min(2*n,1000) | Maximum number of iterations
variant | integer, optional, input, default: 1 | Variant = 1: idrs, 2: bicgstab
flag | integer, optional, output | flag=0: normal termination<br/>flag=1: maximum iterations reached<br/>flag=2: accuracy above tolerance<br/>flag=3: break down
relres | real(kind=rp), optional, output | Relative residual norm
iterations | integer, optional, output | Number of iterations to converge
omega | real(kind=rp)   or complex(kind=cp), optional, input, assumed shape array of size n_omega | User specified values for omega. 
resvec | real(kind=rp), assumed shape array of size maximum_iterations+1, optional, output | Residual norm for every iteration
colfac | real(kind=rp)   or complex(kind=cp), optional, output | Only for internal use

**Table 3: Parameter list MSIDRS**


_Function MSQMRIDR_
```
x = MSQMRIDR( A, b, sigma, s, M1, tolerance, maximum_iterations, variant, flag, relres, iterations, &
              inner_s, inner_tolerance, inner_iterations, omega, resvec )
```
The result vector x is a real(kind=rp) or complex(kind=cp) assumed shape array of dimension n x n_sigma, with n the problem size and n_sigma the number of shifts. The parameters are as follows:

Parameter | Type | Meaning
-- | -- | --
A | type(matrix), required, input | System matrix
b | real(kind=rp) or complex(kind=cp), required, assumed shape array of   size n | Right-hand-side vector
sigma | real(kind=rp) or complex(kind=cp), required, assumed shape array of size n_sigma | The shifts
s | integer > 0, required, input | Size of shadow space
M1 | type(matrix), optional, input | Preconditioner
tolerance | real(kind=rp), optional, input, default: square root of relative machine precision | Termination criterion
maximum_iterations | integer, optional, input, default: min(2*n,1000) | Maximum number of iterations
variant | integer, optional, input, default: 1 | Variant = 1: msqmridr, 2: msqmrcgstab
flag | integer, optional, output | flag=0: normal termination<br/>flag=1: maximum iterations reached<br/>flag=2: accuracy above tolerance<br/>flag=3: break down
relres | real(kind=rp), optional, output | Relative residual norm
iterations | integer, optional, output | Number of iterations to converge
inner_s | integer, optional, input | Parameter s for inner iterations. Default: inner_s = 4
inner_tolerance | real(kind=rp), optional, input | Tolerance for inner iterations. Default: inner_tolerance = 1.e-1
inner_iterations | integer, optional, input | Maximum number of inner iterations. Default: inner_iterations = 0
omega | real(kind=rp)   or complex(kind=cp), optional, input, assumed shape array of size n_omega | User specified values for omega. 
resvec | real(kind=rp), assumed shape array of size maximum_iterations+1, optional, output | Residual norm for every iteration

**Table 4: Parameter list MSQMRIDR**

### Using the full functionality
To use the full functionality, all modules in the directory **MODULES** are needed.

#### Structure of the systems

The package can be used to solve the following systems:

_Single shift:_

```math
  (K + \tau C + \tau^2 M)P^{-1}y_j = b_j ~~~~ x_j = P^{-1}y_j, j=1,N_{rhs},
```
and
```math
  (K - \tau M)P^{-1}y_j = b_j ~~~~ x_j = P^{-1}y_j, j=1,N_{rhs},
```
in which $K$, $C$, and $M$ are the stiffness matrix, damping matrix and mass matrix, respectively.  Here, $\tau$ is the single shift parameter. The number of right-hand-side vectors is $N_{rhs}$. The preconditioner $P$ is setup once for all the systems. Next, the $N_{rhs}$ systems are solved one be one by either IDRS or QMRIDR, with the solution of the previous system as initial guess.

_Multi shift:_

```math
  (K + \sigma_i C + \sigma_i^2 M)P^{-1}y_{i,j} = b_j ~~~~ x_{i,j} = P^{-1}y_{i,j}, ~~~~~ i=1,N_{\sigma}, ~~ j=1,N_{rhs},
```
and
```math
  (K - \sigma_i M)P^{-1}y_{i,j} = b_j ~~~~ x_{i,j} = P^{-1}y_{i,j}, ~~~~~ i=1,N_{\sigma}, ~~ j=1,N_{rhs},
```
Here, the $\sigma_i$ are the shift parameters. The preconditioner $P$ is setup once for all the systems. Next, the $N_{rhs}$ systems are solved one be one by multi-shift methods MSIDRS or MSQMRIDR. 

#### The preconditioners
The preconditioners that are included in the package are all suited to be combined with the multi-shift solvers. First, the multishift problems as given in the previous section should first be cast into a standard shifted problem, e.g.
```math
  (K-\sigma M)x = b ~~\rightarrow~~ (KM^{-1}-\sigma I)y = b ~~~~ x = M^{-1}y ~~,
```
which has the desired form 
```math
  (A-\hat{\sigma} I)y = b ~~.
```
To precondition the above problem we require that the shifted preconditioned system can be written as a shifted preconditioned system, this is the preconditioner should have the property
```math
  (A-\sigma I)P_\sigma^{-1}\hat{y} = b ~~\leftrightarrow ~~ (AP^{-1}-\hat{\sigma} I)\hat{y} = b,  ~~~~~ y = P_\sigma^{-1}\hat{y}
```
To the best of our knowledge only three preconditioners with this property exist:
* _Shift-and-invert preconditioners_: The preconditioner is defined by $P = (K + \eta C + \eta^2 M)$, with $\eta$ the shift parameter for the preconditioner. Clearly, in the single shift case, $\eta=\tau$ yields a preconditioner that is equal to the system matrix and convergence will occur in one iteration. The disadvantage is that this requires a complete LU decomposition of the system matrix which is not suited for large scale systems. The situation is different in the multi-shift case. In this case one $P$ is used with a shift $\eta$ that chosen such that the preconditioner $P$ is effective for a range of shifts $\sigma_i$. 
* _Polynomial preconditioners_: Polynomial preconditioners are polynomials in the (possibly preconditioned) system matrix that yield an approximation for the inverse of the (preconditioned) system matrix. Polynomials preconditioners that are implemented are based on Chebyshev or Neumann polynomials.
* _Spectral deflation preconditioners_: These preconditioners project out a deflation subspace. For multishift problems this has to be an invariant subspace. The package contains (experimental) IDR-based routines to compute such a subspace, but these are not very stable, which may lead to inaccurate results. This problem does not exist for standard problems, since for these problems any well defined deflation space can be used. 

The three preconditioners can be combined. Moreover, polynomial preconditioners and deflation preconditioners only require matrix-vector multiplications to construct and apply them. The shift-and-invert preconditioner needs an LU decomposition to be constructed. Routines to do this are included in the package for the four standard formats.

#### Calling the solvers

_Function IDRS\_DRIVER_
```
x = idrs_driver( K, b, sigma, M, C, P, center, foci, seed, shift, V )
```

Argument | Description | Type / Dimensions | Required | Default / Notes
-- | -- | -- | -- | --
K | Stiffness matrix. | User-defined type user_matrix. | Yes |  
b | Right-hand-side vector(s). | 1D, 2D, or 3D real or complex array. | Yes | Dimensions depend on the problem type.
  | For standard single-RHS or multishift single-RHS problems. | 1D array of length N (number of local equations on the processor). |   |  
  | For multiple-RHS problems. | 2D array. |   |  
  | For multishift multiple-RHS problems. | 3D array b(N,N_sigma,N_rhs). |   |  
sigma | Shifts of the multishift problem. | Real or complex array of length equal to the number of shifts. | No | If present, a multishift solver will be used.
M | Mass matrix or preconditioning matrix. | User-defined type user_matrix. | No | Defaults to I (identity matrix).
C | Damping matrix. | User-defined type user_matrix. | No | Defaults to 0.
P | Preconditioner. | User-defined type user_matrix. | No | Defaults to I (identity matrix).
center | Center around the spectrum of the preconditioned system matrix. | Complex scalar complex(kind=cp) or real scalar real(kind=rp). | No | Will be estimated if not specified.
foci | Foci of the ellipse around the spectrum of the preconditioned system matrix. | Complex or scalar array of dimension 2. | No | Will be estimated if not specified.
seed | Seed shift to the system. | Complex scalar complex(kind=cp) or real scalar real(kind=rp). | No | Defaults to the average of sigma.
shift | Shift for the shift-and-invert preconditioner. | Complex scalar complex(kind=cp) or real scalar real(kind=rp). | No | Defaults to 0.
V | Deflation space. | Complex complex(kind=cp) or real real(kind=rp) array of dimension N × N_deflation, where N_deflation is the number of deflation vectors. | No |  

</div></div><p><span><span><strong>Note:</strong></span></span><span> I preserved the original wording of the technical descriptions, including </span><code><span>foci</span></code><span>'s scalar/array specification, which may be worth double-checking in the source documentation.</span></p><p><span>If you'd like, I can also provide this as a </span><span><span><strong>compact Markdown table suitable for a Fortran API reference or README</strong></span></span><span>.</span></p></div></div></div>

#### Running the program, command line parameters
Option | Description | Default value
-- | -- | --
Solution methods |   |  
-idrs | Use IDR(s) as the solution method. Requires (s > 0). | Enabled, s = 4
-bicgstab | Use BiCGSTAB as the solution method. | Disabled
-qmridr | Use QMRIDR as the solution method. | Disabled
-idreig | Use IDR(s) as the solution method for eigenvalue problems. Requires (s > 0). | s = 4
-bilanczos | Use Bi-Lanczos as the solution method. | Disabled
Convergence control |   |  
-maxit | Maximum number of iterations. | 1000
-tol | Convergence tolerance. Stop when the relative residual satisfies (\|r\|/\|b\| < \text{tol}). | 1e-6
Inner iterations |   |  
-in_s | Parameter (s) for inner IDR(s) iterations when QMRIDR is used as the outer method. | 1
-in_it | Maximum number of inner iterations. Only applicable to (MS)QMRIDR. | 0
-in_tol | Convergence tolerance for inner iterations. | 1e-1
Recycling and deflation |   |  
-recycle | Construct a recycle space of dimension (s). | Disabled (no recycling)
-omega | Use Ritz values as the parameter (\omega). | n_omega = 0
-deflate | Construct a spectral deflation space of dimension n_deflate. | n_deflate = 0
Preconditioning |   |  
-chebyshev | Enable a Chebyshev polynomial preconditioner. Requires the polynomial degree as an additional parameter. | degree = 0
-neumann | Enable a Neumann polynomial preconditioner. Requires the polynomial degree as an additional parameter. | degree = 0
-hessenberg | Enable a Hessenberg preconditioner. Requires the polynomial degree as an additional parameter. | degree = 0
-lu | Enable a shift-and-invert preconditioner based on LU factorization. | .false.
Ritz values |   |  
-ritz | Number of Ritz values to compute for determining the parameter of the polynomial preconditioner (PP). | 32
Visualization |   |  
-plot | Plot convergence history and/or Ritz values to the screen. Requires gnuplot. Options: ritz, conv, or all. | none
-gif | Same functionality as -plot, but saves the plots as GIF files. | Disabled
-jpeg | Same functionality as -plot, but saves the plots as JPEG files. | Disabled
