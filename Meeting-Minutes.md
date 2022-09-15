## September 15th
1. Use multiple labels per statements:
  * Pro: more information for the model to learn
  * Side Note: MTurk, Prolific (tools for cheap labour/research data)
2. Multi label classification: propose: use a number on each value (use threshold to decide whether there is value or not) 
  * Our threshold don't need to be very high
  * False positive is better for us than false negative
  * Note: AUROC (Area Under Receiver Operating Characteristic curve) proves that threshold allow to trade false negative to false positive
3. Usage for our model: use the value in context of smoking, to ask the patient to think about this value and expand on this. Once got a value / values, the chatbot will ask a question and lead the patient/user to think deeper about this value. It would be embedded onto a chatbot or similar product.
4. GPT3 Playground:
  * Few-shot learning: no need for many samples. Just use a few samples to teach the model
  * Zero-shot learning: tell the product what the user wants and it will just work. It was trained by massive text but not on specific task. What it's using is to predict the next word. 

### Next Step:
* Draft proposal (Due on Sep 20th)
* Discussion for our own statements (Email to ask if we need to check if the value is positive or negative) 
* Check ValueNet Label
* Get all the data labelled (collection and our own)
* look into models: BERT, KNN etc. 

## September 8th Team Meeting

* Re-write 25 statements with value using the 10 categories (DDL: Sep 10th)
* Re-label each other's statements (DDL: Sep 12th)
* Organize the data from ValueNet for usage (DDL:Sep 23rd)
* Research and decide the baseline model
* Course Requirement: **Draft Proposal** (Proposal DDL: Sep 20th)

10 categories:

![Screen Shot 2022-08-15 at 5 07 06 PM](https://user-images.githubusercontent.com/49298813/189508704-aa578bea-9995-433a-801f-e352590b5f45.png)

## August 15th Team Meeting

* Pytorch tutorial (DDL: Sep 1st)

Our Data
* Categorize 100 values from Motivational Interviewing.
* Edit our 200 statements' labels based on the categories
* Re-label other people's statements

Other Data
* Need to ask prof about categorizing (10 human values from Schwartz: https://scholarworks.gvsu.edu/cgi/viewcontent.cgi?article=1116&context=orpc): Are these 10 enough? Should we have more detailed categories? 

Next Meeting with prof: Sep 8th or 9th

## August 11th

### Status Updates
* Finished:
  * Make our statements (50 each, 200 in total)
  * Lecture 18, 19, 20 and assignment 5
  * Partial Dataset and Paper research
* Reflection from the statement's exercise
  * How this would help us to identify the words/phrases standing for value
  * The important thing is to identify if there is a value or not, whether there is a fact or opinion doesn’t matter. (Don’t think facts/opinions are the opposite of values)
  * Review again for another person and try again to practice labelling
* Dataset research
  * The hate speech from corona
  * The labelled data from some of the NLP projects are tricky. The corona one 
  * A dataset about the dating abuse problem from a clinic 
  * ValueNet
* Important things for data collection:
  * Need to verify if the dataset is usable
  * How to combine different datasets and how to label 
  * Data collection and labelling are a big part of this project
  * Keep a record of how to combine and label 
* Assignment 5
  * Can use PyTorch tutorial on texts (https://medium.com/@sonicboom8/sentiment-analysis-torchtext-55fb57b1fab8)
    * BERT is a pre-trained vector
    * Word to Vector is more one way 
  * Get ready to try to train a BERT model
* Side Note: Some helpful lecture videos for career path (https://www.eecg.utoronto.ca/~jayar/SoftwareLectures/)

### To do:
* Label other people's statements again in a combination of with and without values set
* Data collection research


## June 13th

* The goal of the project is to detect human value from a statement
  * Creating labels would be very important
* How to start?
  * Gather a dataset of statements both include and do not include values (Statements of facts) and also label it
  * Starting by making some of your own. Each one creates 25 with and 25 without values in there.
  * Search for datasets online
  * look for papers on the detection of values/morals etc
  * Watch the lectures and do assignment 5
  * [hugging face](http://huggingface.co/): Easy to use the existing models on there and plug into the things you wanna do. Can be built on top of APS360 knowledge. Example of NLP: DALL-E mini: generating images from a sentence 
    * To start with, use [the introduction of transformer's quick tour](http://huggingface.co/docs/transformers/quicktour).
  * Textbook for reference: When there are questions about terms this would be an excellent place to look at: (for the textbook level of explanation) 
    * [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/)
  * When will the next meeting be?
    * Not available: June 27th - July 11th, July 29th - August 3rd

### To do:
* Make our statements:
  * Write 50 → label own statements → 20 to others to label
  * DDL June 20th: Write 50 statements + labels
  * DDL June 27th: exchange statements + label others
* Lecture 18, 19, 20 and assignment 5:
  * DDL July 11th
* Dataset/Paper research
  * DDL July 18th
  * Jesse, Scott: Dataset research
  * Cath, Eric: Paper research

## April 19th

* There could be a reference for you if we have done good work 
* Requirements:
  * Meet every 2 weeks for an hour
  * Come with every time with what the work has done individually. Spend time before the meeting determines what you will say in the meetings to show what you have done. Prepare some points for what could we do next
  * Discuss what would we do next during the meeting. Make sure to provide details for clear communication. Organize the thoughts and present them in a way that other people without knowledge understand. 
  * All the planning needs to be done on a wiki every time
  * Every term there is one card to have a chance to cancel one meeting. 

### To do: 
* Article:[ https://www.nytimes.com/2022/04/15/magazine/ai-language.html](https://www.nytimes.com/2022/04/15/magazine/ai-language.html)
* Book: 1-7 chapters
* Lecture material afterwards