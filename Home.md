**Brainstorm - how could Machine-Learning/Neural Nets be used to assist programmers?**

Just some questions and ideas that were mentioned in an IRC discussion.

programmers problems:-
- ‘naming is hard’, - conflict over naming conventions
- also navigation - searching source bases for similar functions,
are these closely related? a programmer will think of their own ‘most obvious’ name for a specific function (based on what it does) but it will almost never be exactly the same between two people.

What here has been tried already, what is possible?


**NN's work best with labelled data (input/output pairs), what suitable training data could be extracted from sourcecode?**

- see: word-vectors, thought-vectors, [word embedding](https://en.wikipedia.org/wiki/Word_embedding)
- see: [shape analysis](https://en.wikipedia.org/wiki/Shape_analysis_(program_analysis))
    - could something like 'sourcecode thought-vectors' be computed?
    -traverse the AST, or the call-graph

- Revisions/Version Control - (see [gource](http://gource.io)) consider source code as evolving time-series,data? predict future from past state of a source base? 

- unit tests? sample input/output pairs?   functions and inverse functions? (encoder vs decoder?)

**‘naming' - Similarity to translation?** 

- each programmer has a different mental map that influences their own naming choices.

Could source-code be analyzed (correlation between function names, variable names, function 'shapes' (AST?)) to build intuition about each programmer's naming schemes, in order to translate between one and another.

- Could source-code be made truly 'multi-lingual' (e.g. equally easy for english-speakers, mandarin speakers etc with no bias toward one region)

**Similarity to navigation task?s**

- see 'document summarisers', 'sentiment analysis', extracting keywords from document

- could approches like this help sourcecode navigation (are those just trivial to run on existing sourcecode documentation anyway).


**Manually maintaining documentation and sourcecode is a potential source of error**

- see the NN's that give meaningful textual descriptions of images:   Could an AI be trained to give meaningful summaries of what a peice of code does? (as such being an 'auto-documenter' , that is guaranteed to be in sync?)

 - misleading comments are a hazard..

 - maybe a programmer could be encouraged to re-work variable names etc until such an auto-documenter produces useful insights.



**Is machine learning even useful for programming?**

- machine learning/neural networks are allowing computers to do things that they have traditionally been incapable of, as such it is getting a lot of attention (covering fresh territory), 

- however programming is *symbolic* and logical 

- perhaps the existing directions are sufficient (e.g. improvements in type systems).

- see: symbolic AI vs statistical/data-driven AI ('the symbolists'.. ')


**Is this a potentially useful use of machinelearning/AI?**

- programmers know about their 'own problems',e.g. friction in collaborations, differences of opinion, naming..  

- however in the 'big picture',perhaps programming is not 'so critical', whilst being 'difficult', there are probably enough human programmers in the world? 

 -  it is still hard to get teams together due to competition/rivalry, rather than an actual shortage of programmers (e.g. many rivals with different ideas spread the programming bandwidth thinner) ?

- Anything that saves energy is useful to the world (e.g. delivery bots can save energy compared to bigger vehicles with human drivers, they can work slower at night , leading to fuel savings..)

**What are the potential savings from applying NN's to programming problems?**

- symbolic AI vs NNs, other progress with programming languages

- are older languages a lost cause, and greater progress is possible by refining type-systems that allow programmers to encode requirements and specifications more precisely?

 (e.g: see constructors/destructors as a solution to init/cleanup code,   Rust as a solution to C++ pointer bugs,  'Option types' as a solution to error checking)

 ( - see the view that 'any need for comments is bad', although this might be an oversimplification)
.. or are the huge accumulated sourcebases a great resource for data-mining?
