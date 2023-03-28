## Final Report Distribution:

1. Catherine: 
   * executive summary
   * introduction

2. Jesse: 
   * final design - system level overview
   * final design - System block diagram
   * final design - Module-level descriptions and designs

3. Eric:
   * final design - Assessment of final design
   * testing & verification - test 1 & 2

4. Scott:
   * testing & verification - test 3 & 4
   * summary

## March 6th

### To-Do List for Next Meeting:

#### For mock presentation:
* Catherine: Motivation, background, project goal
* Jesse: System Overview, Module Level Design
* Eric: Project requirement, progress update, summary
* Scott: Model Training, Design Verification 

#### For product:
* Catherine: Keep working on the website
* Jesse: Work on the code for the chatbot flow
* Eric: Finalize the GPT2 model
* Scott: Work on scaling the Gradio

### Meeting Content: 

#### For Jesse & Eric:
* Average all 10 models to get the average accuracy on the models. Also, get the F1 score as well. Compare the baseline and the primary model of the two statics

#### For the team:
##### What can we do afterwards?
* There’s a bot asking people about quitting smoking. The content can be used on our model and get the values out of our models. But we need manpower to verify the value detection in it. 
* This bot can be used in every kind of therapy. 
* Have a discussion about whether we want to do this or not.

***

* Try merging everything and testing it out. 
* Talk through the conflict and discuss it.

## February 9th - Mock Presentation Feedback:

### CI notes
#### Done Well:
* Motivation & Background: visuals are good aid to orally delivered content
* All slides focus on keywords, contain minimal text

#### Needs improvement:
* How does the design help people quit smoking?
* Explain how your design fits to your professor's project

#### Speakers Review:
* Catherine: Good volume, pace, and gestures
* Eric: should come out of the podium. Good pace, could be louder
* Jesse: Good pace, volume. Should look at the audience (were looking at the slides)
* Scott: good pace, volume, hand gestures

### Memo from the feedback:
#### Catherine:
* Connect why this project can help in motivational interviewing
* Goal page is confusing. Leave the requirements to requirements. 

#### Eric:
* 

#### Jesse:
* System overview should dive more into the whole process. It's too general

#### Scott:
* Module-level design is confusing. The process does not make sense
* Model training is too general, and not clear enough

## February 6th

### To-Do List for Next Meeting:

#### For mock presentation:
* Catherine: Motivation, background, project goal
* Jesse: System Overview
* Eric: Project requirement, progress update, summary
* Scott: Technical design & Verification

#### For product:
* Catherine: Try splitting dataset differently (the back translation result goes to the same set as original). Complete website frames for all pages
* Jesse: Finalize the baseline model
* Eric: Finalize the GPT2 model
* Scott: Before reading week, draw a conclusion about the BERT model and obtain accuracy to compare with GPT2 model. Then work on Gradio Interface used to integrate on the website

### Meeting Content: 

#### For Jesse:
* Hyper parameters might be included for baseline: Threshold, the top three picks etc. 
* The abnormal behaviour using IMDB: Sounds like there’s something broken in the process using the IMDB dataset 
* Possible problem: the ASCII encoding, or tokenization
  * To check: use a word in the set that works, find out the embedding value and put it in the set that doesn’t work then find if the embedding value is the same. 
* Good example for testing: The party is on the beach. 

#### For Catherine:
* Ethical problem in the model: maybe add a disclaimer
* Test set could be “cheating” 
  * Solution: Put all the result sentences from back translation in the same datasets, so the test set do not see the similar sentences before

#### For Eric:
* Found the error in the training loop because of missing the zero gradient. 
* Add the average reported in the accuracy. 
* Count the number of parameters in the old head (i.e: weights, bias etc.) and count the number of parameters in the new head (CNN) and compare the two numbers. 

* ROC curve: get rid of false positives by turning the threshold but possibly getting more false negative.

#### For Scott:
* Suggestion for user interaction: 
  * After responding value list, ask if the user agree
  * If the user do not agree, what is the correct value they think it is?
  * Could add following up objective questions to get more answer from user. For example: Seems like you are into achievement, why do you think so?

## January 23d

### To-Do List for Next Meeting:

