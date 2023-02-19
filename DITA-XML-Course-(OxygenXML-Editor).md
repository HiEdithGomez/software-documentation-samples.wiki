[DITA Specs Website](https://docs.oasis-open.org/dita/dita/v1.3/dita-v1.3-part3-all-inclusive.html)

# What is DITA?
* DITA = Darwin Information Typing Architecture
* An XML data model used for authoring and publishing purposes

***

# Benefits of DITA
* It is the de-facto XML standard for writing software documentation
* It is a standard XML to learn and manage
* Once you learn DITA, any company that uses it will need you

***

# Single sourcing in DITA
* Single-sourced output
* DITA allows you to focus on the content
* The production is separated and you can produce in multiple output formats
* You can use a free open source Open Tool Kit (OTK) to transform your DITA XML into output format you require (PDF, HTML, ePub, etc)
* No time spent on formatting, changing the size of tables, etc.
***
# Scale large documentation volumes
* DITA allows you to scale work over large documentation deliverables (literally thousands of page-long documents)
***
# Benefits of writing using DITA XML
* Can be SPECIALIZED or GENERALIZED for easier use across vendors or companies
***
# Define your own content templates
* DITA allows you to define the set of elements you want to use within a topic, even for your own unique topic templates
***
# Personalization of content
* DITA supports filtering and flagging
* You can flag certain sentences that are for one audience, and then another sentence for another audience
* Then when you output, you can set those flags to fine-tune what documentation is produced
***
# Defined semantic meaning for each DITA element
* It is a semantic language
* Each tag has a predefined meaning
* Allows high level of processes situation, such as special formatting of topic elements, automatic links generation, classification of topics with metadata for filtering and flagging of content based on rules, etc
***
# Job interview question: What are the benefits of DITA?
* Scalability, semantic meaning, personalization of content
***
# What's needed to support DITA benefits? What are the "cons" of using DITA?
* Understand structured writing 
* Information types: task, concept, reference
* What are maps and how they are structured
* Deliverables structure is organized outside the topic - via maps
* DITA Maps is how you structure all your data
* You need to start thinking in terms of maps
* Need to follow strict rules
* Everything you write needs to be modularized and reusable
* You have to write content-free: every topic is unaware of the context in which it will be used
* There are information architecture requirements
* Different levels of content reuse: deliverable, map, topic, topic element
* Linking strategies: they are automatically generated if the target topic exists
* Filtering and flagging based on profiling
* The profiling strategy is powerful
* What strategy are you using to filter and personalize to your target audience?
* Controlled vocabularies - construct taxonomies for the purpose of constructing controlled vocab's or define new classification subjects (metadata) for your content
***
# 5 Quick steps to writing in DITA XML
1. Create a DITA map
2. Choose the appropriate DITA topic type
3. Create the DITA topic
4. Reference the topic from your map
5. Transform the DITA XML into the desired deliverable output format
* Topics and Maps need to be referenced - once you create a topic, you need to reference it in the map

# Step 1: Create a DITA Map
* Why do we need a map?
* What basic elements is a map made of?
* Maps organize topics and resources into a structured collection
* They specify hierarchy and the relationships among the topics
* They provide the context in which keys are defined and resolved
* Once you have a variety of topics, you need to structure them!
* We need a nice way to present these topics to the user
* In a word document, the TOC is the only place where you see any structure - the rest is just in chronological order of how you wrote the topics, page after page
* If a topic is not referenced in the map, it is lost and will not show up in the deliverable
* How to create a map in OxygenXML:
* File > New > Map [DITA/Maps] > Give a title > Create > Click DITA Maps Manager

# Step 2: Choose the appropriate topic types
* What is a DITA topic? 
* What are the different types available to you?
* 3 Common DITA topics: task, concept, reference
* There are hundreds of predefined topics, but you can create custom ones too
* 80% of the time, topics will be of type Task; a task demonstrates HOW to do something
* Concept: what is this? set of features, definition
* Reference: anything else

# Step 3: Create a DITA topic
* In OxygenXML:
* File > New > Task [DITA/Topics] > Enter title > Create
* For beginners, always have "Full tags with attributes" turned on
* Components of a topic: **Prerequisite** ("Before you begin"), **Context** ("About this task"), **Steps** (1, 2, 3, etc.), **Results** , **Example** (a story to show steps)
* Stick to ONE task per task topic; don't try to add too much 
![](https://github.com/HiEdithGomez/software-documentation-samples/blob/main/Screenshot%202023-01-24%20164708.jpg)

# Step 4: Reference the topic from the map
* Now you have to link the map and the topic
* DITA Map Manger > Right click on Map > Append child > Reference OR Reference to currently edited file > Reference type should be "Topic reference" > Target tab > Select topic file > Insert and close

# Step 5: Transform the DITA XML into actual output
* Open the DITA Map > Click on wrench tool (Configure transformation scneario(s)) > Select the type of scenario > Apply associated
***
# DITA Elements - What makes up a DITA topic?
* Common elements in documentation topics: title, paragraphs, bulleted list, numbered list, image, bold text, italic text
* Example: Topic Task has the following tags:
* title, shortdesc (explain what the task content is about, 1 sentence summary), taskbody, context (explain the intended use of task, when you should or should not use this task, final goal, a warning if needed), steps, step, cmd
* OxygenXML editor will pre-fill the order in which all elements should appear
* To see which possible tags can be used in a certain section, place cursor after the open tag and press ENTER
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/87b4d03e1173a2332eec914e87fa7faa188ed24b/common%20dita%20map%20elements.jpg)
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/cffc8c1f77faae701c1e189799f50e6a904014fe/example%20of%20a%20dita%20map%20referencing%20a%20second%20map.jpg)
***
# Reusing content in DITA
* You can reference text and other resources (images, tables, icons, etc.)
* You do not copy and paste in DITA
* This saves on memory, editing is easier and more maintainable (you only replace one instance of the asset)
* Translation is easier - translation usually is charged by the line, so reused content costs the same as if it was written just once
* Content is more consistent 
* Pattern-oriented way of writing is what we need to show the customer - if there are patterns, the user can easily scan new documents because they know what structure to expect
* It's good to have just one SINGLE source of truth
* If you are creating different deliverables, it's nice to be able to reuse content
* **Summary: file sizes are smaller, easier to edit and maintain, consistent content that shows a pattern, cheaper to translate, can be reused for many deliverables**
* What can we reuse? Maps, Topics, Elements, Rows

