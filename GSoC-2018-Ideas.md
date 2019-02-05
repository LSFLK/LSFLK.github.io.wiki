# Introduction

This is the list of ideas for students wishing to apply for Google Summer of Code 2019. For more information on how to apply, see the [GSoC 2018 Student Instructions](GSoC-2018-Student-Instructions). This list is here for inspiration and to give students an idea of what directions may be good for LSF.

If you want to pursue an idea listed here, you should contact us on our
[mailing list](https://groups.google.com/forum/#!forum/lsf-gsoc) and discuss it. 

The list is organized as follows:

<dl>
  <dt>Priority Projects</dt>
  <dd>Projects that are considered important in our roadmap.</dd>

  <dt>Research & Development Projects</dt>
  <dd>Proposed innovative solutions </dd>

  <dt>Collaborative  Projects</dt>
  <dd>As a Umbrella foundation, We are warmly welcome opensource organizations to make 
      collaborative projects with us.   
 </dt>

  <dt>Ideas Prompts</dt>
  <dd>Come up with your own idea.</dd>
</dl>

The order of ideas in this list has no bearing to the chances of an idea to be
accepted. All of them are equally good and your chances depend on the quality
of your application. Also do not worry if there are no mentors assigned to a given idea. If the application is good, we will find a mentor. As already said, you can very well submit your own idea
not listed here.

# Submitting Your Own Idea

You can apply with something completely different if you like. The best project
for you is one you are interested in, and are knowledgeable about. That way,
you will be the most successful in your project and have the most fun doing it,
while we will be the most confident in your commitment and your ability to
complete it.

If you do want to suggest your own idea, please [discuss
it](https://groups.google.com/forum/#!forum/lsf-gsoc) with us first, so we can determine if
it is already been implemented, if it is enough work to constitute a summer's
worth of coding, if it is not too much work, and if it is within the scope of
our project.

**Please use the below Idea Template to Mention Ideas:**

## Title

**Idea**

(Specify your idea with proper explanation)

**Status**

(What is the Status of this Idea in the LSF Community currently, previous
work done and Issues)

**Involved Software**

(Any other Software Involved that would be required to implement your idea)

**Difficulty**

(Advanced, Intermediate, or Beginner and any specific comments on the
difficulty)

**Prerequisite Knowledge**

(Any prerequisite knowledge or approach needed)

**Research output**

(Innovation and uniqueness of the concept/project )

# Potential Mentors

If you are willing to mentor, please add yourself here. Also please register at
https://summerofcode.withgoogle.com and add your email that you registered
with. Finally, list your name with any
projects below that you would be willing to mentor.

* Tharindu Peiris - tharindup@opensource.lk
* Tharanga Rajapaksha - tharangar@opensource.lk 
* Anushka Bandara - anushkab@opensource.lk 
* Yujith Isura - yujithi@opensource.lk 
* Clement Fernando - clementf@opensource.lk 

# Table of Contents

<!-- Generate the TOC below with (https://github.com/thlorenz/doctoc):

doctoc --title " " GSoC-2019-Ideas.md

-->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
 

- [High Priority](#high-priority)
  - [Assumptions](#assumptions)
  - [Speed: Improve SymEngine - SymPy Integration](#speed-improve-symengine---sympy-integration)
- [Mathematics Projects](#mathematics-projects)
  - [Integration](#integration)
  - [Solvers](#solvers)
          - [GSoC 2014 Project: Harsh Gupta](#gsoc-2014-project-harsh-gupta)
          - [GSoC 2015 Project: Amit Kumar](#gsoc-2015-project-amit-kumar)
          - [GSoC 2016 Project: Kshitij Saraogi | GSoC 2016 Project: Shekhar Rajak](#gsoc-2016-project-kshitij-saraogi--gsoc-2016-project-shekhar-rajak)
  - [Group theory](#group-theory)
  - [Risch algorithm for symbolic integration](#risch-algorithm-for-symbolic-integration)
  - [Ordinary Differential Equations](#ordinary-differential-equations)
  - [Series expansions](#series-expansions)
  - [Probability](#probability)
  - [Cylindrical algebraic decomposition](#cylindrical-algebraic-decomposition)
  - [Efficient Groebner bases and their applications](#efficient-groebner-bases-and-their-applications)
  - [Multivariate polynomials and factorization](#multivariate-polynomials-and-factorization)
  - [Univariate polynomials over algebraic domains](#univariate-polynomials-over-algebraic-domains)
  - [Concrete module: Implement Karr algorithm, a decision procedure for symbolic summation](#concrete-module-implement-karr-algorithm-a-decision-procedure-for-symbolic-summation)
  - [Linear Algebra: Tensor core](#linear-algebra-tensor-core)
  - [Implementation of vector integration](#implementation-of-vector-integration)
- [Physics Projects](#physics-projects)
  - [Symbolic quantum mechanics (`sympy.physics.quantum`)](#symbolic-quantum-mechanics-sympyphysicsquantum)
  - [Classical Mechanics: Implement an O(N) Equation of Motions Method](#classical-mechanics-implement-an-on-equation-of-motions-method)
  - [Classical Mechanics: Efficient Equation of Motion Generation with Python](#classical-mechanics-efficient-equation-of-motion-generation-with-python)
  - [Classical Mechanics: Efficient Equation of Motion Generation with C++](#classical-mechanics-efficient-equation-of-motion-generation-with-c)
  - [Classical Mechanics: Generalize the Equation of Motion Generation Classes](#classical-mechanics-generalize-the-equation-of-motion-generation-classes)
  - [Classical Mechanics: Autolev Parser](#classical-mechanics-autolev-parser)
- [Computer Science, Graphics, and Infrastructure Projects](#computer-science-graphics-and-infrastructure-projects)
  - [Code Generation](#code-generation)
  - [Parsing](#parsing)
  - [Benchmarks and performance](#benchmarks-and-performance)
  - [Improve the plotting module](#improve-the-plotting-module)
- [User Application Projects](#user-application-projects)
  - [SymPy Live and SymPy Gamma (on Google App Engine)](#sympy-live-and-sympy-gamma-on-google-app-engine)
- [SymEngine Projects](#symengine-projects)
  - [Polynomials and the rest of SymEngine](#polynomials-and-the-rest-of-symengine)
  - [Improve SymPy integration](#improve-sympy-integration)
  - [Implement solvers for SymEngine](#implement-solvers-for-symengine)
  - [Improve Ruby wrappers](#improve-ruby-wrappers)
- [Idea Prompts](#idea-prompts)
- [Other Related Projects](#other-related-projects)
  - [Theano](#theano)
  - [PyDy](#pydy)
- [Non-Ideas](#non-ideas)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# High Priority

## Assumptions

**Idea**

The project is to completely remove our old assumptions system, replacing it
with the new one. The difference between the two systems is outlined in the
first two sections of [this blog
post](http://matthewrocklin.com/blog/work/2013/02/05/Assuming).

This project is challenging. It requires deep understanding of the core of
SymPy, basic logical inference, excellent code organization, and attention to
performance.  It is also very important and of high value to the SymPy
community.

Numerous related tasks are mentioned in the "Ideas" section.

**Status**

There has been a signficant amount of merged and unmerged work on this topic. A
list of detailed issues can be found at [this
issue](https://code.google.com/p/sympy/issues/detail?id=3631). You should take
a look at the work started at https://github.com/sympy/sympy/pull/2508.

**Involved Software**

None

**Difficulty**

Advanced

**Prerequisite Knowledge**

Number theory, Boolean algebra, etc.


## Speed: Improve SymEngine - SymPy Integration

SymPy can be slow. SymEngine provides a very fast implementation of core symbolic algorithms, and SymPy should use it to gain speed.

See here for more details:

https://github.com/sympy/sympy/wiki/GSoC-2018-Ideas#improve-sympy-integration

# Mathematics Projects

## Integration

**Idea**

Finish the implementation of the Rubi integrator. 
The issue related to the GSoC 2017 is https://github.com/sympy/sympy/issues/12233

**Status**

The current code is located in `sympy/integrals/rubi`, it only support Python version 3.6,
it requires the external dependency [MatchPy](https://github.com/HPAC/matchpy).
Unfortunately there is still a lot of work to do, as the rules may raise exceptions or
give wrong results. Furthermore, we need to support versions of Python other than 3.6.

Reports from the GSoC 2017:
1. https://parsoyaarihant.github.io/blog/gsoc/2017/08/28/GSoC17-Final-Report.html
2. https://github.com/sympy/sympy/wiki/GSoC-2017-Report-Abdullah-Javed-Nesar:-Rule-based-Integrator

**Prerequisite knowledge**

Some familiarity with Wolfram Mathematica can be helpful.

## Pattern Matching with MatchPy

**Idea**

In order to use the RUBI ruleset for symbolic integration, we planned to use the efficient many-to-one pattern matching algorithms provided by MatchPy. To increase the performance of many-to-one matching, MatchPy allows to generate code, instead of using native Python data structures, similar to how a parser generator generates code to parse a grammar.

