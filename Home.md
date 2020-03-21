# Additional learners for mlr3 <img src="https://github.com/mlr-org/mlr/blob/master/man/figures/logo.png" width=140 align="right"/>

The following learners are shipped in their own packages to keep the {mlr3learners} package small.  
Not all of them have necessarily been developed by the mlr-org team.  
Also, learners might possibly be maintained by external persons.

See the section in the {mlr3learners} README on [how to add/request a new learner](https://github.com/mlr-org/mlr3learners#requestingadding-additional-learners).

## Fully implemented

| CI                                                                                                                                                                                                                                            | mlr3 Package / Function                                                                                                        | mlr3 Learner                                                                                                                                                                                                                                                 | Maintainer                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.ctree/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.ctree/actions)         | [mlr3learner.ctree](https://github.com/mlr3learners/mlr3learner.ctree) <br> `partykit:ctree()`                                 | `classif.ctree` <br> `regr.ctree`                                                                                                                                                                                                                            | [Marc Becker <br> (@be-marc)](https://github.com/be-marc)  |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.mboost/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.mboost/actions)       | [mlr3learners.extratrees](https://github.com/mlr3learners/mlr3learners.extratrees) <br> `extraTrees::extraTrees()`             | `classif.extraTrees` <br> `regr.extraTrees`                                                                                                                                                                                                                  | [Marc Becker <br> (@be-marc)](https://github.com/be-marc)  |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.fnn/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.fnn/actions)             | [mlr3learners.fnn](https://github.com/mlr3learners/mlr3learners.fnn) <br> `FNN::knn()`                                         | `classif.fnn` <br> `regr.fnn`                                                                                                                                                                                                                                | [Marc Becker<br> (@be-marc)](https://github.com/be-marc)  |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.liblinear/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.liblinear/actions) | [mlr3learners.liblinear](https://github.com/mlr3learners/mlr3learners.liblinear) <br> `LiblineaR::LiblineaR()`                 | `classif.liblinearl1l2svc` <br> `classif.liblinearl1logreg` <br> `classif.liblinearl2l1svc` <br> `classif.liblinearl2l2svc` <br> `classif.liblinearl2logreg` <br> `classif.liblinearmulticlasssvc` <br> `regr.liblinearl2l1svr` <br> `regr.liblinearl2l2svr` | [Marc Becker <br> (@be-marc)](https://github.com/be-marc)  |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.mboost/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.mboost/actions)       | [mlr3learners.mboost](https://github.com/mlr3learners/mlr3learners.mboost) <br> `mboost::gamboost()` <br> `mboost::glmboost()` |                                                                                                                                                                                                                                                              | [Marc Becker <br> (@be-marc)](https://github.com/be-marc) |

## In progress

| CI  | mlr3 Package                                                                   | Package and Function(s)                                                                           | Maintainer                                              |
| --- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
|     | [mlr3learners.h2o](https://github.com/mlr3learners/mlr3learners.h2o)           | `h2o::h2o.glm`, `h2o::h2o.glrm`, `h2o::h2o.gbm`, `h2o::h2o.randomForest`, `h2o::h2o.deeplearning` | [Marc Becker (@be-marc)](https://github.com/be-marc)    |
|     | [mlr3learners.countglm](https://github.com/mlr3learners/mlr3learners.countglm) | `stats::glm`                                                                                      | [Philipp Kopper (@pkopper)](https://github.com/pkopper) |
|     | [mlr3learners.Rborist](https://github.com/mlr3learners/mlr3learners.Rborist)   | `Rborist::Rborist`                                                                                | [Philipp Kopper (@pkopper)](https://github.com/pkopper) |

# Installation

It is possible to have a CRAN-like installation via `install.packages()` by installing the learners from [mlr3learners.drat](https://github.com/mlr3learners/mlr3learners.drat).

# Wishlist

- classif.C50
- cforest, should be with ctree in one "partykit" package
- classif.JRip
- classif.nnet
- all algos from klaR (that mlr2 had)
- regr.cubits
- regr.earth
- every MODERN COOL gaussian process you can find in R