1. Maps (mapref): an XML file that references topics that will be included in the deliverable
* In order to reference Map A in Map B, right-click on Map in Map Manager > Append child > Map Reference > Select Map A (will end in .ditamap) > Insert and close
* Afterwards, Map A will appear in the Maps Manager under Map B
* When you generate your deliverable, no "maps" will remain - only your topics
* Maps are only used to structure your topics, but will not exist in the output
* Reusing maps is important when collaborating on one user guide with other authors
* Create multiple reusable maps, each with different topics, work on your respective map, and then combine them at the end
* Reusability of maps allows for the distribution of work

2. Topics (topicref): reuse one topic in 2 different maps
* Go to Map 2 > Append child > Reference topic > select Topic (.dita) > Insert and close
* Afterwards, Topic will appear in Map 2

3. Topic Elements (conref): Reusing single elements is very unique to DITA - not all XML can do this
* For example, say you want to reuse the "Steps" from one topic in another topic
* Consider the topic tag (p, li, ul, shortdesc, etc)
* To give it a random ID: Right click on the tag > Generate IDs
* Afterwards, a unique ID will appear in the tag
* To give it a specific ID: Generate random ID first > Then right click on tag > Edit Attributes > Select id attribute > Change value field > OK
* Afterwards, the ID will change
* Now to reference this element in Topic B: Go to Topic B > Create the same element tag (empty) > Go to Topic A and highlight the element you want to reuse > Right click > Copy > Go to Topic B > Right click on element tag > Paste special > Paste as content reference (conref)
* Afterwards, you will see a reference to the element in Topic A
* You will see a conref tag; you will not be able to edit in here - only the original source can be edited
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/eb30b3dde6e35f9260c604ea5f49eb55bf728bdd/reusing%20a%20topic%20element.jpg)