#### For product:
* Catherine: Improve augmentation by eliminating weird symbols
* Jesse: Tune the baseline model
* Eric: Tune the GPT2 model
* Scott: Try BERT model and obtain accuracy to compare with GPT2 model

### Meeting Content:

#### For Scott:
* Show results in tables & decimal points problem

#### For Jesse:
Difference between running it locally and on collab: 
* Try the TPU or CPU instead of the GPU to see if the result gets better
* Weights are randomly initialized so they can make a difference (the seed using to randomization can make a difference) 
* Close to Never blaming hardware 

#### For Catherine:
* Write the script to check for weird symbols 

#### For Eric:
Find out what different tuning Eric did (added more layers? What layer and how different, is there activation function in there) 

## January 9th

### To-Do List for Next Meeting:

#### For product:
* Catherine: Improve augmentation and Gradio interface
* Jesse: Tune the baseline model
* Eric: Tune the GPT2 model
* Scott: Try BERT model and obtain accuracy to compare with GPT2 model

#### For upcoming document (Testing plan):
* Catherine: Requirement 1.1&3.4 + Executive Summary
* Jesse: Requirement 3.1-3.3
* Eric: Requirement 1.2-1.4
* Scott: Requirement 2.1-2.3

### Meeting Content:

### How to decide the accuracy goal: 
* Decide the accuracy <- context <-- the affect of false negative and false positive? It's more tolerable than cancer detection -> False positive for us is better than false negative as we do not want the therapist to miss an opportunity to dig in
* False positive and false negative can be traded with each other with little influence on accuracy

