

Just some questions and ideas that were mentioned in an IRC discussion.
I don't personally think neural nets are a magic bullet for all problems, or that AGI is close. Personally I'm more interested in narrow-AI in spatial/graphical contexts. Narrow-AI will give humans more time for creative work (like programming). Some interesting thoughts & questions did spring to mind though.

programmers problems:-
- ‘[naming is hard](http://hilton.org.uk/blog/why-naming-things-is-hard)’, 
- conflict over [naming conventions](https://en.wikipedia.org/wiki/Naming_convention_(programming))
- also [navigation](https://en.wikipedia.org/wiki/Category:Code_navigation_tools)- searching source bases for similar functions,
are these closely related? a programmer will think of their own ‘most obvious’ name for a specific function (based on what it does) but it will almost never be exactly the same between two people.
- collaboration issues: [the mythical man month](https://en.wikipedia.org/wiki/The_Mythical_Man-Month), 
- the gap between a spec and an implementation.
- team sizes, [Dunbar's_number](https://en.wikipedia.org/wiki/Dunbar's_number) 

- What here has been tried already, 
- what is possible?
- obviously going from a [natural-language](https://en.wikipedia.org/wiki/Natural_language) spec to implementation is [AGI](https://en.wikipedia.org/wiki/Artificial_general_intelligence). there would be many practical smaller solutions between the present, and this long term goal (which may never be possible)

**Other links from the channel discussion**
- [automated programming](https://blog.tomrochette.com/agi/automated-programming),[automated refactoring](https://blog.tomrochette.com/agi/automated-refactoring?),[constructing functions](https://blog.tomrochette.com/agi/constructing-functions), [seed ai](https://blog.tomrochette.com/agi/seed-ai)
- [ai channel wiki](https://drive.google.com/drive/folders/0B6dprL_WFmlbfmZ5cFZKeXNFa3QyMVg4REdNUVhzX04zWkFFZEYtSTY4ckJiN2NwU1ZKdlU)
- [rawcell](https://rawcell.com/), discussion was with this person mostly.

**NN's work best with labelled data (input/output pairs), what suitable training data could be extracted from sourcecode?**

- see: word-vectors, thought-vectors, [word embedding](https://en.wikipedia.org/wiki/Word_embedding)
- see: [shape analysis](https://en.wikipedia.org/wiki/Shape_analysis_(program_analysis))
    - could something like 'sourcecode thought-vectors' be computed?
    -traverse the AST, or the call-graph

-  are the huge accumulated sourcebases we have a great resource for data-mining?


- Revisions/Version Control - (see [gource](http://gource.io)) consider source code as evolving time-series,data? predict future from past state of a source base? 

- unit tests? sample input/output data pairs?   

- [functions and inverse functions](http://stackoverflow.com/questions/13404208/in-pure-functional-languages-is-there-an-algorithm-to-get-the-inverse-function)? (encoder vs decoder?) 

- would it be best to use neural nets trained on source code as plain text, or on parsed [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree)? (.. i.e. preprocessed with well defined symbolic rules, so the NN's don't have to retroactively figure these trivialities out).

** Data labelling: could existing source code be enhanced to train AI? **

- could programmers studying or documenting existing sources do so in a manner that generates further training data for AI. see also 'example code'.

**decompilers & reverse engineeing**

- source code and compiled binaries: could nets be trained with source(net output) and compiled code (net input) to make better [decompilers](https://en.wikipedia.org/wiki/Decompiler) . See [software archeology] (https://en.wikipedia.org/wiki/Software_archaeology). Could such training assist inter-programming-language translation/transpiling .


**naming - Similarity to machine-translation?** 

- see [machine translation](https://en.wikipedia.org/wiki/Machine_translation)

- each programmer has a different mental map that influences their own naming choices.

- Could source-code be analyzed (correlation between function names, variable names, function 'shapes' (AST?)) to train a neural net with intuition about each individual programmer's naming schemes, in order to translate between one and another.

- Could source-code be made truly 'multi-lingual' (e.g. equally easy for english-speakers, mandarin speakers etc with no bias toward one region)

**neural-net trained autocomplete?**

- would this just yield very bad [cut and paste programming](https://en.wikipedia.org/wiki/Copy_and_paste_programming)

**Similarity to navigation tasks ?**

- see [document summarisers](https://en.wikipedia.org/wiki/Automatic_summarization), [bag of words](https://en.wikipedia.org/wiki/Bag-of-words_model), [sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis), 

- could approches like this help sourcecode navigation (are those just trivial to run on existing sourcecode documentation anyway).

- could a document summariser style approach generally be used to give hints about what lies in a big source  directory tree? (see UI's where OS's try to give hints about a folder's content, e.g. contained image thumbnails)

**documentation , comments**

- see [need for comments](https://en.wikipedia.org/wiki/Comment_(computer_programming)#Need_for_comments)

- Manually maintaining documentation and sourcecode is a potential source of error - [problems with documentation](http://wiki.c2.com/?ProblemsWithDocumentation), similar hazard for comments.

- see the NN's that give meaningful textual descriptions of images( image<->thought vectors) :  
-  Could an AI be trained to give meaningful summaries of what a peice of code does? (as such being an 'auto-documenter' , that is guaranteed to be in sync?)

 - maybe a programmer could be encouraged to re-work variable names etc until such an auto-documenter produces useful phrases instead of garbage. (like a sort of semi-automated [pair programming](https://en.wikipedia.org/wiki/Pair_programming).


**Is machine learning even useful for programming?**

- see [symbolic ai](https://en.wikipedia.org/wiki/Symbolic_artificial_intelligence),  [type systems](https://en.wikipedia.org/wiki/Type_system), 

- machine learning/neural networks are allowing computers to do things that they have traditionally been incapable of, as such it is getting a lot of attention (covering fresh territory), 

- however programming is *symbolic* and logical 

- perhaps the existing directions are sufficient (e.g. improvements in type systems).

- state of the art in code search? haskell type system: [hoogle](https://www.haskell.org/hoogle/) seems very useful, as does [haskell holes](https://wiki.haskell.org/GHC/Typed_holes).  also see other increasingly 'mathematical' approaches (proofs [ADGA](https://en.wikipedia.org/wiki/Agda_(programming_language)) .. [logic programming](https://en.wikipedia.org/wiki/Logic_programming)  attempts to combine logic-programming and functional-programming, e.g [shen](http://shenlanguage.org) )

**Illustrating/visualizing**

- [text to image synthesis using thought vectors](http://www.creativeai.net/posts/cM7SoPHeMZDSuiLxc/text-to-image-synthesis-using-thought-vectors) Imagine generating icons from common names held in source code. Are there ways to close the gap between text (taking mental effort to comprehend) and images (more instantly emotive). people recognise icons quicker than reading? could such renderings be done *specific to each programmers own 'mental map'? would this be any better than simply rendering flow charts/call graphs etc.

**Is this a potentially useful use of machinelearning/AI?**

- programmers know about their 'own problems',e.g. friction in collaborations, differences of opinion, naming..  

- however in the 'big picture',perhaps programming is not 'so critical'. Whilst being considered 'difficult', there are probably enough human programmers in the world? Software has [massive economies of scale](https://en.wikipedia.org/wiki/Economies_of_scale)

- see [moravecs paradox](https://en.wikipedia.org/wiki/Moravec%27s_paradox), where does programming sit here in terms of difficulty? An intellectually hard symbolic task; relies on huge 'common sense' e.g. contextual real-world information needed to interpret a spec.

 -  Is it still hard to get teams together due to competition/rivalry, rather than an actual shortage of programmers (e.g. many rivals with different ideas spread the programming bandwidth thinner, and it is still hard to find the people who can do something [first or best](https://techcrunch.com/2010/09/14/first-best/) ) ?

- Anything that saves energy is useful to the world (e.g. [delivery bots](http://www.telegraph.co.uk/technology/2016/07/05/delivery-robots-to-replace-takeaway-drivers-in-london-trial/) can save energy compared to bigger vehicles with human drivers, they can work slower at night , leading to [fuel savings](http://www.its.leeds.ac.uk/fileadmin/documents/research/MobilityEnergyFutures_-_SelfDrivingCars.pdf)..).

- Is it just a waste of energy to use NN's for things humans can already do better.

**Symbolic vs NNs,**
- see [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language), [semantic networks/knowledge-graphs](https://en.wikipedia.org/wiki/Semantic_network) - are there intermediates between a natural-language-spec and source-code that would be a stepping stone to AGI. 

**What are the potential savings from applying NN's to programming problems?**

- symbolic AI vs NNs, other progress with programming languages.

- are older languages a lost cause; greater progress is possible by refining type-systems that allow programmers to encode requirements and specifications more precisely?

 (e.g: see constructors/destructors as a solution to init/cleanup code,   [Rust](https://en.wikipedia.org/wiki/Rust_(programming_language)) as a solution to null-pointer bugs,  'Option types' as a better solution to error checking..)

 - see the view that 'any need for comments is bad', although this might be an oversimplification
