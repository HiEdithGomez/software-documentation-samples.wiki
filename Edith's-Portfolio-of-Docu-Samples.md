# Welcome to My Page
## This is what I learn
### In this documentation, I will be practicing how to write documentation.

# Table of Contents
1. [Creating a Table](#Creating-a-table)
2. [Creating an Image](#Creating-an-image)
3. [Creating a Mail Link](#Creating-a-mail-link)

## Creating a table

Tables are hard to open in mobile phones because they're not mobile-friendly.

|Name|Breed|Age|
--- | --- | ---
|Bones|GSD|4yrs|

Not every wiki editor is the same. Some will have integrated plug-ins that make it easier.

## Creating an image

Go to Code > Upload existing file > Upload Image > Commit > Copy link address > Paste in wiki
![This is Bones.](https://github.com/HiEdithGomez/software-documentation-samples/blob/main/photo_2022-10-17_10-29-38.jpg)

## Creating a mail link

If you have any questions about my dog, please [contact me](mailto:edith10435@gmail.com).

## How to Use a Style Guide

* How do we keep everything in the same style? Everyone has preferences.
* Every company has a different style/tone
* Who is the audience?
* Style is the voice of the document
* This content is part of the software product but will be seen as a big part of the face of the company in the customers' eyes
* You need to be consistent 
* Multiple writers means you have to stick to one style

To create a guideline:
* Start defining rules
* How will a bulleted list look like?
* After every paragraph, it needs a blank paragraph before the next line
* You will have a Style Guide document at the end with all these rules

Result of following style guide:
* Well organized
* Simplicity
* Conciseness
* Precision

## Good Organization/Structure
* Decide which is best: lists, bulleted lists, numbered lists, tables
* What are the pros and cons? If tables, what happens when the user is reading on mobile device? Is it legible?

## Conciseness
* Link info instead of copying (better for maintenance)
* No redundancies 
* Use visual aids (charts, graphs, diagrams, screenshots)

## Simplicity
* Simple language and grammar
* Short sentences
* Positive formulations

## Precision
* Check for correctness
* Use consistent terminology
* Software documentation is LEGALLY BINDING
* It is the single source of truth
* Cross-check and validate everything you are told
* Any change in product needs to be reflected in the documentation

## Verb Choice
* Use precise words
* Careful when using "can" or "may"
* Must, must not, should, should not, may
* Avoid contractions (can't, musn't)
* Avoid humor
* Do not assume gender

## Active voice, present tense

## Use spell checker
* Ask a native speaker to proof readg

## UI messages, text on screen
* Who is the target audience?

# Structured Writing
* We need ways to organize a large number of documents/pages/resources
* Documentation needs to be **obvious** and **intuitive**
* Structured writing makes it easier to spot gaps 
* Users want personalized experiences (we do not want to give them a book to read about how to use something)
* Think of the audience - does a normal user need to know admin stuff?
* Structure gives you scalability

## Structured Writing Definition
* It's a form of technical writing that uses and creates structured documents
* Information blocks: common documentation types; structural components
* There's about 200 common block types

## Common information types
* There are 7 common info types:
1. concept
2. procedure
3. process
4. principle
5. fact
6. structure
7. classification

## Using XML to structure writing
* XML = extensive markup language
* modern technical writing is impossible without XML knowledge
* depending on the industry, you may have to come up with your own structure types
* DITA XML - common standard in tech industry
* DITA - Darwin Information Typing Architecture
* Very popular in software industries
* There are 3 basic information types used in DITA:
1. concept - conceptual info
2. task - express info about a sequence of steps
3. reference - bundle reference types of info (credentials, comments, etc)
* DITA topics are assembled into documents using DITA maps

## How to structure an unstructured environment
* Define and use topic templates to represent the structure of the info you have
* You invent your own tools and templates

## Structuring documents in MS Word
* MS is the go-to for quick documentation
* Great for small documents
* It is also a NIGHTMARE for technical writers
* MS is not recommended
* It does not scale or transform well
* You will waste a lot of time down the road fixing things when your document grows larger

## Concept
* Use it to provide conceptual information
* Answers the question, "What is this?"
* Not HOW
* Audience: new user
* Example: start with a SUMMARY to grab attention; 1 sentence to give an answer; followed by a DETAILED OVERVIEW

## Task
* Use it to provide instructional info
* Answers the question, "How to do this?"
* Audience: user who knows what this is, but not how to use it
* Example: start with SUMMARY; followed by PREREQUISITES (mandatory steps/resources/knowledge); followed by STEPS (precise, clear steps. This is hard to do even for senior writers. Try to avoid substeps. Stick to one possible path. Rule of thumb: no more than 10 steps. If it's more, you need to rethink. This is more than one topic. SIMPLICITY. Should deliver ONE result.); followed by RESULT (reconfirm that they did everything right.); followe by EXAMPLE (sometimes readers skip to this part. Whenever possible, always provide an example).

## Reference
* Use it to provide additional information, e.g. table of reference values
* Audience: experienced user
* Ask yourself this question: If I already know all the concepts/tasks, can I print out this reference document and use it next time I need to perform a set of steps
* Provide a SUMMARY that explains what the reference is, then provide the content in any way that you see fit will best serve the target audience

## Structured writing in GitHub wiki
* Can scale to large documents
* Produces HTML output
* Integrates well with JIRA, which is very popular
* Wikis are great, but NOT structured documents
* You can overcome by presenting templates to these wikis
* Example: use title elements in wiki, create several wiki pages while staying in the same wiki environment; even with a long page of info, you can create links to jump to the content (easier to search through); or more consumable, small pages (easy to read and link to outside of this environment)

## Example of a structure wiki page in GitHub
* Here is the [instructor's example](https://github.com/JordanStanchev/Getting-Started-as-User-Assistance-Developer/wiki/Jordan-Stanchev---Instructor's-Example).
* Make sure the audience knows who this was intended for
* Don't forget about document maintenance 