#### To check why accuracy is not improving / manual input has incorrect output:
* Look at the incorrect output from dataset provided (i.e. when training) and see if there is anything wrong (maybe the labels are wrong in dataset)
* Double check the mechanics of the model (check if it's code problem)

#### Primary model:
* Check BERT and see if it works better because the mechanics of BERT is better than GPT2
* Maybe try GPT3 as well
* Find out the size of GPT2 that we are using and how much data it is trained on

#### User interface:
* Add a response from the chatbot asking user to verify the output, see if they agree with it.
* Add explanation of values too

## December 1st

### To-Do List:

#### For product: 
* Jesse: Improve the baseline model
* Catherine: Data augmentation and build prototype by Gradio
* Eric&Scott: Improve the primary model

#### For Implementation plan: 
* Catherine: Executive Summary, Project Management, Risk Assessment
* Jesse: Project Status and Report and Change, Possible Solutions and Design Alternatives
* Scott: Technical Design and Implementation
* Eric: Design Specification

### Meeting Content:

#### Baseline: 

The output should be put through a sigmoid and the sigmoid will force the result to be between 0-1 (not using it to be the activation function)

#### Primary:

Decided on the GPT2 for sequence classification -> what size of GPT2? -> the larger the model is, the less training we need to do on the model

#### What tricks we can do to make the accuracy better? 
- High training acc, low Val acc -> overfitting -> solution: early stopping (detection: the train acc and val acc started to diverse) 
- Tune the hyperparameters i.e: change the size of the head -> we should automate a loop to do the hyperparameter tuning
- Maybe try different sizes of GPT2

#### Demo
- Improve the demo interface -> have user feedback (do you agree with the result) -> “faking a chatbot” 
- Add a list of questions related to each question i.e: “If you saw a hurt animal, what would do you do?” 

**Note**: Overfit set can be picked from the train Val and test set. So it does not need to be splitting or new data.

**Other Note**:
- Tip for MacOS user: Ctrl+` -> loop through the windows 
- Tip to be more efficient: Book _7 habits for highly effective people_ 

## November 17th

### To-do List:

#### For product: 
* Jesse: Improve the baseline model
* Catherine: Modify data processing and train baseline model
* Eric&Scott: Compare BERT and GPT2, and find the more optimal solution. Use the more optimal solution as our primary model. Divide work after the decision.

#### For Implementation plan: 
* Catherine: Executive Summary, Project Management, Risk Assessment
* Jesse: Project Status and Report and Change, Possible Solutions and Design Alternatives
* Scott: Technical Design and Implementation
* Eric: Design Specification

### Status Update:
   
#### Baseline model: 
4 conv1d layers + 4 max pool layers then connect all of them to a fully connected layer
- Suggestion on the model itself: Add more kernels to look for different things

1. Why use binary instead of multi-class?
- if a user wants to add more values / different sets of values they can just train

2. Training result: For Achievement and Universalism: it’s overfitting and we should do early-stopping 

Note: The purpose of the baseline model is to provide the base accuracy for the primary model.

#### Primary model:
Combined all the datasets and trained them all together.

1. How to verify if the model works?
- Print out the datasets to double-check the data and also compare with the baseline model accuracy.

2. Try a different split for the datasets and find out why the accuracy looks like what it looks like.

3. For both BERT and GPT2: Look into whether big models can have to overfit to go up to 100%.

4. For BERT: Look into the trainer class and see if there is anything not needed. A possible reason for it to run really slow is that it’s running something else that we don’t need. 

#### For proposal: 
Write things that make sense and guide what to do next

**Note:**
For the decimal, do 2 decimal points. Because it’s wasting time&visual cognitive effort.

Each person should be assigned different tasks. The overlapping task is kinda redundant.

Side note: Send the link for the M1 GPU code modification. 

## October 20th
1. Status Update:
   1. Scott: 
      * Why split train test and validation in the 70, 10, 10, and 15? - Research on the split
      * Fine-tuning a big language model. Example: fine-tune a GBT
   2. Catherine: more data because we want greater data variety
   3. Eric:
      * Contextual embedding cannot be directly obtained from BERT(?)
      * Contextual embedding is in the middle of BERT. 
      * The embedding that BERT uses is happening at the same time when BERT is trained. Then it can be thrown into CNN.
      * RoBERTa only does the mask languaging modelling (Compared with BERT)
      * Find out the Google collab hardware specification and that would help decide what kind of BERT we use. We can do a tryout on hugging faces and start from small to choose. 
      * Case information might be relevant since it could be a name and that would change the relevance of the value
         * Does case information need more tokens? - Yes. (Find out more about it)
      * Use the non-original ones since a lot of aspects are better but it only costs a little bit of accuracy. (Talk about the pros and cons to justify the conclusions)
2. Resources and suggestions: 
   * There are more lectures and notes from the course website now. It’s relevant and helpful to our project. The assignments are very helpful to go over. 
   * Hugging face shows fine-tuning as well. (Fine tuning: have a trained thing and chop off the last part to add in our own things) 
   * At least one of the members needs to be good at the fine-tuning/pipeline so huggingface.transformers to look over the content. there are instructions to dig deeper and learn more. And also go over lecture 1 better than before. 
   * **CNN should be the baseline.** Whichever BERT should be part of the primary model. 
3. Phrase the network (MLP):
   * MLP is the classification head 
   * First kind is to re-trained the whole thing 
   * Second way is to tell them to not change the parameters in the network or change a specific parameter of parameters (do NOT do backpropagation to the smart-trained model) 
   * Third choice is to use a lower learning rate and let it go past the MLP a little bit. 
   * Maybe add some extra layers slowly so it will gradually shrink down.
4. To-Do List:
   * Catherine: connect datasets to the baseline model and build baseline model
   * Jesse: Build baseline model and run, obtain accuracy
   * Scott & Eric: build primary model

## October 7th Proposal Meeting with Admin
* Change the formatting of the reference list and tables to save more space
* Add in costs and labour costs in the document
* Clarify the ethical problem with possible application
* Make the document strictly technical
* Add more graphs or figures to illustrate (i.e: the graph in Appendix should be moved to the middle in the doc) 

## October 6th
1. Positive and Negative Values:
  * Since we are using the value to motivate people, we do not need to have negative ones.
  * Change the ones with negative values with the label no value so that the model can learn about that as well.
  * **Make sure to mention this in our document**
2. Models
  * Ditch RNN and change it into research on BERT
  * More about CNN: [ECE1786 on Prof.Rose's website](https://www.eecg.utoronto.ca/~jayar/ece1786.2022/).
    * Assignment 2 for the course is our new version of assignment 5. 
    * Assignment 2 has a baseline model in there.
    * Explore the baseline model: pick 100 random numbers -> find the closest 5 words of each number -> look at the patterns (subjective or objective etc.)
    * Explore the GloVe embedding in there where you can use a button for backpropagation exploration.
    * CNN: look for patterns through the kernel which is trained already. Then use each kernel to find the words. 
3. Output from our model
  * Step 1: Identify if there is a value or not, output yes or no
  * Step 2: If yes, what is/are the value(s)
  * A list of all 10 values with their percentage would be a good debug message to use.
  * We should decide what's the threshold percentage ourselves.
  * Find the likelihood of false positives and false negatives, and add it as a specification in our document.
4. Application of our model
  * We could output a couple of values and the user (either another product that generates a response or could be a person) would pick one and move the conversation towards/targetting this value. 
  * **Note** This would also be proof that if we output the wrong one and the conversation moves in the wrong direction would not be a horrible thing. Motivational interviewing and values only push people towards making a decision, not making a decision for them.
  * **The motivation** of the project is to help people who are suffering. Addiction is essentially just self-medication.
  * In the end, we could build an interface to:
    1. Ask a question (i.e: why are you studying here? What matters to you the most?)
    2. Get an answer from a user
    3. Report the value
  * This could be achieved by a web application. We could either build one ourselves or use tools like [Gradio.io](https://gradio.app)
5. Plan:
  * We could do 2 classifiers: 1. identify if there is a value 2. Find what's the value
  * Do a comparison with baseline (simple model) and models like CNN -> compare the output and the result of value or no value
  * All of us should try the embedding with BERT to understand the process
  * For the baseline model: average the embedding

### Next Step:
* **Important** Send the GitHub and our dataset to prof: Catherine Zhou
* Data processing of our own 200 statements and ValueNet statements: Scott Yu
* More data collection and processing other than the ones above: Catherine Zhou
* Build baseline model: Jesse Shao
* Embedding and primary model research: Eric Liu

## September 15th
1. Use multiple labels per statement:
  * Pro: more information for the model to learn
  * Side Note: MTurk, Prolific (tools for cheap labour/research data)
2. Multi-label classification: propose: use a number on each value (use threshold to decide whether there is value or not) 
  * Our threshold doesn't need to be very high
  * False positive is better for us than false negative
  * Note: AUROC (Area Under Receiver Operating Characteristic curve) proves that threshold allows trading false negative to false positive
3. Usage for our model: use the value in the context of smoking, to ask the patient to think about this value and expand on this. Once got a value/values, the chatbot will ask a question and lead the patient/user to think deeper about this value. It would be embedded into a chatbot or similar product.
4. GPT3 Playground:
  * Few-shot learning: no need for many samples. Just use a few pieces to teach the model
  * Zero-shot learning: tell the product what the user wants and it will just work. It was trained by massive text but not on a specific task. What it's using is to predict the next word. 

### Next Step:
* Draft proposal (Due on Sep 20th)
* Discussion for our statements (Do we need to check if the value is positive or negative) 
* Check ValueNet Label
* Get all the data labelled (collection and our own)
* look into models: BERT, KNN etc. 

## September 8th Team Meeting

* Re-write 25 statements with value using the 10 categories (DDL: Sep 10th)
* Re-label each other's statements (DDL: Sep 12th)
* Organize the data from ValueNet for usage (DDL: Sep 23rd)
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
  * Lectures 18, 19, 20 and assignment 5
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
  * [hugging face](http://huggingface.co/): Easy to use the existing models on there and plug into the things you want to do. Can be built on top of APS360 knowledge. Example of NLP: DALL-E mini: generating images from a sentence 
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
* Lectures 18, 19, 20 and assignment 5:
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
  * Discuss what we would do next during the meeting. Make sure to provide details for clear communication. Organize the thoughts and present them in a way that other people without knowledge understand. 
  * All the planning needs to be done on a wiki every time
  * Every term there is one card to have a chance to cancel one meeting. 

### To do: 
* Article:[ https://www.nytimes.com/2022/04/15/magazine/ai-language.html](https://www.nytimes.com/2022/04/15/magazine/ai-language.html)
* Book: 1-7 chapters
* Lecture material afterwards