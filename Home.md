<img src="https://github.com/mlr-org/mlr/blob/master/man/figures/logo.png" width=100/> 

## List of additional learners not shipped with mlr3/mlr3learners


### Fully implemented

| mlr3 package | upstream package | package functions | CI Status | Maintainer |
| ------------ | ---------------- | ----------------- | --------- | ---------- |
| [mlr3learners.extratrees](https://github.com/mlr3learners/mlr3learners.extratrees) | `extraTrees` | `extraTrees` | [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.extratrees/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&label=R%20CMD%20Check%20via%20{tic}&style=flat-square)](https://github.com/mlr3learners/mlr3learners.extratrees/actions) | [Marc Becker](https://github.com/be-marc) |
| [mlr3learners.fnn](https://github.com/mlr3learners/mlr3learners.fnn) | `FNN` | `knn` | [![Build Status](https://img.shields.io/travis/mlr3learners/mlr3learners.fnn/master?label=Linux&logo=travis&style=flat-square)](https://travis-ci.org/mlr3learners/mlr3learners.fnn) | [Marc Becker](https://github.com/be-marc) |
| [mlr3learners.mboost](https://github.com/mlr3learners/mlr3learners.mboost) | `mboost` | `gamboost` `glmboost` | [![R CMD Check via {tic}](https://img.shields.io/github/workflow/status/mlr3learners/mlr3learners.mboost/R%20CMD%20Check%20via%20%7Btic%7D?logo=github&label=R%20CMD%20Check%20via%20{tic}&style=flat-square)](https://github.com/mlr3learners/mlr3learners.mboost/actions) | [Marc Becker](https://github.com/be-marc)

### Awaits review

These learners are working but need to be reviewed. Note that you probably have to switch the branch to get the latest release. 

| mlr3 package | upstream package | package functions |
| ------------ | ---------------- | ----------------- |
| [mlr3learners.liblinear](https://github.com/mlr3learners/mlr3learners.liblinear) | `LiblineaR` | `LiblineaR`
| [mlr3learners.earth](https://github.com/mlr3learners/mlr3learners.earth) | `earth` | `earth`
| [mlr3learners.randomForest](https://github.com/mlr3learners/mlr3learners.randomForest) | `randomForest` | `randomForest`
| [mlr3learners.dbarts](https://github.com/mlr3learners/mlr3learners.dbarts) | `dbarts` | `bart` |
| [mlr3learner.ctree](https://github.com/mlr3learners/mlr3learner.ctree) | `partykit` | `ctree`
| [mlr3learners.ksvm](https://github.com/mlr3learners/mlr3learners.ksvm) | `kernlab` | `ksvm` 
| [mlr3learners.lightgbm](https://github.com/mlr3learners/mlr3learners.lightgbm) | `lightgbm` | `lgb.train`, `lgb.cv`

### In progress

| mlr3 package | upstream package | package functions |
| ------------ | ---------------- | ----------------- |
| [mlr3learners.gbm](https://github.com/mlr3learners/mlr3learners.gbm) | `gbm` | `gbm` 
| [mlr3learners.Rborist](https://github.com/mlr3learners/mlr3learners.Rborist) | `Rborist` | `Rborist`
| [mlr3learners.countglm](https://github.com/mlr3learners/mlr3learners.countglm) | `stats` | `glm`
| [mlr3learners.h2o](https://github.com/mlr3learners/mlr3learners.h2o)| `h2o` |`h2o.glm`, `h2o.glrm`, `h2o.gbm`, `h2o.randomForest`, `h2o.deeplearning`

# Installation

It is possible to have a CRAN-like installation via `install.packages()` by installing the learners from [mlr3learners.drat](https://github.com/mlr3learners/mlr3learners.drat). 