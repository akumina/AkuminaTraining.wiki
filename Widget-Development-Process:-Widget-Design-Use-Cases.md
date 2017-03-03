#Widget Design Use Cases
Consider the following use cases to help you better understand the Widget Design decision making process.

##Use Case 1
Jim has been tasked with building a FAQ page for his company’s Sales Team. After meeting with them, the Sales Team gives Jim the following requirements
* Sales team members need to be able to do all content management for the FAQ within InterChange
* Questions can be edited
* Answers can be edited
* Questions can be archived, meaning they will not show up on the page but they will remain in the system

Now that Jim has his requirements he is ready to go through the Widget Decision Tree to design his widget.

###Does the functionality of the proposed control resemble that of an existing control?
Jim opens up the widget manager and searches through the widget instances. He notices an instance of the GenericList widget called Finance-FAQ-FAQ
<insert image here>
Jim investigates further by editing the app. He takes note of the fact that it refers to a list called FAQ_AK.
<insert image here>
He creates a new page on the site, adds a content editor, pastes the snippet in and publishes
<insert image here>

Jim affirms that this widget displays items comprised of questions and answers stored in a SharePoint list. This resembles the proposed control. The answer to this question is **yes.**

###Does the data model of the existing control contain the required columns of the data model for the proposed control?

From the requirements, Jim determines that his FAQ data model has 3 required columns
* A Text field for the question
* A Text field for the answer
* A Boolean field for the Archived Item
Jim compares these columns to the FAQ_AK list. 
<insert image here>

The Title and Answer fields conform to his requirements for the question and answer. Jim assumes ItemOrder allows the user to reorder the items, this exceeds his requirements but doesn’t impede on what was initially requested so he is fine with it. He suspects ItemActive may work as the Archived Item field. He tests this out by modifying the item within the FAQ content app in InterChange. FAQ is configured as a slider app, so he flips ItemActive to false by hitting the On-Off switch on the item.

<insert image here>
He clicks 'Publish' and visits his snippet he paste earlier
<insert image here>

The question is no longer in the page, but remains in the list. The data model of the existing control does contain the required columns of the data model for the proposed control. The answer to this question is **yes.** Jim knows he can use this **Existing Widget.**

###Does the output of the existing control conform to that of the proposed control?

Judging from his observations of the snippet’s output in the previous questions. Jim concludes that the output of the existing control conforms to that of the proposed control. The answer to this question is **yes.**

###Does the data origin of the existing control conform to that of the proposed control?

Jim notes that the existing control draws its data from the FAQ_AK list within SharePoint. Since the Sales Team wants to be able to edit FAQ entries within SharePoint he concludes that proposed control also will store its data within a single list inside of SharePoint. The answer to this question is **yes.** All Jim will need is the **Widget Snippet** of the existing FAQ widget. He gets it from the Widget Instances window that he accessed when answering the first question. For details on how to use **Existing Widgets**, see how to [Add an Existing Widget](https://github.com/akumina/AkuminaTraining/wiki/Widget-Manager:-Adding-an-Existing-Widget-to-a-Page).



