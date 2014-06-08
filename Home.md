The primary purpose of this wiki is to house the CVMix Developer's Guide document.

# Table of contents
1. [Purpose of This Developers Guide](https://github.com/CVMix/CVMix-src/wiki/Purpose-of-this-Developers-Guide)
    1. [How to contribute to CVMix, a 5 step process](https://github.com/CVMix/CVMix-src/wiki/Purpose-of-this-Developers-Guide#how-to-contribute-to-cvmix-a-5-step-process)
    * [Who’s who?](https://github.com/CVMix/CVMix-src/wiki/Purpose-of-this-Developers-Guide#whos-who)
1. [Structure of a CVMix module / how to call CVMix from an OGCM](https://github.com/CVMix/CVMix-src/wiki/Structure-of-a-CVMix-module#encapsulation-of-variables-in-a-column)
    1. [Sequence of calls (init, calc, finalize)](https://github.com/CVMix/CVMix-src/wiki/Structure-of-a-CVMix-module#sequence-of-calls-init-calc-finalize)
    * [Passing/setting  parameters](https://github.com/CVMix/CVMix-src/wiki/Structure-of-a-CVMix-module#passingsetting--parameters)
    * [Encapsulation of variables in a column](https://github.com/CVMix/CVMix-src/wiki/Structure-of-a-CVMix-module#encapsulation-of-variables-in-a-column)
    * [Low level calls vs CVMix data structures](https://github.com/CVMix/CVMix-src/wiki/Structure-of-a-CVMix-module#low-level-calls-vs-cvmix-data-structures)
1. [Policies for GitHub/git](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git)
    1. [Size/nature of commits](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#sizenature-of-commits)
    * [Branch names](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#branch-names)
    * [Quality control](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#quality-control)
      - [Regression tests](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#regression-tests)
      - [Using existing tests](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#using-existing-tests)
      - [Creating new tests](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#creating-new-tests)
      - [Code documentation](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#code-documentation)
    * [Procedures for read-only users (general public)](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#procedures-for-read-only-users-general-public)
      - [Forking for your own development (needed for new members)](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#forking-for-your-own-development-needed-for-new-members)
    * [Procedures for committing code (read-only users and write-access developers)](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#procedures-for-committing-code-read-only-users-and-write-access-developers)
      - [Using branches](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#using-branches)
      - [Pushing bug fixes (rapid-response pull requests)](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#pushing-bug-fixes-rapid-response-pull-requests)
      - [Pushing a feature request](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#pushing-a-feature-request)
      - [Pushing candidate modules (more strictly reviewed pull requests)](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#pushing-candidate-modules-more-strictly-reviewed-pull-requests)
      - [Pull requests](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#pull-requests)
    * [Becoming a write-access developer](https://github.com/CVMix/CVMix-src/wiki/Policies-for-GitHub-and-git#becoming-a-write-access-developer)
1. [Development Guidelines](https://github.com/CVMix/CVMix-src/wiki/Development-Guidelines)
    1. [Consistent naming for modules, procedures, variables, etc](https://github.com/CVMix/CVMix-src/wiki/Development-Guidelines#consistent-naming-for-modules-procedures-variables-etc)
    * [Chapter for CVMix scientific description](https://github.com/CVMix/CVMix-src/wiki/Development-Guidelines#chapter-for-cvmix-scientific-description)
1. [How to Compile CVMix](https://github.com/CVMix/CVMix-src/wiki/How-to-Compile-CVMix)
1. How to develop a new physics module
    1. Structure
    * Documentation
    * Tests
    * Submission process