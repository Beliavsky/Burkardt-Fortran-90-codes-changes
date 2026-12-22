# Corrections to John Burkardt's Fortran 90 codes

This repository is a copy of [Burkardt-Fortran-90-codes](https://github.com/Beliavsky/Burkardt-Fortran-90-codes), an archive of [John Burkardt's Fortran 90 codes](https://people.sc.fsu.edu/~jburkardt/f_src/f_src.html), with corrections of bugs found by running the test programs. The archive itself is unchanged; this repository starts from its commit 76692c2 (20 February 2025) and adds 94 commits, one for each correction, so each can be read, tried and taken on its own.

- All the changes at once: [`76692c2...50c937e`](../../compare/76692c2...50c937e)
- One change: the commit links below, or `git show HASH`
- To apply one to another copy of the codes: `git format-patch -1 HASH`, then `git am` or `patch -p1`

Only the directories needed are kept: the 110 codes with corrections, each with its test program (`foo` and `foo_test`), and 9 more that those test programs use (`rkf45`, `test_interp`, `test_interp_2d`, `test_interp_nd`, `test_lls`, `test_triangulation`, `timestamp`, `toms886`, `toms886_test`), 229 directories in all, so each test program here builds from this repository alone; the script `foo_test.sh` in a test directory names the libraries it links with. The other directories of the archive have no changes; they are removed in commit [d92848a](../../commit/d92848a) and remain in the history.

The changes are kept as small as possible and in the style of the code around them: no modules, INTENT or other rewriting, only what each correction needs. Where a library has several copies of a routine (in other libraries or in test programs), all the copies are corrected in the same commit.

## How the bugs were found

Each test program (`NAME_test.f90` with the libraries it uses, about 850 programs) was built and run with:

- gfortran, with `-fcheck=all -ftrapv -finit-real=snan -ffpe-trap=invalid`, which stops at an array index out of bounds, an INTEGER overflow, or a REAL used before it is set;
- [sfort](https://github.com/Beliavsky/sfort), a Fortran interpreter whose run-time checks also find variables used before they are set, calls whose arguments do not match the procedure, and similar errors; its output was compared with gfortran's.

Every change was checked by building and running the programs that use the changed files with both, and by comparing gfortran's output before and after the change: it differs only where the old output was wrong.

Each explanation cites the rule of the Fortran 2018 standard (ISO/IEC 1539-1:2018) that the code broke.

## The corrections

About 850 test programs were run. They led to 95 corrections, which change 110 codes: a routine copied into several codes is corrected in all of them at once (dsvdc in eight, for example). By severity:

| Severity | Meaning | Number |
|---|---|---|
| 1 | Wrong results, or a program that fails | 36 |
| 2 | Works only by luck, or does not build with some compilers | 23 |
| 3 | Not standard Fortran, but works with today's compilers | 36 |

### 1. Wrong results, or a program that fails

The program prints wrong values, stops with an error, or does not compile.

- **disk_rule_test: do not overwrite the table of exact integrals** ([4a733a5](../../commit/4a733a5); disk_rule_test)

  TEST01 called disk01_monomial_integral ( e, exact ) in its loop: the exact integrals over the unit disk, a scalar, stored over exact(1), the first of the table of exact integrals for the disk of center (1,2) and radius 3. The first line printed I(f) = 3.14159 instead of 28.2743. The call is a leftover: the table already holds the values. (Also an array passed for a scalar dummy, F2018 15.5.2.4.) Found by sfort, which rejects the call.

- **asa006_test, asa007_test: check IFAULT before using the factor** ([19a0a18](../../commit/19a0a18); asa006_test, asa007_test)

  For the Hilbert matrices of order 11 and up, CHOLESKY, SUBCHL and SYMINV return with IFAULT = 2 (not positive definite to working precision), leaving the rest of U (or C) unset; the tests ignored IFAULT and printed RMS errors computed from those unset elements, different in each run. They now print IFAULT and go on to the next order. (A variable must be defined when it is referenced, F2018 19.6.6.) Found by sfort ("u(66) is used before it is defined"); gfortran -finit-real=snan -ffpe-trap=invalid also stops there.

- **kmeans_test: start every point unassigned, cluster(1:point_num) = 0** ([9d251c8](../../commit/9d251c8); kmeans_test)

  Each of the 16 tests set cluster(1:cluster_num) = 0, the first CLUSTER_NUM entries of the POINT_NUM-element array CLUSTER, where the routines' documentation asks for all entries set to 0. HMEANS_01, HMEANS_02, HMEANS_W_01 and HMEANS_W_02 read every entry: the points after the first CLUSTER_NUM started in whatever cluster the memory held, so the clusterings could vary from run to run. (The KMEANS routines set every entry before reading it; for them the change does nothing.) Found by sfort ("cluster(6) is used before it is defined").

- **geometry: give circle_lune_area_by_height_2d and triangle_orthocenter_2d their output arguments; initialize STRING in string_2d** ([148355e](../../commit/148355e); geometry)

  circle_lune_area_by_height_2d ( r, h ) computed AREA, documented as an output, but did not have it as an argument; geometry_test called it with three arguments and printed an AREA never set. triangle_orthocenter_2d ( t, pc ) likewise lacked its documented output FLAG, which geometry_test passes. Both now have the argument (no other program calls them). In string_2d, 'string(1:nvec) = nvec + i' used I before it had a value; the comment says each segment starts alone, so string(i) = nvec + i. (A reference must have an actual argument for each dummy and no more, F2018 15.5.2.2; a variable must be defined when referenced, 19.6.6.) Found by sfort.

- **cvt_triangulation: call p00_sample and p00_sample_h1 with the arguments they take** ([c536047](../../commit/c536047); cvt_triangulation)

  test_triangulation's P00_SAMPLE ( test, m, n, point ) and P00_SAMPLE_H1 ( test, m, n, h, point ) use RANDOM_NUMBER and take no SEED, but cvt_triangulation passed SEED before the output array: the routines stored their points in SEED and the following memory, and POINT and SAMPLE kept whatever they held. SEED is dropped from the nine calls. Found by sfort ("too many arguments").

- **r8lt_test: call r8lt_sl and r8lt_slt with the arguments they take** ([de79235](../../commit/de79235); r8lt_test)

  R8LT_SL ( n, a, b ) and R8LT_SLT ( n, a, b ) overwrite B with the solution, but the tests called them with a fourth argument X, the solution, and printed X: the exact solution they had put there, not what the routines computed. The tests now copy B to X after the call. Found by sfort ("too many arguments").

- **graph_arc: graph_arc_example_diamond has no NNODE argument; graph_arc_euler_circ keeps IWORK between calls** ([3067ced](../../commit/3067ced); graph_arc, graph_arc_test)

  graph_arc_test called graph_arc_example_diamond with an NNODE argument the routine no longer has (its documentation still listed it), so X, Y and Z were shifted by one argument and NNODE was printed unset; the calls drop NNODE and set it to 10, and the documentation drops it. graph_arc_euler_circ, which returns after each circuit and is called again for the next, kept IWORK, read on the next call by graph_arc_euler_circ_cand, in an automatic array, whose values are lost on return; it is now a saved allocatable array, allocated when the search starts. (A local variable without SAVE becomes undefined on return, F2018 19.6.6.) Found by sfort.

- **test_matrix, subset_test, r8sr_test: calls with the arguments the routines take** ([02b3b93](../../commit/02b3b93); r8sr_test, subset_test, test_matrix)

  kershawtri_determinant ( n, x ) computed DETERM, documented as its output, without returning it; test_matrix_test called it with three arguments and printed DETERM1, never set. It now has the argument (no other caller). subset_test called dec_add with an IERROR argument and perm1_next2 with work arrays IACTIV and IDIR that the routines no longer have (perm1_next2 now keeps them itself): the arguments after them went to the wrong dummies, so perm1_next2 stored the inverse permutation in IACTIV. r8sr_test passed a SEED to r8sr_zeros, which takes none (harmless). Found by sfort ("too many arguments").

- **subset: size AS and AC from the inputs in comp_to_ksub, compnz_to_ksub, ksub_to_comp, ksub_to_compnz; handle one part and the empty subset** ([963c629](../../commit/963c629); subset)

  comp_to_ksub ( nc, kc, ac, ns, ks, as ) declared its output array as AS(KS), with KS another output, not yet set on entry: the array's size came from whatever KS held, and gfortran -fcheck=all stops on as(1) above the upper bound 0. AS is now AS(KC-1), the size the routine gives KS; likewise AC(KS+1) for AC(KC) in ksub_to_comp and ksub_to_compnz, and compnz_to_ksub. The forward routines also stored AS(1) for a composition of one part (KC = 1, so AS has no elements), and the inverse routines read AS(1) and AS(KS) for the empty subset (KS = 0); AS(1) is now set only when KS >= 1, and for KS = 0 the inverse routines return the one part AC(1) = NC. (A specification expression may not reference a variable that is undefined on entry, F2018 10.1.11; 9.5.3.3.) Found by sfort ("ks is used before it is defined") and gfortran -fcheck=all; the edge cases by an independent review.

- **test_matrix: ortega_eigenvalues does not read LAMBDA before setting it** ([54aad0a](../../commit/54aad0a); test_matrix)

  ortega_eigenvalues passed lambda(1), its output, to r8_fake_use, which compares it with itself, before giving LAMBDA a value. The call (a way of avoiding warnings about unused arguments) is dropped; LAMBDA is set on the next line. Its documentation called LAMBDA 'the determinant'; it now says 'the eigenvalues'. (A variable must be defined when it is referenced, F2018 19.6.6.) Found by sfort ("lambda(1) is used before it is defined").

- **chrpak_test: run s_tab_blanks_test, count the characters of chrpak_test.f90, swap the bytes of REALs with TRANSFER** ([58e8803](../../commit/58e8803); chrpak_test)

  The main program called the library's s_tab_blanks ( ) without its argument instead of the test s_tab_blanks_test ( ), which never ran. ch_count_file_add_test counted the characters of chrpak_prb.f90, the test's old name; ch_count_file_add now stops when it cannot open the file, so the program ended there (exit 1) and the tests after it never ran. TEST049 passed the REAL TEMP to i4_byte_swap's INTEGER IWORD; it now swaps an INTEGER holding TEMP's bits, with TRANSFER. (F2018 15.5.2.2 and 15.5.2.4.) Found by gfortran compiling the library and the test as one file.

- **sgmga_index_test: give the Jacobi and generalized Hermite rules their parameters** ([016324e](../../commit/016324e); sgmga_test)

  Two cases set NP, the number of parameters of each rule, to (/ 0, 0 /), allocated P(1:0) and then stored into P(1) and P(2): past the end of an empty array, and the rules (9, Jacobi; 6, generalized Hermite) got no parameters. sgmga_point_test, sgmga_weight_test and the others use (/ 0, 2 /) and (/ 1, 0 /) for the same rules, as here now. Found by sfort and gfortran -fcheck=all ("index 1 of array p above upper bound of 0").

- **sgmga_vcn_coef_test: importance(1:dim_num), not importance(1:dim)** ([3f1d986](../../commit/3f1d986); sgmga_test)

  The second case stored (/ 2.0, 1.0 /) into importance(1:dim), DIM being a variable left at 3 by the loop before, not DIM_NUM = 2: an assignment of two values to three elements, the third past the end of IMPORTANCE. Found by sfort and gfortran -fcheck=all ("index 3 of array importance outside of expected range").

- **quadpack: dqwgts returns REAL(8), as its callers expect** ([3c10929](../../commit/3c10929); quadpack)

  dqwgts, the weight function of dqawse's algebraic-logarithmic weights, was declared 'real dqwgts' (REAL(4)) while dqc25s declares it REAL(8) and everything else in it is REAL(8). dqc25s then read the wrong values for the weights: quadpack_test's dqawse test printed the integral -0.0816452 (error -0.108) instead of -0.189274 (error -1.6E-6), with IER = 0 either way. gfortran 17 refuses to build the file ("Type mismatch passing global function dqwgts (REAL(4)/REAL(8))"); gfortran 14.2 accepts it. (F2018 15.4.3.4.) Found by sfort ("returns REAL(4), not REAL(8)").

- **l4lib_test: use the function i4_to_l4 as a function** ([b18932e](../../commit/b18932e); l4lib_test)

  i4_to_l4_test did 'call i4_to_l4 ( i4, l4 )', but I4_TO_L4 ( I4 ) is a LOGICAL function: L4 was never set by the call, and the test printed 0 T where I4_TO_L4 gives F. It now declares the function and assigns its value. (A function must be referenced as a function, F2018 15.5.1.) Found by sfort ("i4_to_l4 is a function; use it in an expression, not with CALL").

- **pyramid_grid_test: write the INTEGERs N and NG as INTEGERs, not with r8_print** ([f893be0](../../commit/f893be0); pyramid_grid_test)

  test02 and test03 passed the INTEGERs N and NG to r8_print, which takes a REAL(8): it printed the bits of the INTEGER and the next four bytes as a REAL, "Grid parameter N: -0.538161+182" for N = 4. They are now written with (a,2x,i8). (F2018 15.5.2.4.) Found by sfort ("must be REAL(8), not INTEGER(4)").

- **r8gd_test: set the diagonal offsets before calling r8gd_dif2** ([56cf233](../../commit/56cf233); r8gd_test)

  r8gd_dif2_test passed OFFSET, an input naming the stored diagonals, to r8gd_dif2 without setting it; with whatever the memory held (zeros, often) no diagonal matched -1, 0 or 1 and the test printed a zero matrix. It now sets OFFSET = (/ -1, 0, 1 /) and prints the second difference matrix. (F2018 19.6.6.) Found by sfort ("offset(1) is used before it is defined").

- **tetrahedron_keast_rule_test: print ORDER_NUM, not the unset ORDER** ([8d83660](../../commit/8d83660); tetrahedron_keast_rule_test)

  test04 printed 'Order = ', ORDER, a loop variable not yet set, instead of ORDER_NUM, the order of the rule just computed: the line showed whatever the memory held. (F2018 19.6.6.) Found by sfort ("order is used before it is defined").

- **walker_sample: normalize_test and walker_build_test set every entry of X they print** ([da2a552](../../commit/da2a552); walker_sample)

  normalize_test allocated X(0:N+2) and filled X(1:N+2), but normalize takes X(0:N+1), "a vector of length N+2" as the test says, so X(0), never set, was printed (normalize itself uses only X(1:N)); it now allocates and fills X(0:N+1). walker_build_test printed X(0) and X(N+1), never set ("ignore first and last entries"); they are now 0, as walker_sampler_test already does. The runs printed different values each time. (F2018 19.6.6.) Found by sfort ("a(1) is used before it is defined").

- **fem1d_pmethod: set NPRINT before printing it** ([68cf462](../../commit/68cf462); fem1d_pmethod)

  The main program wrote 'Number of points to be used for output = ', NPRINT forty lines before setting NPRINT = 10, so the line showed whatever the memory held. The assignment is moved before the WRITE. (F2018 19.6.6.) Found by sfort ("nprint is used before it is defined").

- **polyominoes: size Q in polyomino_condense from the input dimensions** ([ad62017](../../commit/ad62017); polyominoes)

  polyomino_condense ( mp, np, p, mq, nq, q ) declared its output Q(MQ*NQ), MQ and NQ being outputs not yet set on entry, so Q's size came from whatever they held; gfortran -fcheck=all aborts. Q is now Q(MP*NP), the most the condensed polyomino can need and the size the caller passes; the routine sets its first MQ*NQ entries. The documentation now says Q(MP*NP). (A specification expression may not reference a variable undefined on entry, F2018 10.1.11.) Found by sfort ("mq is used before it is defined") and gfortran -fcheck=all.

- **divdif_test: test02 starts the error sum at 0 for each table size** ([fe9610d](../../commit/fe9610d); divdif_test)

  test02 accumulated ERR, the error of the difference table for NTAB points, without setting it to 0, first or for each NTAB: the first value was undefined and each later one included the errors of all the smaller tables (7.41, 4.26, ... instead of the error of each table). It now resets ERR before each table, as test09, test11, test13 and test15 do. (F2018 19.6.6.) Found by sfort ("err is used before it is defined").

- **test_zero_test: give newton and secant the problem's interval** ([78be54b](../../commit/78be54b); test_zero_test)

  The test got each problem's interval with p00_range ( prob, range ) but passed XMIN and XMAX, never set, to newton and secant, which stop when an iterate leaves [XMIN,XMAX]. With the zeros the memory usually held, both methods quit after the first step for most problems; they now run within each problem's interval, and many more converge (742 lines of the output change; some iterates still leave the interval, as the test reports). XMIN and XMAX are now RANGE(1) and RANGE(2). (F2018 19.6.6.) Found by sfort ("xmin is used before it is defined").

- **Write INTEGERs with I edit descriptors, not A (ellipsoid_grid_test, fem_to_tec, ps_lg_align, spaeth2, sphere_triangle_quad_test)** ([3ebf7d6](../../commit/3ebf7d6); ellipsoid_grid_test, fem_to_tec, ps_lg_align, spaeth2, sphere_triangle_quad_test)

  Nine WRITEs had the format '(a)' for a list of a string and an INTEGER, as in write ( *, '(a)' ) '  We use N = ', n: the format is used again for the INTEGER, and gfortran writes its four bytes as characters (control characters, here, enough for grep to call ellipsoid_grid_test's output binary). They now use '(a,i8)' or '(a,i8,a)'. (An A edit descriptor needs a CHARACTER item, F2018 13.7.4.) Found by sfort (ellipsoid_grid_test, ps_lg_align) and a search for the same pattern.

- **pppack: difequ's initial guess has both breakpoints; knots sizes T from its inputs** ([7588f5e](../../commit/7588f5e); pppack)

  difequ (mode 1) sets the Newton iteration's initial guess UN(X) = X*X-1 as a polynomial on one interval, L = 1, but set only BREAK(1) = 0 and not BREAK(2), the right end. With BREAK(2) as the common block held it (0), interv found no interval for X in [0,1] and returned 0, so ppvalu read BREAK(0) and COEF(:,0): the iteration started from garbage, and pppack_test's test of colloc ran to the iteration limit (11) without converging. With BREAK(2) = 1 it converges in 5 iterations. knots declared T(N+KPM), N being an output not yet set on entry; it is now T(L*(KPM-M)+M+KPM). (F2018 9.5.3.3, 10.1.11, 19.6.6.) Found by sfort and gfortran -fcheck=all ("index 0 of array break below lower bound of 1").

- **condition, nearest_interp_1d_test, vandermonde_interp_1d_test: calls that match r8lib** ([a6340a5](../../commit/a6340a5); condition, nearest_interp_1d_test, vandermonde_interp_1d_test)

  These are built with r8lib (as condition_test.sh does), but called routines with the interfaces of an older r8lib, so they did not compile. nearest_interp_1d_test and vandermonde_interp_1d_test CALLed r8vec_min and r8vec_max, which in r8lib are functions; they now assign xmin = r8vec_min ( nd, xd ) and declare the functions. condition_sample1 called r8vec_uniform_unit ( n, seed, x ); r8lib's is r8vec_uniform_unit ( m, w ), which uses the RANDOM_NUMBER intrinsic, so the call drops SEED and the now-unused SEED is removed. (F2018 15.5.1.) Found by sfort and gfortran ("too many arguments"; "r8vec_min is a function").

- **quadrature_least_squares_test: r8vec_uniform_ab called as in r8lib** ([0946e68](../../commit/0946e68); quadrature_least_squares_test)

  test02 called r8vec_uniform_ab ( n, a, b, seed, x ), the interface of an older r8lib; the r8lib it is built with (quadrature_least_squares_test.sh) has r8vec_uniform_ab ( n, a, b, r ), using the RANDOM_NUMBER intrinsic, so the program did not compile. The call drops SEED, and the now-unused SEED is removed. (F2018 15.5.1.) Found by sfort and gfortran ("too many arguments").

- **combo_test: subset_distance_test passes DISTANCE** ([0058812](../../commit/0058812); combo_test)

  subset_distance_test called subset_distance ( n, s1, s2 ) without its output argument DIST, then printed DISTANCE, never set: the program crashed there (gfortran: segmentation fault), so none of the tests after it ran. It now calls subset_distance ( n, s1, s2, distance ). (F2018 15.5.1.) Found by gfortran -fcheck=all and a backtrace.

- **combo: npart_table sets P(0,1:NPART) to 0** ([75d170e](../../commit/75d170e); combo)

  npart_table documents P(0:NMAX,0:NPART) as output, P(I,J) being the number of partitions of I into J parts, but set only P(0,0) of row 0; npart_table_test prints row 0, so it printed undefined values. P(0,J) is 0 for J >= 1. (F2018 19.6.6.) Found by sfort ("array element p(0,1) is used before it is defined").

- **continued_fraction: the INTEGER tests stop before their convergents overflow** ([eee4e6f](../../commit/eee4e6f); continued_fraction)

  i4cf_evaluate_test, i4scf_evaluate_test and r8_to_i4scf_test computed 20 convergents P(I)/Q(I) of pi in default INTEGER, but the numerators pass 2**31-1 at I = 9 (the generalized continued fraction), I = 17 (the simple one) and I = 15 (the coefficients r8_to_i4scf gets from pi in double precision, which differ from the true ones from I = 13): the later rows printed wrapped-around values (gfortran -ftrapv stops). The tests now use N = 8, 16 and 14, the largest N whose convergents fit; the REAL versions keep N = 19. (F2018 7.1.4.) Found by sfort ("INTEGER overflow") and gfortran -ftrapv.

- **i4lib: i4_mant stops taking bits of the mantissa before K overflows** ([2a9a7a0](../../commit/2a9a7a0); i4lib)

  i4_mant returns the mantissa of X as J/K, K a power of 2, doubling J and K for each bit until the remainder is 0; for most X, such as -314.159 in i4_mant_test, that takes about 50 bits, and J and K overflowed (gfortran printed wrapped-around values; with -ftrapv it stops). The loop now also stops when doubling K would overflow, so J/K is the mantissa rounded toward zero to the bits an integer holds; the documentation says so. (F2018 7.1.4.) Found by sfort ("INTEGER overflow") and gfortran -ftrapv.

- **sparse_count_test: test005 for dimensions 6 to 10 stops at level 8** ([0ccfbfc](../../commit/0ccfbfc); sparse_count_test)

  test005 prints cc_me_size's point counts up to level 10, but for dimension 9 at level 10 (3882577471) and dimension 10 at levels 9 and 10 (14149698945 at level 10) they exceed 2**31-1, so those entries were wrapped-around values. The call for dimensions 6 to 10 now stops at level 8, where all counts fit. (F2018 7.1.4.) Found by sfort ("INTEGER overflow") and gfortran -ftrapv.

- **subset: dec_to_rat drops digits of the mantissa that would make 10^(-EXPONENT) overflow** ([ac94bdb](../../commit/ac94bdb); subset)

  dec_to_rat ( mantissa, exponent, rat_top, rat_bot ) formed RAT_BOT = 10**(-EXPONENT) in default INTEGER, which overflows for EXPONENT <= -10; rat_to_dec gives such exponents for most fractions (-48/411 becomes -1167883211 * 10^-10), so dec_to_rat_test and rat_to_dec_test, which convert random fractions there and back, printed a wrong RAT_BOT on most runs. Such a value has no exact rational form in default INTEGERs, so dec_to_rat now drops the last digits of the mantissa until 10^(-EXPONENT) fits (-48/411 gives -116788321/1000000000), and its documentation says the result is then an approximation; results that fitted before are unchanged. (F2018 7.1.4.) Found by sfort ("INTEGER overflow").

- **special_functions: jdzo stores the zeros it finds in work arrays and returns the first NT** ([c2f3a8d](../../commit/c2f3a8d); special_functions, special_functions_test)

  jdzo finds every zero below an estimated bound and merges them into ZO, N, M and P, but the bound gives up to 25 zeros more than NT (at NT = 569), so the merge wrote past the caller's NT-element arrays: jdzo_test's own comment says zo() damages p, and gfortran -fcheck=bounds stops at zo(10) with NT = 9. When an order J contributed no zeros, the merge loop still compared zoc(0), outside ZOC, which could put an undefined value among the zeros; and the trivial zero of J0' was stored from X before X was set. jdzo now merges into local arrays of 1400 elements (enough for NT up to 1300, now documented), skips the merge when no zeros were found, sets X = 0 for the trivial zero, and copies the first NT results. jdzo_test printed entries 2 to NT+1 of its NT-element arrays (the first entry is the trivial zero), so it now asks for NT+1 zeros; its output is unchanged. (F2018 9.5.3.3, 19.6.6.) Found by gfortran -fcheck=bounds.

- **prob_test: cauchy_sample_test does not call cauchy_mean and cauchy_variance, which prob no longer has** ([a6f04fb](../../commit/a6f04fb); prob_test)

  The Cauchy distribution has no mean and no variance, and prob has no CAUCHY_MEAN or CAUCHY_VARIANCE (the output stored with the test, from an older prob, prints a mean of 2 and a variance of 0.179769+309), so prob_test did not link: "undefined reference to cauchy_mean_". The two calls, the lines printing their results and the lines announcing them are removed; the sample mean and variance are still printed. (An external procedure that is referenced must be defined, F2018 15.5.1.) Found by sfort ("unknown subroutine").

- **three_body_ode_test: call rkf45, the routine rkf45 has, not r8_rkf45** ([92d615d](../../commit/92d615d); three_body_ode_test)

  THREE_BODY_ODE_RUN called R8_RKF45, which is defined nowhere: the library rkf45, which the test's script links, names its double precision integrator RKF45, with the same arguments. The test did not link: "undefined reference to r8_rkf45_". (An external procedure that is referenced must be defined, F2018 15.5.1.) Found by sfort ("unknown subroutine").

### 2. Works only by luck, or does not build with some compilers

The code gives the right results with the compilers tried, but depends on something the standard leaves undefined (an array read past its end, a value kept between calls without SAVE, ...), or some compilers refuse it.

- **sgmga: pass P(P_INDEX:P_INDEX+NP(DIM)-1), not P(P_INDEX), to the rules** ([3170b76](../../commit/3170b76); sgmga)

  The 40 calls of the sandia_rules point and weight routines passed the element P(P_INDEX), the first of the dimension's parameters. For a rule without parameters (NP(DIM) = 0), P_INDEX may be past the end of P, or P empty, and the reference is out of bounds (gfortran -fcheck=all stops). The calls pass the dimension's parameters as a section, which may be empty. (A subscript must be within the bounds, F2018 9.5.3.3.) Found by sfort.

- **digraph_arc: digraph_arc_euler_circ_next keeps IWORK between calls** ([787cb24](../../commit/787cb24); digraph_arc)

  digraph_arc_euler_circ_next returns after each Euler circuit and is called again for the next; digraph_arc_euler_circ_cand reads IWORK(K-2), set on earlier calls, but IWORK was an automatic array, whose values are lost on return (gfortran's stack happened to keep them). It is now a saved allocatable array, allocated when the search starts. The same fix as graph_arc's. (F2018 19.6.6.) Found by sfort ("iwork(4) is used before it is defined").

- **ps_color_line (frieze, table_top, tiler_2d and six other programs): keep the colour stack, and do not push past its end** ([2a47f74](../../commit/2a47f74); frieze, graph_paper, grf_to_eps, plot_points, plot_to_ps, ps_write, ranmap, table_top, tiler_2d)

  ps_color_line PUSHes the current line colour on a stack and POPs it back. In frieze, table_top and tiler_2d the stack arrays were not SAVEd (the stack pointer was), so a POP read values lost on return; the six other copies (graph_paper, grf_to_eps, plot_points, plot_to_ps, ps_write, ranmap) already SAVE them, and now these do too. All nine tested 'istack <= nstack' before incrementing ISTACK, so the eleventh PUSH stored past the end of the stacks; the test is now 'istack < nstack'. (F2018 19.6.6, 9.5.3.3.) Found by sfort ("r_stack(1) is used before it is defined").

- **bivar, toms526: Akima's interpolation keeps the values it reuses between calls** ([628f1f4](../../commit/628f1f4); bivar, toms526)

  Akima's IDLCTN and IDPTIP were written for FORTRAN 77 compilers that kept local variables between calls. IDLCTN reuses XS1, XS2, YS1, YS2 and NTSC, computed on its first call, and IDPTIP reuses the coefficients of the triangle of its previous call when the next point lies in it; none were SAVEd, so the values were whatever the stack held (gfortran happened to keep them; gfortran -finit-real=snan -ffpe-trap=invalid stops). They are now SAVEd. IDLCTN's first guess at the triangle, ITIPV, was never set before its first use (bivar) or set to 0, which indexes IPT(-2) (toms526); it now starts at 1. IDBVIP and IDSFFT, called with MD = 2 or 3 to reuse the triangulation, stored NT and NL in IWK(5) and IWK(6) but never read them back, as Akima's original does, and used NT and NL unset; they now restore them. (F2018 19.6.6, 9.5.3.3.) Found by sfort.

- **r8lib: r8_fake_use declares X with RK8, not the undefined RK88** ([4422669](../../commit/4422669); r8lib)

  r8_fake_use declared 'real ( kind = rk88 ) x', but the routine's constant is RK8, and RK88 is not defined anywhere, so the file does not compile (gfortran: "Symbol 'rk88' has no IMPLICIT type"): none of the 34 programs that use r8lib (qr_solve_test, r8lib_test, the interpolation and approximation tests) could be built from the collection. Found by sfort ("rk88 is not a named constant") and gfortran.

- **Formats with commas between their edit descriptors, and quoted strings for Hollerith constants (ellipse_test, elliptic_integral_test, toms577_test, toms715_test, channel)** ([7769593](../../commit/7769593); channel, ellipse_test, elliptic_integral_test, toms577_test, toms715_test)

  Formats such as '(  f5.1  f5.1  f10.6)', '(5xa,14x,a,17x,a)', '(2xi6,...)', 3XF7.3 and 8X'X' lacked the commas the standard requires between these edit descriptors (it allows them to be left out only in a few places, such as around slash and colon). gfortran compiles them as a legacy extension but stops when one is used ("Missing comma between descriptors"): ellipse_test, elliptic_integral_test and toms577_test ended there with exit 2, and toms715_test after 252 of its 2547 lines. toms715_test's FORMATs also had 43 H edit descriptors (1H(, 3H = ), deleted from the language in Fortran 95; they are now quoted strings with the same characters. (F2018 13.3.1, B.2.) Found by sfort and gfortran.

- **fem1d_bvp_linear_test, fem1d_bvp_quadratic_test: NE_PLOT indexed from 0, like the other plot arrays** ([a7563f3](../../commit/a7563f3); fem1d_bvp_linear_test, fem1d_bvp_quadratic_test)

  test10 stored the number of elements for E_LOG = 0 to 6 in NE_PLOT(E_LOG), but declared NE_PLOT(E_LOG_MAX+1), indexed from 1, while H_PLOT, L2_PLOT and the others are (0:E_LOG_MAX): NE_PLOT(0) was out of bounds and the last element never set. It is now NE_PLOT(0:E_LOG_MAX). (F2018 9.5.3.3.) Found by sfort ("index 0 is outside the bounds 1:7 of array ne_plot").

- **fem2d_pack: sphere_grid_q9_element, _t3_element and _t6_element declare ELEMENT_NODE with their element counts; t3 finds the north pole for NELEMX /= NELEMY** ([bd3a307](../../commit/bd3a307); fem2d_pack)

  The three routines declared ELEMENT_NODE with the wrong number of elements: t3, with 2*NELEMX*(NELEMY-1) elements (as sphere_grid_t3_element_num says), declared NELEMX*NELEMY, so for NELEMY > 2 it stored past the declared end; q9 (NELEMX*NELEMY elements) and t6 (2*NELEMX*(NELEMY-1)) declared 4*NELEMX*NELEMY-2*NELEMX+2, a count of nodes, longer than the caller's array. Each now declares its own element count. sphere_grid_t3_element also tested 'j == nelemx' for the last row of elements, the one at the north pole, where the loop is over J = 1 to NELEMY; on a grid with NELEMX /= NELEMY it gave the last row's triangles node numbers past the grid (25 on a 6 by 4 grid of 20 nodes). It now tests 'j == nelemy', as sphere_grid_t6_element does. (F2018 9.5.3.3, 15.5.2.11.) Found by sfort ("dummy array element_node has 396 elements, more than the 108 of its actual argument"); the pole test by an independent review.

- **polynomial_compress (polynomial, lagrange_nd, hermite_product_polynomial, legendre_product_polynomial): C2 and E2 assumed-size** ([04137b7](../../commit/04137b7); hermite_product_polynomial, lagrange_nd, legendre_product_polynomial, polynomial)

  polynomial_compress ( o1, c1, e1, o2, c2, e2 ) declared its outputs C2(O2) and E2(O2), O2 being an output, the number of terms left, not yet set on entry: the arrays' size came from whatever O2 held, and lagrange_nd stored c2(2) into an array of size 1. They are now C2(*) and E2(*). The routine stores one entry for each distinct exponent before it drops tiny coefficients, so the documentation now says C2 and E2 need room for O1 entries. (A specification expression may not reference a variable undefined on entry, F2018 10.1.11.) Found by sfort ("o2 is used before it is defined"); the capacity by an independent review.

- **mono_rank_grlex (monomial, polynomial, lagrange_nd, hermite_product_polynomial, legendre_product_polynomial): no XS(1) for one variable** ([75c2511](../../commit/75c2511); hermite_product_polynomial, lagrange_nd, legendre_product_polynomial, monomial, polynomial)

  mono_rank_grlex ( m, x, rank ) sets XS(1) = X(1) + 1 in XS(M-1), which for M = 1 has no elements: the store was out of bounds (gfortran -fcheck=all: "index 1 of array xs above upper bound of 0"). The loops after it already run to KS = M-1, so only this store is guarded. (F2018 9.5.3.3.) Found by sfort and gfortran -fcheck=all.

- **r8sm: r8sm_print_some declares U(M), the length of a column** ([e4ec582](../../commit/e4ec582); r8sm)

  r8sm_print_some prints the M by N matrix A - U*V', indexing U by the row, up to M, but declared U(N): for M > N it read past the declared end (r8sm_test prints a 5 by 4 matrix). It is now U(M), as in r8sm_mtv, r8sm_mv, r8sm_print and r8sm_to_r8ge. (F2018 9.5.3.3.) Found by sfort ("index 5 is outside the bounds 1:4 of array u").

- **pwl_interp_1d: pwl_basis_1d clamps the indices of XD(J-1) and XD(J+1) to 1:ND** ([4c92ce4](../../commit/4c92ce4); pwl_interp_1d)

  pwl_basis_1d chose the formula for basis function J at XI(I) in an IF chain whose later tests read XD(J-1) and XD(J+1); for J = 1 with XI(I) > XD(1), and J = ND with XI(I) < XD(ND), they read XD(0) and XD(ND+1), outside XD (Fortran does not short-circuit .and.). Those two tests now use XD(max(J-1,1)) and XD(min(J+1,ND)); where the clamp acts the test is false, as before. The results are the same. (F2018 9.5.3.3.) Found by sfort ("index 0 is outside the bounds 1:4 of array xd").

- **sandia_rules: hc_compute_weights_from_points declares W(2*M), as documented** ([27f5fc4](../../commit/27f5fc4); sandia_rules)

  hc_compute_weights_from_points computes 2*M Hermite-cubic weights (two per point), as its documentation says (W(2*M)), and its callers pass 2*M elements, but it declared W(M): it stored past the declared end. (F2018 9.5.3.3.) Found by sfort ("index 12 is outside the bounds 1:11 of array w").

- **shepard_interp_nd: XI(M,NI), as documented, not XI(M,ND)** ([c580d2c](../../commit/c580d2c); shepard_interp_nd)

  shepard_interp_nd declared the interpolation points XI(M,ND), sized by the number of data points, though its documentation says XI(M,NI) and it reads NI columns: when NI > ND (shepard_interp_nd_test interpolates at 1000 points from 25 data points) it read past the declared end. (F2018 9.5.3.3.) Found by sfort ("index 26 is outside the bounds 1:25 of dimension 2 of array xi").

- **r8_choose (r8lib, combo, pyramid_jaskowiec_rule, pyramid_witherden_rule, test_nint): ANINT, not REAL(NINT()), so a large C(N,K) does not overflow** ([43a60a0](../../commit/43a60a0); combo, pyramid_jaskowiec_rule, pyramid_witherden_rule, r8lib, test_nint)

  r8_choose rounded the binomial coefficient with real ( nint ( exp ( ... ) ) ), converting it to a default INTEGER and back: any C(N,K) above 2**31-1, such as C(34,17), cannot be represented, and NINT's result is then undefined (gfortran gives -2147483648, and signals IEEE_INVALID; barycentric_interp_1d_test triggers it). It is now anint ( exp ( ... ) ), which rounds the same way in REAL. Results that fit in an INTEGER are unchanged. (F2018 16.9.141, 7.4.3.1.) Found by sfort ("REAL value is out of range for INTEGER(4)").

- **chebyshev_polynomial_test: t, u, v and w_polynomial get X as an array, (/ x /)** ([e16f3ac](../../commit/e16f3ac); chebyshev_polynomial_test)

  The tests of t_polynomial, u_polynomial, v_polynomial and w_polynomial passed the scalar X for the dummy array X(M), with M = 1; elsewhere the same routines get an array, so gfortran refuses to build the program ("rank mismatch between actual argument at (1) and actual argument at (2)"). They now pass (/ x /). (F2018 15.5.2.4.) Found by gfortran.

- **toms515_test: test05 calls binom only when C(N,K) fits in an integer** ([b4e7c00](../../commit/b4e7c00); toms515_test)

  test05 shows that C(100,10) is too large for an integer, and it checks with i4_choose_check, but it called binom ( n, k ) before the check, so the overflow it warns about happened anyway (and LMAX was whatever the wrapped-around arithmetic gave). It now calls binom only if i4_choose_check passes, and otherwise sets LMAX = -1, a flag rather than a computed value, which keeps its message ('failing because LMAX is negative') true. (binom itself can still overflow in an intermediate product for some C(N,K) that fit, such as C(33,16); that is not changed here.) (F2018 7.1.4.) Found by sfort ("INTEGER overflow") and gfortran -ftrapv.

- **r8lib_test: 'write ( *', not 'write ) *'** ([75ca2bc](../../commit/75ca2bc); r8lib_test)

  r8lib_test.f90 had 'write ) *, '(a)' ) ...' at line 441, a syntax error, so the program did not compile at all. Found by gfortran ("syntax error in WRITE statement").

- **r8lib_test: r8vec2_sorted_unique_index_test gathers the unique entries itself** ([1f2e490](../../commit/1f2e490); r8lib_test)

  The test passed the INDX that r8vec2_sorted_unique_index returns (indices into A1(1:N), up to N) to r8vec_index_order ( unique_num, a1, indx ), which declares X(UNIQUE_NUM) and expects INDX to be a permutation of 1:UNIQUE_NUM, so it read X past its declared size (gfortran -fcheck=all: "index 8 of array x outside of expected range (1:7)"). The test now does what the documentation of r8vec2_sorted_unique_index describes, a1(1:unique_num) = a1(indx(1:unique_num)) and the same for A2, which gives the intended unique pairs. (F2018 9.5.3.3.) Found by gfortran -fcheck=all.

- **subset: rat_width compares the signs of A and B rather than testing A * B < 0** ([6dc2fee](../../commit/6dc2fee); subset)

  rat_width ( a, b ) decided whether the fraction A/B is negative with 'if ( a * b < 0 )', and the product overflows for large A and B: subset_test's last case, 4000000/4000000, stops under gfortran -ftrapv, and with wrapped arithmetic the sign of the product, and so the width, is a matter of luck. The test is now ( a < 0 .and. 0 < b ) .or. ( 0 < a .and. b < 0 ). (F2018 7.1.4.) Found by gfortran -ftrapv.

- **subset_test: compute the residuals of diophantine_solution_minimize_test and pell_next_test in a wider integer** ([b931cd4](../../commit/b931cd4); subset_test)

  diophantine_solution_minimize_test computes r = a * x + b * y - c with A = 4096 and X = 665499996, and pell_next_test computes r = x1**2 - d * y1**2 with X1 up to 842401: both products overflow default INTEGER (gfortran -ftrapv stops), though the wrapped results happen to be the right residuals, 0 and 1. R is now INTEGER(KIND=8) in the first test and the terms are converted with int ( ..., kind = 8 ) in both; the printed values are unchanged. (F2018 7.1.4.) Found by gfortran -ftrapv.

- **mm_io: mm_file_read calls mm_size_read_file, which exists, not mm_size_read** ([3f52ca1](../../commit/3f52ca1); mm_io)

  MM_FILE_READ reads the size line either with MM_SIZE_READ_STRING or, after a BACKSPACE, with MM_SIZE_READ, which is defined nowhere; the comment above names MM_SIZE_READ_FILE, which has the same arguments. The branch is the ELSE of IF ( .TRUE. ), so it never runs and gfortran drops it, but ifx /Od does not: "unresolved external symbol MM_SIZE_READ", so no program using mm_io links with it. (An external procedure that is referenced must be defined, F2018 15.5.1.) Found by sfort ("unknown subroutine").

- **spaeth: add data_d_print, which spaeth_test calls, from spaeth2** ([bef0a3d](../../commit/bef0a3d); spaeth)

  TEST14 and TEST16 of spaeth_test call DATA_D_PRINT, which spaeth does not have (spaeth2 has it, and spaeth has DATA_I_PRINT, its INTEGER version). The calls are under IF ( DEBUG ) with DEBUG a .FALSE. named constant, so gfortran drops them, but ifx /Od does not link spaeth_test: "unresolved external symbol DATA_D_PRINT". DATA_D_PRINT is copied from spaeth2, with spaeth's REAL ( KIND = 8 ). (An external procedure that is referenced must be defined, F2018 15.5.1.) Found by sfort ("unknown subroutine").

### 3. Not standard Fortran, but works with today's compilers

The code breaks a rule of the Fortran standard, but no compiler we know of gives a wrong result. The change makes it conforming and leaves the output as it was.

- **gegenbauer_polynomial_test: pass elements, not one-element arrays, to gegenbauer_polynomial_values** ([5d3ee9e](../../commit/5d3ee9e); gegenbauer_polynomial_test)

  The test passed X(1) and FX(1), arrays of one element, for the scalar dummies X and FX: an array for a scalar dummy is not allowed (only an element). It now passes x(1) and fx(1). Harmless in practice. (F2018 15.5.2.4.) Found by sfort ("must be a scalar").

- **navier_stokes_3d_exact: uvwp_ethier takes T(N), as documented and as the other routines do** ([23bff5f](../../commit/23bff5f); navier_stokes_3d_exact)

  uvwp_ethier declared T a scalar, though its documentation says "the time coordinate or coordinates" and resid_ethier, uvwp_burgers and resid_burgers take T(N); the test passed the array T(N). T and E2T are now arrays of N, and the documentation says T(N); the expressions, whole-array, are unchanged. A caller passing a scalar time must now pass an array of N times. The test's times are all 0, so its output is the same. (An array for a scalar dummy, F2018 15.5.2.4.) Found by sfort ("must be a scalar").

- **sgmga: pass ORDER, not the one-element array ORDER_VEC, to the *_compute_points_np routines** ([d80ff4a](../../commit/d80ff4a); sgmga)

  The 30 calls of clenshaw_curtis_compute_points_np and the other point and weight routines of sandia_rules passed ORDER_VEC, an array of one element, for their scalar dummy N; ORDER = ORDER_VEC(1) is set just before. (An array for a scalar dummy, F2018 15.5.2.4.) Harmless in practice. Found by sfort ("must be a scalar").

- **hyper_2f1_test: declare hyper_2f1 COMPLEX in hyper_2f1_real_test** ([dd4e00d](../../commit/dd4e00d); hyper_2f1_test)

  hyper_2f1_real_test declared the COMPLEX function hyper_2f1 as REAL(8) and stored its result in a REAL. The output was right only because the x86-64 calling convention returns the real part of a COMPLEX(8) result where a REAL(8) result goes. It now declares the function COMPLEX and takes the real part. (A function's type must be the same in the reference and the definition, F2018 15.4.3.4.) Found by sfort ("returns COMPLEX(8), not REAL(8)").

- **sphere_quad_test: declare the subroutine polyterm_value_3d EXTERNAL, not REAL, EXTERNAL** ([9e671ea](../../commit/9e671ea); sphere_quad_test)

  Five test routines declared 'real ( kind = rk ), external :: polyterm_value_3d', but POLYTERM_VALUE_3D is a subroutine, and the library calls it as one. Harmless, since the tests only pass it on. (A subroutine has no type, F2018 15.4.3.4.) Found by sfort ("polyterm_value_3d is an external subroutine, so it has no type").

- **bvec_test, uniform_test: declare the binary vector B INTEGER, as bvec_uniform and bvec_print take it** ([4556745](../../commit/4556745); bvec_test, uniform_test)

  bvec_uniform_test declared B LOGICAL, but bvec_uniform fills an INTEGER vector with 0s and 1s and bvec_print prints one: the LOGICAL array held INTEGER bit patterns. The output is the same. (An actual argument must have the dummy's type, F2018 15.5.2.4.) Found by sfort ("must be INTEGER(4), not LOGICAL(4)").

- **graph_adj_test, color_graph_adj_test: a LOGICAL for graph_adj_is_edge_connected's LOGICAL result** ([00c06c7](../../commit/00c06c7); color_graph_adj_test, graph_adj_test)

  The tests passed the INTEGER RESULT for graph_adj_is_edge_connected's LOGICAL IS_CONNECTED and tested RESULT == 0: right only because gfortran's .FALSE. has the bits of 0. They now pass a LOGICAL. (graph_adj_is_node_connected does return an INTEGER.) (F2018 15.5.2.4.) Found by sfort ("must be LOGICAL(4), not INTEGER(4)").

- **asa205: set all of ROWSUM2 and COLSUM2 before exchanging them** ([aec9cac](../../commit/aec9cac); asa205)

  ENUM exchanges ROWSUM2 and COLSUM2 element by element up to max ( M2, N2 ), so the elements of the shorter one past its end, never set, were copied. They are not used afterwards, so the results were right; the arrays are now zeroed before the sums are copied in. (F2018 19.6.6.) Found by sfort ("i is used before it is defined", in i4_swap).

- **hermite_cubic: give r8vec_bracket3's input/output LEFT a value before the first call** ([0ed3ca7](../../commit/0ed3ca7); hermite_cubic)

  r8vec_bracket3 ( n, t, tval, left ) takes LEFT as a suggestion when 1 <= LEFT <= N-1 and searches otherwise; hermite_cubic_spline_integral and hermite_cubic_spline_value passed I, J and LEFT before setting them. The results were right whatever the memory held, since a bad suggestion is ignored; they are now set to 0 (no suggestion) before the loops. (F2018 19.6.6.) Found by sfort ("left is used before it is defined").

- **newton_rc: NCALL starts at 0, and a new problem resets it before the limit check** ([b495377](../../commit/b495377); newton_rc)

  NCALL, SAVEd, counts the calls of newton_rc; the first call incremented it and compared it with MAXCALL before the IDO = 0 branch set it to 0, so the first test read an undefined value (0 in practice, gfortran's static storage being zeroed), and a new problem started after one that reached the limit was refused before the reset. NCALL is now initialized to 0, and set to 0 when IDO = 0 before it is incremented and checked; the count is otherwise as before. (F2018 19.6.6.) Found by sfort ("ncall is used before it is defined"); the restart case by an independent review.

- **set_theory: b4set_complement, _complement_relative, _union and _xor build the result from 0; the test's unions get a separate result** ([a6ca6f0](../../commit/a6ca6f0); set_theory, set_theory_test)

  The four routines set or cleared bits 0 to N-1 of their result in place, starting from its value on entry, which is undefined for an output: the bits above N-1 kept whatever the memory held. They now build the result in a local starting at 0 and assign it at the end. set_theory_test also called b4set_union ( n, w, y, w ) and lset_union ( n, w, y, w ), with W both an input and the output, which is not allowed (F2018 15.5.2.13); each now passes a separate result T and then assigns W = T. (F2018 19.6.6.) Found by sfort ("b is used before it is defined"); the aliased calls by an independent review.

- **bump: refbsp returns 0 for the quadratic nodes** ([83e84ea](../../commit/83e84ea); bump)

  refbsp ( xq, yq, iq ), the linear pressure basis on the reference triangle, set its result only for IQ = 1, 2, 3, but setbas calls it for IQ up to NNODES = 6 and stores the undefined results in PSI. Those entries are used only where the node has a pressure unknown, which the midside nodes do not, so the results were right; refbsp now returns 0 for them. (A function must define its result, F2018 15.6.2.2.) Found by sfort ("refbsp returns without setting its result").

- **plot_points: start COMMAND blank** ([cea1945](../../commit/cea1945); plot_points)

  The command loop tested command(1:1) /= '#', to decide whether to prompt, before the first READ gave COMMAND a value. COMMAND now starts blank, so the first prompt is always written. (F2018 19.6.6.) Found by sfort ("command is used before it is defined").

- **rjbesl, rybesl (toms715, specfun, besselj, gegenbauer_cc): store B(1) on the error return only if NB >= 1** ([9b4c867](../../commit/9b4c867); besselj, gegenbauer_cc, specfun, toms715)

  Cody's Bessel routines set B(1) = 0 on the error return, which is also taken when NB <= 0, where B(NB) has no elements: the store is out of bounds (toms715_test calls rjbesl with NB = -5 on purpose). It is now done only when 1 <= NB. prob's copy already returns without it. (A subscript must be within the bounds, F2018 9.5.3.3.) Found by sfort ("index 1 is outside the bounds 1:0 of array b").

- **rybesl (toms715, specfun): store BY(2) only if NB >= 2** ([ae4a6fd](../../commit/ae4a6fd); specfun, toms715)

  rybesl stored BY(2) = YA1 whatever NB, so a call for one order (NB = 1) stored past the end of BY(NB), and returned NCALC = 2. BY(2) is now stored only when 2 <= NB, and NCALC is min ( NB, 2 ) before the recurrence. specfun_test calls rybesl with NB = 1. (F2018 9.5.3.3.) Found by sfort and gfortran -fcheck=all ("index 2 of array by above upper bound of 1").

- **fft_serial: step's arrays are assumed-size, and its two outputs one array** ([23a6cde](../../commit/23a6cde); fft_serial)

  step ( n, mj, a, b, c, d, w, sgn ) works on N/2 complex numbers stored as pairs of reals, and cfft2 passed it sections of the 2N-element arrays X and Y starting part-way in (x((n/2)*2+1), y(mj*2+1)). The dummies were declared A(N), B(N), C(N), D(N), but step indexes C and D up to 2N - 2*MJ, past their declared size; and C and D were both parts of the same output array, overlapping, with step defining through C elements that also belong to D, which is not allowed. A, B and C are now assumed-size, A(*), B(*), C(*), and D is gone: step stores those values through C at offset 2*MJ, c(mj2+(jd+k)*2+1), where D(1) was. The four calls drop their D argument. The results are the same. (F2018 9.5.3.3, 15.5.2.11, 15.5.2.13.) Found by sfort ("index 5 is outside the bounds 1:4 of array c"); the overlap by an independent review.

- **pppack: bsplpp declares COEF(K,*), the L columns it fills** ([b745bea](../../commit/b745bea); pppack)

  bsplpp declared and documented COEF(K,N), N being the number of B-spline coefficients, but it fills only the L <= N-K+1 columns of the polynomial pieces, and its callers (pppack_test's tests and pppack's own l2appr path) pass arrays of that size: the dummy was longer than the actual argument. It is now COEF(K,*), documented as COEF(K,L). (F2018 15.5.2.11.) Found by sfort ("dummy array coef has 28 elements, more than the 16 of its actual argument").

- **r8ge: r8ge_mu's last loop starts at min ( M, N )** ([d1dd7dd](../../commit/d1dd7dd); r8ge)

  For M > N the loop 'do i = m, 1, -1' of r8ge_mu evaluated B(I) for I > N, outside B(N), multiplying an empty section B(I+1:N); nothing was stored. The loop now starts at min ( M, N ). The results are the same. (F2018 9.5.3.3.) Found by sfort ("index 5 is outside the bounds 1:3 of array b").

- **r8ge_test: r8ge_sl_it_test sets JOB = 0** ([21b5437](../../commit/21b5437); r8ge_test)

  r8ge_sl_it_test passed JOB, never set, to r8ge_sl and r8ge_sl_it, where JOB = 0 solves A*X = B and any other value A'*X = B. The matrix, the inverse of the Hilbert matrix, is symmetric, so the results were right either way; JOB is now 0. (F2018 19.6.6.) Found by sfort ("job is used before it is defined").

- **combo_test: gray_code_check_test receives CHECK as LOGICAL** ([1114317](../../commit/1114317); combo_test)

  gray_code_check returns a LOGICAL CHECK, but gray_code_check_test passed the INTEGER IERROR and printed it with I2. The test now declares logical CHECK and prints it with L2, as bal_seq_check_test does. (F2018 15.5.2.4.) Found by sfort ("argument check of gray_code_check must be LOGICAL(4), not INTEGER(4)").

- **combo: ksubset_random declares A(K), as documented** ([5fb3ffb](../../commit/5fb3ffb); combo)

  ksubset_random selects K of N items and documents its output as A(K), but declared A(N); the caller passes an array of K elements. (F2018 15.5.2.11.) Found by sfort ("dummy array a has 100 elements, more than the 3 of its actual argument").

- **dsvdc (linpack_d, qr_solve, chebyshev_polynomial, nms, rbf_interp_1d, rbf_interp_2d, rbf_interp_nd, svd_snowfall): S(L) tested only when L <= NCT** ([0a431b6](../../commit/0a431b6); chebyshev_polynomial, linpack_d, nms, qr_solve, rbf_interp_1d, rbf_interp_2d, rbf_interp_nd, svd_snowfall)

  dsvdc applied the L-th Householder transformation under 'if ( l <= nct .and. s(l) /= 0.0D+00 )'. For L > NCT, S(L) has not been set yet, and Fortran does not short-circuit .and., so the undefined S(L) was read (gfortran -finit-real=snan -ffpe-trap=invalid stops there for an M < N matrix, as in qr_solve_test). The test is now nested: if ( l <= nct ) then, if ( s(l) /= 0.0D+00 ) then. The results are the same. (F2018 10.1.7, 19.6.6.) Found by gfortran -fcheck=all -finit-real=snan -ffpe-trap=invalid.

- **svd_solve (qr_solve, chebyshev_polynomial): the largest singular value is taken from SDIAG(1:min(M,N))** ([d59bb7b](../../commit/d59bb7b); chebyshev_polynomial, qr_solve)

  dsvdc sets only the first min(M,N) entries of S, but svd_solve took smax = maxval ( sdiag(1:n) ), which for M < N includes undefined entries (the loop after it already skips I > M). It is now maxval ( sdiag(1:min(m,n)) ). (F2018 19.6.6.) Found by sfort ("array element sdiag(5) is used before it is defined").

- **knapsack_brute_test, knapsack_values_test, test_values_test: the first knapsack_values call gets zero-size arrays** ([462e479](../../commit/462e479); knapsack_brute_test, knapsack_values_test, test_values_test)

  The first call of knapsack_values in each loop, which only returns N, passed S, V and W before they were allocated; an unallocated array may not be passed to a dummy that is not ALLOCATABLE. They are now allocated with size 0 for that call and deallocated after it. The results are the same. (F2018 15.5.2.4.) Found by sfort.

- **i4lib: i4vec_merge_a tests NC == 0 before reading D(NC)** ([18d1f70](../../commit/18d1f70); i4lib)

  i4vec_merge_a appended a value under 'if ( nc == 0 .or. d(nc) < x )'; Fortran does not short-circuit .or., so with NC = 0 it could read D(0), outside D. The four tests are now nested: if ( nc == 0 ), append; else if ( d(nc) < x ), append; so D(NC) is read only when NC >= 1. The results are the same. (F2018 9.5.3.3, 10.1.7.) Found by gfortran -fcheck=all ("index 0 of array d below lower bound of 1").

- **slap, toms611, toms611_test, special_functions_test: Hollerith edit descriptors written as quoted strings** ([813acb5](../../commit/813acb5); slap, special_functions_test, toms611, toms611_test)

  FORMAT statements used Hollerith edit descriptors (15h error number =, 1H|, ...), obsolescent in Fortran 90 and deleted in Fortran 95, so they are not part of Fortran 95 or any later standard (gfortran -std=f95 or later rejects them). They are now quoted strings with the same characters; the output is the same. (F2018 B.1.) Found by sfort ("Hollerith constants (nH...) in a FORMAT are supported only in fixed form").

- **special_functions: ABS, not the extension CDABS** ([5ac464f](../../commit/5ac464f); special_functions)

  cchg and fcszo used CDABS, a common extension (the double complex specific of ABS) that is not a standard intrinsic; they now use the generic ABS. (F2018 16.9.2.) Found by sfort ("unknown function cdabs").

- **correlation: correlation_pentaspherical's MIN has arguments of one kind** ([40e81b2](../../commit/40e81b2); correlation)

  correlation_pentaspherical took min ( abs ( rho(i) ) / rho0, 1.0 ), a REAL(8) and a default REAL; the arguments of MIN must have the same kind. It is now 1.0D+00. The results are the same. (F2018 16.9.135.) Found by sfort.

- **slap: dummy arrays declared (1) or (LD,1) are assumed-size, (*) and (LD,*)** ([9d16d03](../../commit/9d16d03); slap)

  SLAP's routines and its copies of the BLAS declare dummy arrays with a last bound of 1, as in DOUBLE PRECISION DX(1), RWORK(1) and DIMENSION HES(LDHES,1), the FORTRAN 66 way of saying 'any size', and index them past 1. In Fortran 77 and later an explicit bound is the array's size, so those references are out of bounds (gfortran -fcheck=bounds stops in dcopy and dorth); the assumed-size form (*) says what is meant. 82 dummy arrays, on 49 declaration lines, are changed; nothing else. (F2018 8.5.8.5, 9.5.3.3.) Found by gfortran -fcheck=all.

- **slap_test: the first matset_triad call gets NELT = 0 and zero-size arrays** ([12505c2](../../commit/12505c2); slap_test)

  slap_dgmres_test's first call of matset_triad, which only returns NELT, passed IA, JA and A before they were allocated, and NELT before it was set, though matset_triad declares IA(NELT), JA(NELT) and A(NELT); an unallocated array may not be passed to a dummy that is not ALLOCATABLE (gfortran -fcheck=all stops: "allocatable actual argument ia is not allocated"), and the dummies' size must be defined on entry. NELT is now set to 0, and the arrays allocated with size 0, for that call; they are deallocated after it. (F2018 15.5.2.4, 10.1.11.) Found by gfortran -fcheck=all; NELT by an independent review.

- **slap_test: dmpl stores INDX(1) only when M >= 1** ([8d556b3](../../commit/8d556b3); slap_test)

  drmgen calls dmpl ( nl, inum, itmp ) with INUM = 0 for some columns, and dmpl stored INDX(1) whatever M was, outside INDX(M). The store is now under 1 <= M; the random number is still drawn, so the matrices are the same. (F2018 9.5.3.3.) Found by gfortran -fcheck=all ("index 1 of array indx above upper bound of 0").

- **r8lib_test: the mean, std and variance update tests start the running values at 0** ([5d0d839](../../commit/5d0d839); r8lib_test)

  r8vec_mean_update_test and the four std and variance update tests copy the previous running value before each update (mean_nm1 = mean_n), so on the first pass they copied MEAN_N (and STD_N or VARIANCE_N) before anything set it. The update routines ignore those values when NM1 = 0, but referencing an undefined variable is not allowed; they are now set to 0 before each loop. The results are the same. (F2018 19.6.6.) Found by sfort ("variable mean_n is used before it is defined").

- **euler_test: humps_deriv takes Y(1) and YP(1), as in rk1_test and midpoint_test** ([ff06e41](../../commit/ff06e41); euler_test)

  euler calls dydt ( t(i), y(i,1:m), dy ) with an array section and an array, but euler_test's humps_deriv declared Y and YP as scalars; an array section cannot be passed for a scalar dummy. It now declares y(1) and yp(1), as the humps_deriv of rk1_test, midpoint_test and rk2_implicit_test do. The results are the same. (F2018 15.5.2.4.) Found by sfort.

- **subset: ksub_random4 declares A(K), as documented** ([450b71c](../../commit/450b71c); subset)

  ksub_random4 ( n, k, a ) chooses K of N items and documents A(K), and subset_test passes an array of K, but it declared A(N): a dummy array longer than its actual argument (F2018 15.5.2.11), harmless because only A(1:K) is used. It now declares A(K), as ksub_random, ksub_random2 and ksub_random5 do. Found by sfort ("dummy array a has 5 elements, more than the 3 of its actual argument").

- **mm_io_test: use mm_header_check as the function it is** ([e53b7aa](../../commit/e53b7aa); mm_io_test)

  TEST01 called MM_HEADER_CHECK with CALL, but mm_io defines it as a LOGICAL function, and a function may only be referenced in an expression. Compilers that see the two files apart do not notice, and the result is just lost: the check never stopped the test. TEST01 now assigns it, as MM_FILE_READ does, and stops if the header is not valid; its output is unchanged. (A function reference is a primary in an expression; a subroutine is invoked by CALL, F2018 15.5.1.) Found by sfort ("mm_header_check is a function; use it in an expression, not with CALL").

- **fem2d_heat: pass K_COEF and RHS arrays of one element, as their dummies are** ([50c937e](../../commit/50c937e); fem2d_heat)

  ASSEMBLE_HEAT called K_COEF and RHS, the routines the user supplies (fem2d_heat_test has them), with the scalars K_VALUE and RHS_VALUE for their dummy arrays K(NODE_NUM) and F(NODE_NUM), with NODE_NUM = 1. A scalar that is not an array element cannot be passed for a dummy array; compilers that see the two files apart do not notice. They are now arrays of one element. The results are the same. (F2018 15.5.2.4.) Found by sfort ("argument k of k_coef must be an array of rank 1"), with the library and its test compiled together.

## Found, but not changed

These do not conform to the standard either, but work in practice with today's compilers, or correcting them would mean more than a small change. They are listed for completeness.

- **fftpack5, fftpack51, nms**: COMPLEX arrays passed for REAL dummies throughout (c1f2kb and the other kernels), the way FFTPACK has always been written. Making it conform means rewriting the interfaces; left as is. nms.f90 has the same habit (zfftf1 and the pass routines get the REAL workspace WSAVE for COMPLEX and INTEGER dummies), so gfortran builds nms_test and distance_to_position only with -fallow-argument-mismatch.

- **hb_io_test**: test07 passes RHSVAL, RHSIND, RHSPTR and RHSVEC to hb_rhs_read, but allocates only those the right-hand-side type uses; the others are unallocated, which a non-ALLOCATABLE dummy does not allow (F2018 15.5.2.4). hb_rhs_read does not reference them, so it works; fixing it needs zero-size allocations in several branches. Left as is: it works, and the fix is not a minimal change.

- **ziggurat, ziggurat_openmp**: shr3 and r4_uni add two default INTEGERs (jsr_input + jsr) whose sum overflows about half the time: Marsaglia's SHR3 generator, ported from C, where the sum wraps as unsigned arithmetic. In Fortran an overflowing INTEGER operation is undefined (F2018 7.1.4), though compilers wrap, as the generator needs (gfortran -ftrapv stops). A conforming version would compute the sum in a 64-bit integer modulo 2**32; left as is, since that is not a minimal change and the generator works with every compiler we know.

- **special_functions**: Many convergence tests compare the new partial sum with the previous one before the previous one is set, as in cchg's 'if ( abs ( ( chg - chw ) / chg ) < 1.0D-15 )' on the first pass (a habit of Zhang and Jin's Fortran 77 originals). Found in cbk, cchg, cerf (3), cfc, cfs, chgubi, chgus, cik01, cikva, enxb, gmn, hygfx, hygfz (2), ik01a, ikv, itika, kmn, mtu12, rmn1, rmn2l, rmn2so, rmn2sp, and probably others. An undefined value close to the first partial sum (or one that traps) could end a loop early or stop the program; the runs here gave the right results. Each loop should compare only once the previous value is set (setting it to 0 is not always right, as the test divides by the new sum); that is some 25 scattered changes to numerical code, so it is left as is. (F2018 19.6.6.)

- **slap**: Eight routines of the library declare COMMON /SOLBLK/ SOLN(1), and its documentation asks the caller to declare COMMON /SOLBLK/ SOLN(LENGTH) (slap_test: soln(maxn)), so the routines index SOLN past its declared size. A named common block must have the same size in every scoping unit (F2018 8.10.2.5), and gfortran -fcheck=bounds stops in isdir. Fixing it means giving SOLBLK a fixed size or passing the solution another way, a change of design, so it is left as is.

- **digraph_adj_test, edge_test, fd1d_wave_test, hermite_polynomial_test, hermite_product_polynomial_test, laguerre_polynomial_test, legendre_product_polynomial_test, lobatto_polynomial_test, midpoint_fixed_test, polpak_test, test_approx_test, test_opt_con_test, test_optimization_test, sparse_grid_hermite, sparse_grid_mixed**: A scalar passed for a dummy array of one element, such as x(m) with m = 1: FORTRAN 77's habit. A scalar actual for an array dummy must be an array element (F2018 15.5.2.4), but it works with every compiler. Fixed only in chebyshev_polynomial_test, where gfortran refuses to build the program; elsewhere left as is (an input could become (/ x /), but an output needs a one-element array in each caller).

- **weekday, calendar_nyt, f90split, fixcon, grafpack, graph_theory, obj_io, stla_io, football_rank, toms672, polynomial, hermite_product_polynomial, legendre_product_polynomial, lagrange_nd**: One variable passed both for a dummy the routine reads and for one it defines, as in call s_cat ( s1, '/', s1 ) (s_cat sets s3 = trim ( s1 ) // trim ( s2 )), toms672's zr1 for six results of qfact, or call polynomial_compress ( o, c, e, o, c, e ). Not allowed (F2018 15.5.2.13), though it works with these compilers because the routines happen to read each input before storing over it. Left as is: each call needs a temporary.

- **mm_io, spaeth_test, ps_gg_align_test**: References to procedures the program does not have, in code that never runs: mm_io.f90:383 calls mm_size_read in the never-taken ELSE of if ( .true. ); spaeth_test calls data_d_print (of spaeth2) under if ( debug ), debug a constant .false.; ps_gg_align_test references the function i_to_a, defined nowhere. Compilers build them because the code is dead; left as is.

- **laupack, lau_np**: A routine that returns from inside its loop and, called again, jumps back into it (laupack.f90:186, if ( middle ) go to 20, label 20 inside a DO WHILE and an IF): a coroutine in FORTRAN 66 style. Branching into a DO or IF block is not allowed (F2018 11.2.1), but compilers accept it. Left as is: fixing it means restructuring the routine.

- **fd2d_heat_steady_test, clenshaw_curtis_grid, dutch, graph_dist, pppack, sphere_design_rule, stochastic_heat2d_test, toms419, toms453, triangle_symq_rule**: Dummy arrays declared longer than the array passed, as in fd2d_heat_steady_test.f90:316 (x(n), n = 861, given 41 values). Not allowed (F2018 15.5.2.11), but it works while only the elements passed are used. Fixed in fem2d_pack, which went past them; elsewhere left as is.

- **linpack_bench, hankel_cholesky, codepack, hypergeometric**: Arrays copied whole, of which only some elements were set, as in linpack_bench.f90:72 (ALU(1:lda,1:n) = A(1:lda,1:n), row LDA = N + 1 never set). Copying an undefined value is a reference to it (F2018 19.6.6), but the elements not set are never used. Left as is.

- **toms515**: binom computes C(N,K) by r = ( r * ( k1 + i ) ) / i in default INTEGER, so the product overflows for some C(N,K) that fit, such as C(33,16) = 1166803110, which i4_choose_check accepts (gfortran -ftrapv stops in binom). Fixing it needs a wider kind for R or a different order of operations; left to the author. (toms515_test's own overflow demonstration is fixed.)

- **frieze, graph_paper, grf_to_eps, plot_points, plot_to_ps, ps_write, ranmap, table_top, tiler_2d**: ps_color_line ( 'PUSH', r, g, b ) on a full stack (10 entries) now saves nothing, but still sets the new colour, so the matching POP restores the colour from one PUSH earlier. Whether an eleventh PUSH should change the colour is the author's choice; no program here nests that deep.

## License

The codes are John Burkardt's, distributed under the MIT license or, for some, the GNU LGPL, as each file states. The corrections are offered under the same license as the file they change.