4. Rows (conref - conrefend): Reusing rows in a table; this is a very advanced feature and not used by many
* Table types need to be the same
* Number of table columns must be the same for the 2 tables in question
* To create a table > Select where you want the table to be created > use "table" tag > Give the table a title, select num of rows and cols > Table will be ready to use
* Switch to Text mode in editor to access row you want to reuse > define an id for this row (you can give the first row an id of "FIRST_ROW" and the the last "LAST_ROW" to keep track of where the content you want to reuse starts and ends if you are reusing multiple rows (conref, conrefend)
* One you want to reference the table, you can use the "conref" and "conrefend"
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/50b32edcfbbdcee4c7dc1a2adb4f9e8fb2287d8a/reusing%20a%20table%20row.jpg)
* You will still be able to add unique rows to both tables (content that will not be shared)
***
# Profiling in DITA (audience tag)
* Personalization of content using profiling
* Allows you to produce many customized guides from one single source (like a coffee machine - it makes coffee but can produce different kinds)
* Benefits of using profiling (conditioning): ease of content reuse, possibility to define unique profiling values

* Example: Novice users will start with step A; Experience users will start with step B directly 
* Define conditions (profiles): content for new user audience will be "novice." Experienced users will be "expert."
* Apply conditions (profiles)
* <audience=novice> Novice users start with step A
* <audience=expert> Experienced users start with step B
* At build time, define which conditions will apply (novice or expert?) 
* Trigger the output generation (apply transformation scenario)
* You will receive the build output containing only the content you defined + all the non-profiled content
* Non-profiled content is always included

* **How to configure OxygenXML for using profiling:**
* Make sure all of these options are selected
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/790f4b1ff3631c5956aa2fdb8903d0ea394b2748/turn%20on%20profiling%20in%20oxygenxml.jpg)
* Open the same drop-down menu > Profiling Settings > You can define more attributes here > You can change text color based on profiles
* To assign a content block a profile, select the tag > Edit Profiling Attributes > Select Audience > OK
* In Profiling Settings > the attribute "Audience" already exists with defaults "expert" and "novice" options
* Levels of applying profiling values: Map level > Topic Level > Element Level > Tables and Table Elements Level
* 1. Map Level: If you have a map within a map (mapref) > Right click on Map > Edit Properties > Profiling > Select desired Audience > OK
* 2. Topic Level: Let's say you want to profile a Topic > Right-click on Topic > Edit Properties > Profiling Select desired Audience > OK
* If there is a Topic with Topic child, the profiling with cascade down (child will inherit Parent profile)
* 3. Element Level: Right-click on tag > Edit Attributes > Select desired audience > OK
* 4. Tables and Table Elements: 
* Case 1: Profile entire table > Right click on Table tag > Edit Attributes > Select desired audience > OK. Do not put the attribute on the "tgroup" tag otherwise, it will show an empty table when it's on the other Profile
* Case 2: Profile rows in a table > Select the Row > Edit Profiling Attributes > Select desired audience > OK
* Case 3: Profile a single cell entry > Do not profile an "entry" tag (you will get an error) > Wrap your cell content in a "p" tag > Profile the "p" tag as usual

* Generate Profiled Output
* Select the tag that you wish to be visible
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/d9259c7af4fe2ed4c6d5a33fbee400a70ec593b9/profile%20visible%20for%20output.jpg)
* Then go to Configure transformation scenario > Select format > Apply associated

# Information Architecture for technical communications
* What is information architecture? Structural design of shared information environments; the art and science of organizing and labeling websites, intranets, online communities, and software to support usability and findability
* Information architecture comes from the work of the librarians to organize their catalog
* Information architects are different from technical writers - they are two separate jobs
* Information architects have a dedicated role in a company - it's about personalizing the information for the user
* Why do we care about information architecture? It needs to be found by search engines
* Reusability is also part of information architecture
* This also impacts context switching and new people onboarding (the learning curve) - if the information is easy to find and easy to understand, the team will be more efficient
* Information architects (IA) are there to ease the work of the technical writers, they teach them what strategies to use in DITA, are trusted consultants, foster reuse, provide a consistent workplace, facilitate the creation process, reduce efforts for information creation, allow you to prepare to deliver more
* Information architecture thinking patterns for authors: target users (where does your user access the documentation?), consumption patterns (how frequently, and how much do they read your documents), product standards (what deliverables must you include for legal purposes?), update cycles (frequency of deliverables affects the process of writing)
* Example: You are a TW that needs to write documentation for a mobile app "ABC." What are your audiences? End-users, buyers & decision-makers, developers, and implementers. That is at least 4 different deliverables. Completely different information needs. What environments do these users use? App store (discovery material), Eclipse IDE (API reference lookup), Help Portal (backend integration, configuration guide), etc
* You have to organize your deliverables. Create a table/document where you lay out all your users and what deliverables they will need. Is there an overlap? What deliverable type do they need? video (embedded, YouTube link), PDF, charts, Siri (voice)
* Reuse strategies: reuse of topics, referable content, profiling (ex: for 4 different deliverables, what content can you use? what image can you reuse? what table rows can you reuse?)
* Summary for successful personalization: customer needs come first, standards must be considered, deliverables to be generated, delivery channels to be considered, organize it logically, reuse content, identify organizational patterns

