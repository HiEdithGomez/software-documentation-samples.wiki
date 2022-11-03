# What is DITA?
* **Darwin Information Typing Architecture**
* XML data model used to structure documentation (authoring and publishing)
* makes it easy to edit and publish your content
* "Darwin": uses principles of specialization and inheritance (analogous to Darwin's concept of evolutionary adaptation)
* "Information": each topic has a defined primary objective and structure
* "Architecture": DITA is an extensible set of structures

# Who defines DITA?
* Oasis Open
* OASIS DITA Technical Committee dictates the DITA standard
* there are a lot of stakeholders (companies who use DITA internally)

# DITA specification
[Specification](https://docs.oasis-open.org/dita/dita/v1.3/errata02/os/complete/part3-all-inclusive/introduction/about-the-dita-specification-learningTraining.html)
* 3 parts:
* 1 Base Edition
* 2 Technical Content Edition
* 3 All-inclusive Edition

# Why do we need structured writing?
* organize LARGE amounts of material
* consistency with users
* intuitive and obvious answers
* completeness
* coordination among groups of writers
* targeting to different audiences
* efficiency with which documentation can be understood and used

# Information Types
* There are well over 200 types, the most common are:
* Concept
* Procedure
* Process
* Principle
* Fact
* Structure
* Classification

# Information Types in DITA
* Concept
* Task
* Reference
* + loads more
* You can also define your own custom information type templates as needed

# Type 1: Concept
* Answer "What is..." questions
* Background/Overview information
* [How to write a concept section in DITA](https://docs.oasis-open.org/dita/v1.2/os/spec/common/concept2.html#concept2)

# Type 2: Task
* Answer "How do I...?" questions
* Explain ONLY one task!
* How to complete a procedure to accomplish a specific goal
* Describe steps
* Describe context
* Describe prerequisites
* Describe expected results
* Then an example and expected next steps for a task
* [How to write a task section in DITA](https://docs.oasis-open.org/dita/v1.2/os/spec/common/task2.html#task2)

# Type 3: Reference
* Describes factual materials
* e.g. commands in a programming language
* Suitable for biographies, catalogs, lists of ingredients for recipes, etc.
* [How to write a reference section in DITA](https://docs.oasis-open.org/dita/v1.2/os/spec/common/reference2.html#reference2)

# Authoring in DITA POV
* 80% of info types will be Task usually
* Deliverables structure is organized outside the topic - via maps
* Implies strict writing rules - there are validation errors to keep rules in place
* Modularized and reusable content (e.g. don't say "take a look at page 3"; that is not reusable)
* Write CONTEXT-FREE - don't expect the content placement to remain the same from start to production

# Information Architect POV
* Focus on content reusability
* Flexible content
* Don't copy and paste - reuse sections as necessary; you will only have to edit ONCE and it will appear everywhere you reference that content (this is an automatic feature)
* Linking strategies - across deliverables, between maps, between topics
* Automatically generated links or manually inserted links
* You will be able to filter/flag your final deliverable to output a deliverable to cater to a specific audience - there is a set of PROFILING VALUES that you can set so only partial content is delivered based on who the deliverable is intended for
* Fine-tune personalized user guides using profiling values - this is a massively valuable feature of DITA
* Construct taxonomies for the purpose of constructing controlled vocabularies, or defining new classification subjects (metadata) for your content
* You will be able to define rules that cannot be broken as the author is writing the documentation 

# Editor: Oxygen XML
* Tool to write DITA
* Scales well
* Open LARGE XML documents
* Intuitive to use