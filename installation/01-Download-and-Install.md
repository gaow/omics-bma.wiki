Dependencies of OmicsBMA are:

*  Version 1.16 of [GNU GSL](http://www.gnu.org/software/gsl/). GSL 2.x will not work.
*  Version 7.X of [MOSEK](https://mosek.com).
*  The `omics-bma` branch of [eqtlbma](https://github.com/gaow/eqtlbma/tree/omics-bma).

These libraries can be downloaded and installed via executing command `make download && make install_libs` under OmiceBMA source code folder. For the `MOSEK` package you need to [request a license](https://license.mosek.com/academic/) (receive a text file from mosek.com) and place it on your computer as `~/.mosek.lic`, prior to running these `make` commands. The `Makefile` will read `~/.mosek.lic` and install `MOSEK` to `~/.mosek`. You can also [configure `MOSEK` manually](02-MOSEK-Setup).

After installing these dependencies, type `make install` to install OmicsBMA.

## A side note
*  GSL is built into the pyeqtlbma library by static linking. The `libgslcblas` cannot be statically linked unless the build is configured explicitly by `-fPIC`, e.g., `./configure CFLAGS='-O3 -fPIC'`. This has already been taken care of by the `Makefile` above.