# Information architecture for DITA authors
* Taxonomy: science of categorization and classification
* 3 Strategies for building a taxonomy - why do we need a taxonomy?
* Develop the correct content for your DITA subject scheme map
* You need to know what the taxonomy should look like before you start building
* What is a subject scheme map? 
* What are the benefits of using a taxonomy? everyone is on the same page on what the vocabulary means; if products names change, how do people know what you're talking about? 
* Controlled vocabularies, aggregations, SEO - how do users search for things? How do they know what to search? You can choose to use a drop-down list of preselected terms to search
* Example: You are shopping online. Where do you start? Menu, popular items listed
* Aggregate different products based on common characteristics - if you have a huge number of products in your company portfolio, clump together like products. If there is a new customer, how do they find their way on your website that offers dozens of products? Use a taxonomy. Derive a relation between products and expose this to customers. 
* People search behavior - keywords search vs navigated search
* Tools for designing a taxonomy: **xMind**; it's a mind mapping tool; sketch and define hierarchical terms, define relations, easy to visualize a taxonomy
* Governance of profiling values using subject scheme maps - scheme maps are so new, that only IA or very experienced DITA XML users utilize
* Customizing/adding a profiling value in OxygenXML: Option > Preferences > Attributes and condition sets > Profiling attributes > choose an existing attribute > Edit > You can change the display name (don't mess with attribute name) and add New value/label/description > OK
* Now when you go to edit mode, right-click on a tag > Edit Profiling attributes > select the attribute you want (kind of like Audience is an attribute, you create your own customized attributes)
* What if you want to scale? You want to use multiple profiling categories and values, that are different in each of the DITA maps you have; do you need to edit your profiling attributes every time you want to add a new one? It's a waste of time to configure all those attributes
* Solution: This is where subject scheme maps (SSM) directly in DITA come into play - this allows you to become the customer's advocate even more
* Why do we need SSM? To ensure that the author uses a precise subset of values from a large set of profiling values; there is validation support so you are notified if an undefined value is used; also if you want to add new or hide from the list of profiling values without the specialization effort; if you want to build a hierarchy of profiling attribute values and use a DITAVAL file to filter or flag the tree of values; you can share the subject scheme files with others without having to share preferences or the entire project; you can govern and predefine the list of profiling values to be used in the scope of a DITA map

# Step 1: Create a subject scheme map and declare taxonomy values
* Example: Biology; order the values in hierarchical order: kingdom > phylum > class > order > family > genus > species
* In oxygenxml, go to File > New > search for "subject" > select Subject Scheme [DITA/Maps] > Save As > Create. The scheme map will appear in the editor. Go to Text view > delete everything with the "subjectscheme" tag to start from scratch.

# Step 2: Declare taxonomy values
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/d05757a4ca931021c6d03675b68519b487884bee/declare%20taxonomy%20values.jpg)
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/23005b75633388f6abd5b8846f8ceb4528687f59/subject%20scheme%20map%20in%20oxygenxml.jpg)
* Use subjectdef keys: subjectdef keys="biology"
* Declare your own key values; there is no type associated, they are just unique keys

# Step 3: Bind the newly defined values to an attribute
* How do we use the values now?
* Assign hierarchy values to a specific profiling attribute
* Use "enumerationdef" tag; allows you to bind values to attribute

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/2f2db3fa020b0f0210e22fda9a1d67f191e79a4d/bind%20values%20to%20attributes.jpg)
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/5e198bf241d9190c71a30bebdf2a7d595ddd3a5b/bind%20values%20to%20attributes%202.jpg)
* The technical name of the attribute we are trying to overwrite is "product" (attributedef)
* Then point to the new subject we defined "biology" (subjectdef)

