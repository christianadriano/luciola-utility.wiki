**Project goal:** Study how utility theory can help prioritize tasks in order to decide "when to stop asking questions". This   stopping point decision is part of a human in the loop mechanism that also comprise the following intermediary decisions: which questions to ask, how many times to ask, and whom to ask.

**Software goal:** Initially, I am applying utility theory to match tasks to workers, for instance, for any given task at any given moment, which worker should take the tasks. The goal driving such decision is twofold: minimize the number of questions asked in order to locate fault within the fewest number of lines possible. 

**Data and Domain:** This is my first attempt to model the problem of "when to stop asking questions" as a sequential decision problem. For that I am using data collected in two large scale crowdsourcing experiments performed in Mechanical Turk. See paper with descriptive statistics at - https://arxiv.org/pdf/1612.03015

**Overall Approach:** 
* Compute answer utility, that can be based on any combination of attributes from questions, answers, and workers.
* Rank workers' answers by utility. 
* Select N top utility to be part of diagnosis (aggregate answers in order to locate a fault)

**Partial results:** Soon!