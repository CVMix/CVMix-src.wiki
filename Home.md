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
1. Policies for github/git
    1. Size/nature of commits
    * Branch names
    * Quality control
      - Regression tests
      - Using existing tests
      - Creating new tests
      - Code documentation
    * Procedures for read-only users (general public)
      - Forking for your own development (needed for new members)
    * Procedures for committing code (read-only users and write-access developers)
      - Using branches
      - Pushing bug fixes (rapid-response pull requests)
      - Pushing a feature request
      - Pushing candidate modules (more strictly reviewed pull requests)
      - Pull requests
    * Becoming a write-access developer
1. Development Guidelines
    1. Consistent naming for modules, procedures, variables, etc
    * Chapter for CVMix scientific description
1. How to compile CVmix
1. How to develop a new physics module
    1. Structure
    * Documentation
    * Tests
    * Submission process