# Step 4: Hide obsolete attributes (optional)
* Bind attributes to empty "subjectdef" to hide unused attributes
* This is good if there are attributes you DON'T want any of your writers to use in your documentation
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/51a268b7cfcbe3c96464c9dfd1655a9532613a29/hide%20unused%20attributes.jpg)

# Step 5: Reference the subject scheme map from the DITA map
* A DITA map references a subject scheme map via "mapref"
* Make sure the "type" is "subjectScheme"
* Go to your DITA MAP > Right click on your map > Append child > Map reference > select your subject scheme map (.ditamap) > Insert and close
* SSM will appear under your map project
* Now right click on the subject scheme map > Edit Properties > Attributes > Type > subjectScheme > OK
* This is what your XML file should look like now: 
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/d5a4ce5b400b35b381ca5f80cd4162cc72dcda2c/Code%20for%20scheme%20map%20reference%20in%20a%20DITA%20map.jpg)
* What is the result: Go to your Topic > select content > right click > Edit Profiling Attributes > Now you have access to your SSM

# How to create interactive images in DITA
* Why do we use graphics? Humans are visual. "As humans, we have the ability to gather context based on what we see. When we fix our eyes on something, we have the ability to form an understanding of the environment and recognize the meaning of a scene."
* When do we use graphics in software documentation? When you need to explain a complex set of steps or architecture. When it is possible to provide information in a visual way. e.g. explaining how a network functions
* Types of graphics in software documentation: 1. Processes, 2. Architectures, 3. Infographics
* For infographics: piktochart.com; easel.ly; freepik.com/free-photos-vectors-infographic; canva
* Accessibility of graphics: Rules for graphics in technical writing
* Always explain what is in the graphic using text
* Adhere to rules of accessibility: image ALT text; colors that do not confuse or affect people with color blindness
* Use consistent colors and styles across the documentation, as per the company style guide
* Consider translatability options for your images
* Use appropriate colors - consider red and green - do not use these as contrasting colors because people with color blindness will find it hard to distinguish
* Typography - people are affected by the style of the letters you use; is it cluttered? Visually organized?
* Translation aspects - use SVG format when possible (the image is stored das XML code - if there is text in image, you can look at the XML code for the SVG and translate it)
* Tools to create graphics: MS PowerPoint (SmartArt), Google Slides (insert > shape), draw.io

# How to create an Interactive Infographic
* What is an Interactive Graphic? What is an Image Map? Users can click on the infographic section and it will do something (e.g. clicking on Step 1 of the infographic is a link that will take you to another page that provides all necessary details)
* Step 1: Create your graphic: go to easel.ly
* Step 2: Export the graphic as a PNG file
* Step 3: Use it in a DITA topic: Create a DITA map and the DITA topics. In the introductory DITA topic, drag-and-drop the image file, e.g. in the "p" tag; Right click on the "p" element > Insert > Insert Image > Browse for your image file > Insert
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/bcee32dba781ed98a0393f295843909e2330eb5c/insert%20infographic.jpg)
* Step 4: Using the image maps editor, configure links to underlying topics. Select image > Right click > Image Map Editor. Using the shapes tool, create boundaries. These will be clickable areas. Go down to Target > Cross-reference> Location > Link to a DITA topic file. In the Description, write what the link does. Click OK.
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/a9b205c1fc5d50666c7411768ba8b13bdaf7fe76/image%20map%20editor.jpg)
* Step 5: Generate the deliverable in HTML output to benefit from the interactive graphic  

# Linking in DITA
* What is linking (referencing, cross-referencing)? Build a relation across 2 objects. Target needs to be accessible to the map you are working in. DITA will try to do link validation as you work so broken links are minimized. SEO will punish you if you have broken links. DITA can automatically generate some links if they are visible and your content is structured correctly. 
* Types of links in DITA XML: You can link a Topic to: 1. webpage 2. a topic in the same map or another map 3. a resource 4. a place inside the topic itself
* Links can be created MANUALLY or AUTOMATICALLY
* Links require maintenance! In some cases, companies don't want manually created links because they are easy to break when content changes.
* If you link to an external website, the user might not finish reading your documentation 
* Creating automatic links helps reduce the time you spend thinking about how to link and not break existing links

