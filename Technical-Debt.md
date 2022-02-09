Technical debt
==============

What it is?
Ward Cunningham 1992
Metaphor:
* borrowing money
* paying a debt back (refactor or replace code)
* paying interest
* debt conversion (replace current solution with "good but not perfect" one
* claiming bankruptcy

What is: cost of additional rework caused by choosing easy solution instead of better.

Reasons.
=======
* Business pressure.
* Lack of process/understanding

Types.
=====
Unavoidable debt
Strategic debt
Tactical debt
Incremental debt
Inadvertent (naïve) debt

Design/Architectural debt
Code quality debt
Testing debt
Knowledge distribution and documentation debt
Environmental debt
Monetary debt


Risks.
=====

Not a bad thing. Question of pay me now or pay me later.
It costs money! Also time and effort to the business.
"Most companies have to spend 80% of their software development budget maintaining code"
Dangerous if it's not payed
A silent killer
Hides problems and leads to other problems
Leads to uncontrollable codebase, extremely specialized developers and inflexible product.

How to get signal from hidden technical debt
============================================

Decreased velocity
Increase in testing
The loss of productivity/motivation
Postponed releases
Low code coverage
Increase in bugs / support cases
Heavy stress on approaching dead lines 
Being scared of changing anything
Adding new feautures cost more and more
Sonar reports

Evil hacks / wrong design
Wrong choice of technology
Unreadable code
Bad smells
Using cost libraries

Measurement
===========

Errors & Warnings
Code Dups
Code Coverage
Gut Feeling

Story Probing

Formulas

What not to do
==============

Hire more to keep speed the same.

What to do with the technical debt.
==================================
* Ignore and pay interest
* Pay the debt
* Claim the bankruptcy

* Strategic Design
* Merciless Refactoring
* Fast Automation
* Share Knowledge
* Slow Down to Go Fast
* Clean Code Principles
* Clear Definition of Done
* Test Driven Development
* Fail Fast (Peer Review, Code Review, Tests first)
* Limit Work-n-Progress
* Fix Constantly

Live with it

* Minimal Iteration Debt Payment (4hrs per week)
* Buffer Tasks (10% of time refactoring)
* Clean up Releases
* TD backlog (visible, trackable cost, no mixture / 2 backlogs (hard to prioritize), customers may not understand the real benefits os a tech task, very expensive changes must always be approved by business)

Monitoring Debt
===============

* Code Coverage
* Cyclomatic Complexity
* Coupling

* Clean Constantly
* Fix Root Causes
* Follow the Boy Scout Rule
* Never Make Intentional Mess
* Never Ask Permission to Do Your Job Correctly