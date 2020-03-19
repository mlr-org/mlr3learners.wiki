<img src="https://github.com/mlr-org/mlr/blob/master/man/figures/logo.png" width=100/>

# List of additional learners not shipped with mlr3/mlr3learners

## Fully implemented

| CI Status                                                                                                                                                                                                                               | mlr3 Package                                                                       | Package and Function(s)               | Maintainer                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------------------------------- |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.mboost/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.mboost/actions) | [mlr3learners.extratrees](https://github.com/mlr3learners/mlr3learners.extratrees) | `extraTrees::extraTrees`              | [Marc Becker (@be-marc)](https://github.com/be-marc) |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.fnn/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.fnn/actions)       | [mlr3learners.fnn](https://github.com/mlr3learners/mlr3learners.fnn)               | `FNN::knn`                            | [Marc Becker (@be-marc)](https://github.com/be-marc) |
| [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.mboost/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&style=flat-square)](https://github.com/mlr3learners/mlr3learners.mboost/actions) | [mlr3learners.mboost](https://github.com/mlr3learners/mlr3learners.mboost)         | `mboost::gamboost` `mboost::glmboost` | [Marc Becker (@be-marc)](https://github.com/be-marc) |

## Awaits review

These learners are working but need to be reviewed. Note that you probably have to switch the branch to get the latest release.

| CI Status | mlr3 Package                                                                           | Package and Function(s)                   | Maintainer |
| --------- | -------------------------------------------------------------------------------------- | ----------------------------------------- | ---------- |
|           | [mlr3learner.ctree](https://github.com/mlr3learners/mlr3learner.ctree)                 | `partykit:ctree`                          |            |
|           | [mlr3learners.dbarts](https://github.com/mlr3learners/mlr3learners.dbarts)             | `dbarts::bart`                            |            |
|           | [mlr3learners.earth](https://github.com/mlr3learners/mlr3learners.earth)               | `earth::earth`                            |            |
|           | [mlr3learners.ksvm](https://github.com/mlr3learners/mlr3learners.ksvm)                 | `kernlab::ksvm`                           |            |
|           | [mlr3learners.liblinear](https://github.com/mlr3learners/mlr3learners.liblinear)       | `LiblineaR::LiblineaR`                    |            |
|           | [mlr3learners.lightgbm](https://github.com/mlr3learners/mlr3learners.lightgbm)         | `lightgbm::lgb.train`, `lightgbm::lgb.cv` |            |
|           | [mlr3learners.randomForest](https://github.com/mlr3learners/mlr3learners.randomForest) | `randomForest::randomForest`              |            |

## In progress

| CI Status | mlr3 Package                                                                   | Package and Function(s)                                                                           | Maintainer |
| --------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | ---------- |
|           | [mlr3learners.h2o](https://github.com/mlr3learners/mlr3learners.h2o)           | `h2o::h2o.glm`, `h2o::h2o.glrm`, `h2o::h2o.gbm`, `h2o::h2o.randomForest`, `h2o::h2o.deeplearning` |            |
|           | [mlr3learners.gbm](https://github.com/mlr3learners/mlr3learners.gbm)           | `gbm::gbm`                                                                                        |            |
|           | [mlr3learners.countglm](https://github.com/mlr3learners/mlr3learners.countglm) | `stats::glm`                                                                                      |            |
|           | [mlr3learners.Rborist](https://github.com/mlr3learners/mlr3learners.Rborist)   | `Rborist::Rborist`                                                                                |            |

# Installation

It is possible to have a CRAN-like installation via `install.packages()` by installing the learners from [mlr3learners.drat](https://github.com/mlr3learners/mlr3learners.drat).