# Manually-created links
* You can manually create a link to: a website, another DITA Topic, a resource to download, place in the same document
* Weblink in DITA: external reference -> "xref". Example: [xref href="www.website.com" format="html" scope="external"/]
* There are a lot of attributes to configure in this "xref" XML line of code
* Steps: Click on the link icon in OxygenXML editor > Web Link > Type URL > OK 
* You can replace the link text with your own text

* Linking to another topic: xref href="topic_3.dita"
* Steps: Click on the link icon in OxygenXML editor > Cross reference > Browse to find topic > Open > You can see a preview of your topic > Insert and close

* Linking to a resource: xref href="consultancy.JPG" format="JPG
* Steps: Click on the link icon in OxygenXML editor > File reference > Browse for file on computer > OK

* Linking a location in the same topic
* 1. Create an ID for the target location. Most often, you will use the "section" topic element to do that. In your content, create a section by using the "section" tag. Then right-click it > Edit Attributes > Change value > OK
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/c990cc5bab09267e00b9756643fb14d36c620b47/create%20a%20section%20and%20edit%20ID.jpg)
* 2. Create a new reference to the topic (itself). Point to the ID of the section.
* Create a new section 2 where you will be referencing section 1. Edit Section ID if desired. Go to Link > Cross reference > browse for topic > There is a list of Targets to choose from > select the section you want and you can view a preview > Insert and close
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/f7fe9296583744b7a5d9cee66f270a77d1286c7c/select%20a%20topic%20section%20to%20reference.jpg)
* Your XML code will specify what topic and what section your target is location in: xref href="#topic_id/section_id_1" format="dita"
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/d1d9225b00da07ccd053abadb48a90b972d6e43d/select%20a%20topic%20section%20to%20reference%20xml%20code.jpg)

# Automated links, upon the output generation
* Manual links are easier to break, time-consuming to set up, and hard to maintain
* DITA allows automated links to take care of that for you
* Manual links might be necessary in very few cases, such as linking to an external site
* Types of automatically constructed links: Parent-child topics, sibling topics, unordered links
* Know your target audience - do they prefer links or require them to easily navigate your documentation?
* There is a large set of options for auto-constructed links - we will only cover a few
* To trigger the automated link in a generation on your entire deliverable, define a value for the collection-type attribute on your DITA map
* Collection Type "choice": Parent-child links; auto-generate links to child topics if present, suitable for HTML output
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/e824c8e9e3830ef88b01d2a8ce3b666f7fb4ab5b/collection%20type%20parent%20child%20links.jpg)
* Tip: To create lots of topics at once > Right click map > Fast Create Topics
* To create collection type links: Right-click map > Edit Properties > go to collection-type attribute > value: choice > OK
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/67716427b6ad0b590aa64a33df5f6566baef6084/map%20collection-type%20for%20auto%20generated%20links.jpg)
* Check the .ditamap Text file to make sure your DITA XML code contains the collection-type lines. The collection-type changes will NOT appear visually in the editor "Author" mode; they are only created upon output generation. There will be no other indication that these are auto-generated links.
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/158b1747da4e3448a97b411e50f20504dc4e8b1d/ditamap%20XML%20code%20for%20collection-type%20links.jpg)
* Before triggering the transformation: links will appear differently based on what output format you choose; watch out for errors; there will be build-errors/logs you can check so you do not have to check every link in your generated file (it will warn you if links are broken)
* HTML output is the best to use with collection-type links
* Collection Type "family": automatically generates links to SIBLING topics (not parent-child relations); most suitable for HTML and PDF outputs
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/a118b0f2593c849681494794971caae6cc101ca5/collection%20type%20family%20links.jpg)
* Follow the same steps as collection-type "choice" above. For collection-type attribute, set to "family."
* Collection Type "sequence": use it to automatically generate next/previous links for online presentation (HTML outputs)
![](https://github.com/HiEdithGomez/software-documentation-samples/blob/main/collection%20type%20sequence%20links.jpg?raw=true)
* Follow the same steps as above. For collection-type attribute, set to "sequence."

# Customize DITA XML outputs
* How to add logos, formatting, styling, brand, design
* We will focus on HTML5 - WebHelp Responsive format has indexing, search, breadcrumb, navigation, table of contents, responsive adaptive layout, and accessible content 

# 5 Steps to configure customized output
# Step 1: Choose a DITA map
# Step 2: Configure transformation to the WebHelp Responsive output format. Choose a publishing template.
* 1. Select your DITA Map and click on the Configure transformation scenarios dialog in the DITA Maps Manager view. Click on Edit > Yes

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/016f29e1993660df1133884b9738b3576753e338/customize%20generated%20output%201.jpg)

* 2. Find a template that is closest to your needs. Select it > Save Template As > Give it a Name > Check box "Include HTML page layout files" (optional) > Save > Save > Cancel out of Configuration Transformation dialog. You will have created a new zip project file.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/31e9514018a3d2e55fd894e05e434e0e1a8448af/customize%20generated%20output%202.jpg)

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/31e9514018a3d2e55fd894e05e434e0e1a8448af/customize%20generated%20output%203.jpg)

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/31e9514018a3d2e55fd894e05e434e0e1a8448af/customize%20generated%20output%204.jpg)

* 3. Create a new Project that will store your newly created template. Project > New Project > Select Default project > Give it a Project file name > Create a new folder (example: MyProjectFolder) > Create. You will see your new folder MyProjectFolder with a file with the extension ".xpr"

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/da4614224f64c47e6f76faef14a9738d2b8e3136/customize%20generated%20output%205.jpg)

* 4. In file explorer, find the file zip file created in Step 2 and copy it over to MyProjectFolder if it's not there already. Extract zip files here.
* 5. After extraction, you can delete the zip file. Your folder now contains your ".xpr" project file along with the zip file contents.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/2194bbec575487f2e59bcc874fefcb129f01349f/customize%20generated%20output%206.jpg)

* 6. Go back to OxygenXML. Refersh the project (F5). Your files will appear in Project navigation.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/b87d7aa159cdc9d93b4dac86466d838cb214ac1f/customize%20generated%20output%207.jpg)

# Step 3: Configure the template to meet your visualization requirements
* 1. Find the .opt (oxygen publishing template) file in Project manager. Double-click to open it.
* 2. Customize! Configure the desired elements. You will need to know CSS. You can add a logo. Add company's website as a link to the logo. Show/hide the entire menu with links to documentation.
* 3. Save your project.
* 4. In File explorer, zip the entire project files in a zip file. This file will be used to generate your customized output later. If you need to make changes to your template, delete the zip file and repeat steps 2-4. Every time you make a change, you need to generate a new zip file.

# Step 3.1: How to add a company logo
* 1. Prepare and store your logo image file in the project folder.
* 2. Add the logo definition parameter "webhelp.logo.image" to the list of parameters. Open your .opt file, go to the parameters section, and add a line with your logo parameter.  parameter name="webhelp.logo.image" value="C:\Users......logo.png"
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/38095cb0e839d33f193107f42cdaab56f8526b85/add%20logo.jpg)
* 3. Point to the location of your logo image file. Place the logo file in the same project folder as your template files so it's included in the zip file.

# Step 3.2: How to add company site URL to the logo
* 1.You must have already added the logo to your configuration.
* 2. Add the logo link definition parameter "webhelp.logo.image.target.url" to the list of parameters. parameter name="webhelp.logo.image.target.url" value="http://www.jpdocu.com"
* 3. Point to the location of your website.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/d4264ff7ce17640b60f441107cfe8238fa9dcaa4/add%20company%20website%20to%20logo.jpg)

# Step 3.2: How to hide the entire menu
* 1. Add the parameter webhelp.show.top.menu to the list of parameters. parameter name="webhelp.show.top.menu" value="no"
* 2. Set its value to No.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/22dd7e4562cee01bdf5fa61930bf90f9dd973b03/hide%20menu.jpg)

# Step 4: Generate the desired output
* 1. Select your DITA Map
* 2. Click the Configure transformation scenario(s)button
* 3. Click on Edit 
* 4. Click Choose Custom Publishing Template
* 5. Navigate and select your template zip file > Open > OK > OK > Apply associated

# Step 5: Deliver the output to your users