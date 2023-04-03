## The 10 Values Categories from Schwartz's Theory: 
![Screen Shot 2022-08-15 at 5 07 06 PM](https://user-images.githubusercontent.com/49298813/189508704-aa578bea-9995-433a-801f-e352590b5f45.png)

Reference: https://scholarworks.gvsu.edu/cgi/viewcontent.cgi?article=1116&context=orpc
***

## April 3rd
#### To Do list from last meeting:
* Catherine: Keep working on the website
* Jesse: Work on the code for the chatbot flow
* Eric: Finalize the GPT2 model
* Scott: Work on scaling the Gradio

### Jesse
* Integrated Q&A Gradio UI with latest GPT2 model
* Updated GPT2 models to use the ideal thresholds found by Eric

### Catherine
* Finished the website: [mozhou.ca/value](https://mozhou.ca/value) Since last meeting, did the following:
  * Product page content and styling
  * Demo page styling
  * About us page content and styling
  * Used free tool to design the logo

### Eric
* Tried all thresholds ranging from 0.5 to 0.99 and found the best one for each model that could generate the highest F1-score.
* Tested the model with the updated threshold on test dataset, and got the final average accuracy and F1-score for the GPT2-CNN models trained on ValueNet dataset and ValueNet + IMDB dataset:
<img width="372" alt="截屏2023-04-03 上午11 17 22" src="https://user-images.githubusercontent.com/66462813/229553568-6ec5d076-0a3e-4181-92b4-f4b5a79b782e.png">

* Tried many user inputs for both models, and found that the model trained on ValueNet dataset performed better and has fewer false positives than the model trained on ValueNet mixed with IMDB dataset, so we chose the model trained on ValueNet to connect with our website. 

### Scott
* Finished development of gradio interface with users: [gradio spaces](https://huggingface.co/spaces/loldota2iii/valueDetection) 
  * Changed global states to sessional states
  * Using gradio space for permanent link
  * All the models using updated to the latest GPT2+CNN

## March 6th
#### To Do list from last meeting:
* Catherine: Try splitting dataset differently (the back translation result goes to the same set as original). Complete website frames for all pages
* Jesse: Finalize the baseline model
* Eric: Finalize the GPT2 model
* Scott: Before reading week, draw a conclusion about the BERT model and obtain accuracy to compare with GPT2 model. Then work on Gradio Interface used to integrate on the website

### Jesse
* Implemented a function to get the best threshold value for all ten models, ranging from 0.50 to 0.99
* Validation accuracy and test accuracy of all ten models increased ~2%.
* False positives on user inputs without values noticeably reduced.


### Catherine
* Prioritized on the website:
  * Finished Homepage and contents for introduction page
  * Connected website to the server, ready to view at: [mozhou.ca/value](https://mozhou.ca/value) 
* Splitting Dataset: In progress. Finished half of the first value.

### Eric
* Tune the hyperparameters of GPT2-based model (setting a very small learning rate for the GPT2 pre-trained model), and the performance of some models were improved:
  * Benevolence: Accuracy increased from 85% to 87%. False positive was reduced. 
  * Hedonism: False positive was reduced.
  * Security: Accuracy increased from 86% to 88%. 
  * Universalism: False positive was reduced. 
* Implemented a function that can detect if the input statement is in English.

### Scott
* Programmed the skeleton of logic flow of chatbot with our models
https://cdd67bdfdecb20e9f3.gradio.live/
* Logic flow of our chatbot
https://docs.google.com/drawings/d/1IE22-FGCVOV3hWNMtp9nsN6UJOZJ_tu-zrQANOZXbmM/edit?usp=sharing

## Feb 20th
### Scott
* Early stopping is used, tuned parameters include learning rate, batch size, and freeze the transformer's parameters, local or colab
* Trained Distilbert model on back-translation, the following is the test accuracy between Distilbert+CNN and GPT2+CNN

![image](https://user-images.githubusercontent.com/95060144/220416039-e0e78dfd-2a36-4ef1-9875-23db3737c0c5.png)


* Following are comparisons between Distilbert+CNN vs GPT2+CNN using given inputs
 
![image](https://user-images.githubusercontent.com/95060144/220416159-146e225c-b9ca-4b6d-873c-44fdc4a89ab7.png)


## Feb 6th
#### To Do list from last meeting:
* Catherine: Improve augmentation to eliminate weird symbols
* Jesse: Tune the baseline model
* Eric: Tune the GPT2 model
* Scott: Try BERT model and obtain accuracy to compare with GPT2 model

### Catherine:
#### Back Translation:
* New back translation used languages from the same language family as English (Indo-European language family) to avoid the results being too different from the original statement.
* Language used: French, Spanish, German and Italian.
* Number of data after modification:

  ![Screenshot 2023-01-29 at 12 12 21 AM](https://user-images.githubusercontent.com/49298813/215308483-695e19ef-cb87-494f-9094-b59e919eadf4.png)

    <details>
    <summary>Number of data for each value</summary>
     <img src="https://user-images.githubusercontent.com/49298813/215308495-95a68b90-3dd0-4373-b4cf-ca9640a46471.png"/>
  </details>

* Added script to remove all symbols excluding commas, periods, double quotes and single quotes. Also removed leading white spaces in statements.
* After trying it on the CNN baseline model, Jesse discovered that there are more false positives than usual, when he tried out statements with no value on the model, it's detecting several different values:

<img width="700" src="https://user-images.githubusercontent.com/49298813/215308628-c6bd1b71-f958-465e-8ee0-49d50b7594a4.jpg"/>

So we looked into the data again and found that some of the statements with no value in the original dataset from ValueNet make no sense (i.e: buying my SO's) so I looked into alternatives.
* Alternative: Extract the statements with negative values from the ValueNet dataset and combine them with another dataset in which the statements have no value. Dataset used for no value statement: IMDB movie description.
* Did two versions of new datasets:
  1. Mix of statements with negative values in ValueNet and IMDB movie description
  2. Pure IMDB movie description
* Number of Data for new datasets: (Both datasets have the same statistics)

  ![Screenshot 2023-02-05 at 11 38 21 PM](https://user-images.githubusercontent.com/49298813/216884994-7b1fd3d7-67cd-4129-96c9-29a9c343fdc7.png)

  <details>
    <summary>Number of data for each value</summary>
     <img src="https://user-images.githubusercontent.com/49298813/216885045-910449d0-b1ff-46e1-a48c-dc040f9b2cff.png"/>
  </details>

* As IMDB datasets are performing poorly, looked into possible cause and found that IMDB statements tend to be long (over 50 words) and original statements with value are shorter (less than 30 words). Modified IMDB statements so that the statements contain 10-20 words. 
* Waiting for feedback on the new cropped dataset.

#### User Interface:
* Started coding the website page: [Home Page Draft](https://drive.google.com/file/d/1Ip97rixAmJUAOM-uH4g7mDJz-bJl2OkX/view?usp=share_link)

### Jesse:
* Proposed new ways of data augmentation, as explained by Catherine.
* Trained models from back translation and IMDB datasets.
* Back translation dataset is performing better than the dataset augmented by Roberta, with most of the test accuracies over 90%. Benevolence still has the lowest accuracy(75%).
* When testing the back translation models with user inputs, I noticed that it detects accurately the sentences with values, but poorly on sentences without values (a lot of false positives).
* IMDB datasets are performing poorly. The probability outputs produced by the models are all close to 1.

### Eric:
* Fix an error in the training loop so that the GPT2 model could work normally, and its performance is similar with DistilBERT.
* The accuracy of GPT2ForSequenceClassification could not be improved a lot by tuning hyperparamters, so I tried to replace the linear classifier on the head of GPT2 model with a CNN classifier, and then the accuracies were improved a lot.
* CNN classifier structure: Two convolutional layers and one fully-connected layer. The first convolutional layer uses 384 kernels with size of [768, 2]. The second convolutional layer uses 384 kernels with size of [768, 4].

* Trained the new model on mix_neg_imdb dataset, and got the test accuracies > 85%: 
<img width="161" alt="截屏2023-02-05 上午11 21 35" src="https://user-images.githubusercontent.com/66462813/217013486-87229718-2eed-4dda-b85a-7c30849f1ebb.png">

* Trained the new model on backtranslation dataset, and got the test accuracies > 80%: 
<img width="163" alt="截屏2023-01-27 上午8 07 42" src="https://user-images.githubusercontent.com/66462813/217013602-5612ad1a-d3bd-42cc-849a-ebd17d869515.png">

* Tried some user inputs and found that the model trained on mix_neg_imdb dataset performs better than the model trained on backtranslation dataset. Current problem of the model: Too many false positives. Could not do well in classifying statements without values.

### Scott:
* Working on changing the classification head that discovered by Eric

## Jan 23rd
#### To Do list from last meeting:
* Catherine: Improve augmentation and Gradio interface
* Jesse: Tune the baseline model
* Eric: Tune the GPT2 model
* Scott: Try BERT model and obtain accuracy to compare with GPT2 model

### Catherine:
#### Data Augmentation:
* Different methods of substitution / contextual re-writing augmentation result:

| Original Sentence | I've never blocked anyone on social media |
| ----------------- | ----------------------------------------- |
| roBertA - contextual | I've never killed anyone aka social media <br/> I've never blocked anyone on my apps <br/> I've never blocked critics on public media |
| wordNet - synonym | One've never blocked anyone on societal media <br/> I've never blockade anyone on social media <br/> I've never block anyone on social media |
| The Paraphrase Database (PPDB) - synonym | I've never refused anyone on social welfare media <br/> I've never blocked data on socio economic media <br/> I've never blocked anyone programmes sociological media |
| word2vec - word embeddings | Maybe've never flaming_palm_trees anyone on social reporters <br/> I've never thwarted someone on Neer_Korn media <br/> I't nobody blocked anyone on SEO_SEM_PPC media | 
| glove - word embeddings | I've much blocked anyone that social media <br/> I've never blocked anyone on life audience <br/> I've much blocked anyone on government media |

* As the augmentation results do not look so good (most sentence does not make sense), looked into different methods of augmentation and found back translation.
* Back Translation Results:

| Language | Orignal Sentence | Back Translation Results |
| -------- | ---------------- | ------------------------ |
| French | I was scared of admitting my mistakes from the past but I decided to face them. | I was afraid to admit my mistakes of the past, but I decided to face them. | 
| Chinese | I was scared of admitting my mistakes from the past but I decided to face them. | I'm afraid to admit my past mistakes, but I've decided to face them. | 
| Chinese | I want to spend time with my family as much as possible. | I want to be with my family as much as possible. |
| Chinese | I've never blocked anyone on social media. | I've never blocked anyone in social media. |

* Back Translation Dataset:

  ![Screenshot 2023-01-18 at 2 28 15 PM](https://user-images.githubusercontent.com/49298813/213276095-fa392238-26d8-42a2-ad92-d9ecde2547bf.png)

  <details>
    <summary>Number of data for each value</summary>
     <img src="https://user-images.githubusercontent.com/49298813/213512982-20ba7150-d775-429c-a6a1-e965011bb96a.png"/>
  </details>

* Since the dataset is still rather imbalanced, did some manual adjustments on some of the datasets:
  * Generated more Power and Self-direction statements without value by back translation
  * Generated more Conformity, Hedonism and Tradition with value by back translation
* After all the back translation process, did under sampling on the back translation datasets to achieve perfect balance:
  
  ![Screenshot 2023-01-20 at 1 35 13 AM](https://user-images.githubusercontent.com/49298813/213632680-98c2d5b0-400b-43fc-a483-da24c5427bd2.png)

  <details>
    <summary>Number of data for each value</summary>
     
    ![Screenshot 2023-01-20 at 1 34 00 AM](https://user-images.githubusercontent.com/49298813/213632550-b12ae86f-46ee-4755-9841-a7b28117dfc7.png)

  </details>

* After using the data to train the baseline model, found that there are some anomalies in the data (i.e. weird symbols causing invalid input). After looking into the cause, found that it was because of the choice of back translation medium language. Originally used in Arabic, Chinese and Germany, it was producing weird symbols. Re-running the process using French, Chinese and Germany.

### Jesse:
Trained CNN models using augmented data. Huge progress has been made:
* All models now have normal learning curves:

<img width="468" alt="Screenshot 2023-01-17 at 1 57 22 PM" src="https://user-images.githubusercontent.com/59927679/212987254-f69aeb06-afdb-492b-af46-44c4bb51c4b4.png">

* All models have **test accuracies** > 80%

  <img src="https://user-images.githubusercontent.com/59927679/212987593-a1618e2e-18a2-4fed-a583-5f776ebea082.jpg" width="600" />

* Models are working correctly with a wide range of inputs (numbers shown are probabilities outputted by each model):

<p float="left">
  <img src="https://user-images.githubusercontent.com/59927679/212990123-1d2f7ec4-e177-421c-9016-38128236804d.jpg" width="500" />
  <img src="https://user-images.githubusercontent.com/59927679/212987842-714f771e-c31f-4111-882c-5fd7497551e8.jpg" width="500" /> 
</p>
<p float="left">
  <img src="https://user-images.githubusercontent.com/59927679/212987897-d716b66a-6b88-4f02-b31b-94bef1b63b09.jpg" width="500" />
  <img src="https://user-images.githubusercontent.com/59927679/212987924-bab567f3-64ac-463b-9194-2245e6a623d0.jpg" width="500" /> 
</p>

### Eric:
* Tuned the hyperparameters (learning rate, batch size, # of layers in classifier, etc.) of the GPT2 model on the undersampling dataset and augmentation dataset.
* On the undersampling dataset, the accuracies of most models could not reach 70% on the undersampling dataset, which is worse than DistilBERT.
<img width="299" alt="截屏2023-01-23 上午11 48 30" src="https://user-images.githubusercontent.com/66462813/214099219-164f1b02-4792-4fd6-bd32-bb52300efc49.png">

* On the augmentation dataset, the accuracies of most models are between 70% and 80% and some models could have accuracies above 80%.
<img width="306" alt="截屏2023-01-23 上午3 43 28" src="https://user-images.githubusercontent.com/66462813/213997450-af8e3c7d-b5d3-4b42-9123-26c0ccb47a36.png">

### Scott:
* Trained distilbert models on undersampled dataset
![image](https://user-images.githubusercontent.com/95060144/214084410-1c0d7b27-27fb-4484-8dfc-32ff54be4301.png)
* Used the ray library for hyperparmeter search, but the increase in accuracy is minimal (1%)
* Runned the trained model on some sample sentences
![Sample output](https://user-images.githubusercontent.com/95060144/214084172-65488951-9f5e-4965-8f45-cb5862151561.PNG)
## January 9th
### To-Do List from the last meeting:
* Jesse: Improve the baseline model
* Catherine: Data augmentation and build prototype by Gradio
* Eric&Scott: Improve the primary model

### Catherine:
#### Data Augmentation:
#### 1. Under Sample:
* Randomly removed statements without value so that the number of statements with value and without value are equal.
* <details>
  <summary>Number of data for each value</summary>

  ![Screenshot 2023-01-08 at 7 47 07 PM](https://user-images.githubusercontent.com/49298813/211227140-d828e5ea-4aa0-4dfd-a851-f9a6ed9889cd.png)
  ![Screenshot 2023-01-08 at 7 47 20 PM](https://user-images.githubusercontent.com/49298813/211227152-fc76bd1f-0bd2-4618-82bd-f8234fb146d0.png)
  ![Screenshot 2023-01-08 at 7 47 33 PM](https://user-images.githubusercontent.com/49298813/211227154-82818f24-a13f-42e6-b630-1362b0b882f7.png)
  ![Screenshot 2023-01-08 at 7 47 43 PM](https://user-images.githubusercontent.com/49298813/211227162-6a94f043-cf70-46bc-9494-f664aedb8e07.png)
  ![Screenshot 2023-01-08 at 7 47 52 PM](https://user-images.githubusercontent.com/49298813/211227172-701f1b22-d47b-4e3f-9a77-a5b33df6716a.png)
</details>

* Total number of data:

![Screenshot 2023-01-08 at 7 48 29 PM](https://user-images.githubusercontent.com/49298813/211227194-50cb0df8-6537-46c0-b1e8-96cd410c9985.png)

#### 2. Substitution:

* Used API [nlpaug](https://github.com/makcedward/nlpaug) to substitute words in statements.
  * Used RoBERTa as the base to substitute.
  * Example:
    | Original Sentence | The evening was a success and they all loved her cooking! |
    | ----------------- | --------------------------------------------------------- |
    | Substitute result 1 | The Chef A full success and guests all loved her cooking! |
    | Substitute result 2 | The meal was a go – they all liked her cooking! |
    | Substitute result 3 | The evening was a success - they all admired her company! |
  * Only have stats of 8 values below. Made a mistake in code that it was not saved to file before the session timed out. Currently re-running it. 
  * <details>
    <summary>Number of data for each value</summary>  
    
    | Value Name | Set Info |
    | ---------- | -------- |
    | Achievement | ![Screenshot 2023-01-09 at 8 09 22 AM](https://user-images.githubusercontent.com/49298813/211315443-b10d8921-c97a-4f6d-91f5-34f5cbf0ff96.png) |
    | Benevolence | ![Screenshot 2023-01-09 at 8 12 34 AM](https://user-images.githubusercontent.com/49298813/211316024-2e499a78-cea5-47c2-8eb3-08ff3c89d61f.png) |
    | Conformity | ![Screenshot 2023-01-09 at 8 13 03 AM](https://user-images.githubusercontent.com/49298813/211316107-1ff7ea41-c2f7-4c04-829b-2e39a38b7142.png) |
    | Hedonism | ![Screenshot 2023-01-09 at 8 13 28 AM](https://user-images.githubusercontent.com/49298813/211316179-4840432f-6df6-430d-b660-d286e74eb9ca.png) |
    | Power | ![Screenshot 2023-01-09 at 8 13 53 AM](https://user-images.githubusercontent.com/49298813/211316253-246e77bc-f05d-4299-b9a0-65b971a930f1.png) |
    | Security | ![Screenshot 2023-01-09 at 8 14 19 AM](https://user-images.githubusercontent.com/49298813/211316332-9350dae6-57ad-4cae-a2ef-894fdf46dd07.png) |
    | Self-direction | ![Screenshot 2023-01-09 at 8 15 01 AM](https://user-images.githubusercontent.com/49298813/211316457-91acb8d7-cec2-475d-85b1-f5218c409fa0.png) |
    | Tradition | ![Screenshot 2023-01-09 at 8 15 21 AM](https://user-images.githubusercontent.com/49298813/211316529-8fea13e2-9517-45d4-ace2-4f9e0ac48283.png) |
    </details>

### Jesse & Catherine
#### Gradio Interface
* Only the input&output box has the link because in one notebook there can be only 1 interface using the model.
* [Input & output box](https://8e5df0a7-8b52-45e0.gradio.live/)
  * Input length needs to be over 3 words
  ![Screenshot 2023-01-09 at 8 57 31 AM](https://user-images.githubusercontent.com/49298813/211324765-bb33cbb9-0ae3-482c-8c3a-f361537a7734.png)
* Chatbot
  * Input `hi` or `again` will response a new question
  ![Screenshot 2023-01-09 at 8 55 14 AM](https://user-images.githubusercontent.com/49298813/211324355-479f4f31-c689-42d6-a691-3706feeae95d.png)

### Eric:
* Trained the ten primary models on the new balanced dataset, and got a relatively low validation accuracy (between 60% and 70%)
<img width="417" alt="截屏2023-01-09 上午11 32 15" src="https://user-images.githubusercontent.com/66462813/211358933-ba8b0143-88c7-4bbc-b18c-184345acf4cb.png">

* Wrote a function that can tune a list of hyperparameters (batch size, learning rate, num epochs) automatically and train the model.

### Scott:
* Researched into Bayesian Optimization for automated hyperparameter tuning 

## December 1st
### To-do list from the last meeting:
* Eric: Build ten primary models for ten values, and do some training on these models.
* Scott: Modifies the single model to a 10 models network and run overfitting dataset on the network. 
* Jesse: Improve the baseline model
* Catherine: Modify data processing and train baseline model
### Catherine & Jesse:
* Modified data processing and trained baseline model.
* Improved the CNN baseline model with more layers.

### Eric: 
* Trained the ten models on the overfit dataset and all ten models can reach 100% training accuracy.
* Trained the ten primary models based on the hyperparameters epoch = 10, batch size = 32, learning rate = 0.001, Adam optimizer, and BCEWithLogitsLoss loss function, and got the following results: 
<img width="417" alt="截屏2022-12-01 上午8 28 13" src="https://user-images.githubusercontent.com/66462813/205064897-562ef645-893d-43d2-9ff6-7b49609e5368.png">


* Wrote an inference function to make final predictions for the input statement.
* Developed a simple GUI app for the model for the Demo meeting. Users can input a statement in the entry box and press the button “Extract values”, and then the values contained in the statement will show. 
<img width="697" alt="截屏2022-11-29 上午12 23 10" src="https://user-images.githubusercontent.com/66462813/205064982-4c1a6ac5-3e0a-4600-85d2-1b95d0f10546.png">

### Scott
* Created a list of models for each value and cleaned the codes
* Modified the train function, so the GPU can be used for our models
* Ran the overfitting dataset

## November 17th
### To-do list from last meeting:
* Catherine: connect datasets to the baseline model and build baseline model
* Jesse: Build baseline model and run, obtain accuracy
* Scott & Eric: build primary model and write training loop
 
### Catherine: 
* Connected the datasets to the baseline model ([code](https://colab.research.google.com/drive/1nZnCdgvBUm9pSAHTMMAhqXrnVV2_sw-s?usp=sharing))
* Implemented training loop for the baseline model referencing from Assignment 2, trained and plotted the training curve
* Did some training for the baseline model on three different values:
 
  Achievement: 
![ACHIEVEMENT](https://user-images.githubusercontent.com/49298813/202520955-2d536e59-297c-4515-ba50-62d599d36510.PNG)

  POWER:
![POWER](https://user-images.githubusercontent.com/49298813/202521021-b01ccca6-7f8e-4c76-a70b-e859f58916a8.PNG)

  UNIVERSALISM:
![UNIVERSILISM](https://user-images.githubusercontent.com/49298813/202521124-955aaa28-9156-4325-80cc-fc3f037e5d34.PNG)

### Eric: 
* Extend the data processing steps to create dataloader that can be used as input to the primary model.
* Implement the primary model by loading the pre-trained model (GPT2, BERT) and writing the training loop, so that the model can be trained and the training curve can be plotted. ([code](https://colab.research.google.com/drive/1Ro6beOsFcTr0yTpkDkz7FafveWOI3UaB#scrollTo=upAc_EmNsVdp))
* Do some training for GPT2ForSequenceClassification model, and got the training accuracy of 87% and the validation accuracy of 76%.
<img width="407" alt="截屏2022-11-17 上午6 47 57" src="https://user-images.githubusercontent.com/66462813/202543492-a91a83c5-d815-450e-b24e-7cef338fe9d6.png">

* Questions:
The highest training accuracy on the overfit dataset is 87%. Is the possible reason for the overfit accuracy not reaching 100% because the structure of the classifier is too simple (linear)? Can we improve the accuracy by increasing the depth of the classifier or using other structures like CNN?

### Jesse:
* Found a way to let baseline models make binary classifications
* Configured a CNN model for NLP tasks. Not successfully trained yet.

### Scott: 
* Successfully transformed the data into format that is usable for trainer() object
* Trained Bert Based first time using overfit dataset with deafult train_arguments 
* Accuracy did not increase (62.9%, 61.4%, 61.4%)
* Questions, the speed of fine tuning this model is very slow, although the overfit dataset only have 516 lines, what should I do to improve the speed?


## November 3rd
### Catherine: 
* Data processing ([code](https://colab.research.google.com/drive/1nZnCdgvBUm9pSAHTMMAhqXrnVV2_sw-s?usp=sharing))
  * Data format: `[<Value Name>]<Statement> <Label>`
    
    For example: `['[ACHIEVEMENT]Tomorrow I will audition my singing in a talent show.' 1]`
  * All data including datasets from valueNet, datasets from our own statements and datasets from web crawling are all merged
  * Split them into: 
    | Dataset | Percentage |
    | ------- | ---------- |
    | Training | 75% |
    | Validation | 10% |
    | Test | 10% |
    | Overfit | 2% |
  * Dataset information (print from function): ![Screen Shot 2022-11-03 at 12 47 01 AM](https://user-images.githubusercontent.com/49298813/199649779-aca85c3b-5be6-4f92-878e-64699e31a3b6.png)

* Logic for training and testing
```
value_list = ['ACHIEVEMENT', 'BENEVOLENCE', 'CONFORMITY', 'HEDONISM', 'POWER', 
     'SECURITY', 'SELF-DIRECTION', 'TRADITION', 'STIMULATION', 'UNIVERSALISM']

# Train model for each value's dataset
for each_value_dataset from 10_value_datasets:
   train_model(each_value_dataset)

# Test model
test_statement = "This is a statement"
output = []
for value in value_list:
  # Format the input
  input = '[' + value + ']' + test_statement
  
  # The model will output a numerical number in [0, 1]
  value_output = model(input)
  if( value_output > threshold ): output.append(value)
```
So the output would be a list of values that this statement has.

* Finished writing a base function to process an input statement to the required format and obtain output
  
### Scott: Training loop
* Using the Hugginface built-in API and NumPy for calculating the loss for backwardation to build the fine-tuning training loop. 
* This is still under development
* Questions: Are we allowed to use HugginFace API for the training loop?

### Jesse: Baseline Model
  * Researched CNN model. Found a potential implementation: <img width="942" alt="Screen Shot 2022-10-20 at 2 25 34 PM" src="https://user-images.githubusercontent.com/59927679/197028458-dd93bd9b-a8e0-473a-b9e8-d42447ef7aff.png">

   * Researched baseline model and decided to use the same baseline model as the one in A2.

### Eric: Primary Model
  * Implemented three versions of BERT pre-trained model as the primary model
  * Bert base model
    * Model class: BertForSequenceClassification
    * Pre-trained model: bert-base-cased
    * Tokenizer: BertTokenizer
    * bert-base-cased: Pretrained model on English language using a masked language modeling (MLM) objective and Next sentence prediction (NSP)
  * DistilBert model
    * Model class: DistilBertForSequenceClassification
    * Pre-trained model: distilbert-base-cased
    * Tokenizer: DistilBertTokenizer
    * distilbert-base-cased: This model is a distilled version of the [BERT base model](https://huggingface.co/bert-base-cased). Pretrained with three objectives: Distillation loss, Masked language modeling (MLM), and Cosine embedding loss
  * Albert model
    * Model class: AlbertForSequenceClassification
    * Pre-trained model: albert-base-v2
    * Tokenizer: AlbertTokenizer
    * albert-base-v2: Pretrained model on English language using a masked language modeling (MLM) objective and Sentence Ordering Prediction (SOP). Note this model, as all ALBERT models, is uncased: it does not make a difference between english and English.

## October 20th
### Scott:
  * Merged our dataset to the ValueNet dataset
    * Changed all the -1 values to 0.
  * Programmed data processing functions:
    * It takes input of .csv files and output dataset into (‘statement’, ‘value’ ‘label’) format. 
    * Divided our dataset into training, validation, test and overfitting in 70, 20, 5, 5 proportion.
### Catherine:
  * Task: Send the GitHub and our dataset to prof
    * Task done. Also asked prof's advice on whether we should use 1 classifier or 2 classifiers: 
![Screen Shot 2022-10-20 at 1 44 41 PM](https://user-images.githubusercontent.com/49298813/197020799-696eb16a-052b-470e-8a9b-e9dd78a25428.png)
    * Team discussion decided that we will use 2 classifiers. 
  * Task: More data collection and processing other than the ones above
    * Wrote a web crawling script to extract contents from websites
    * In order to collect more statements with value:
      * Looked for websites with quotes and interviews on different topics.
      * Extracted contents from websites using the web crawling script: 
![Screen Shot 2022-10-20 at 1 49 04 PM](https://user-images.githubusercontent.com/49298813/197021593-76b0490f-056b-41f1-a5d1-db99bea7cbe7.png)
      * Example: 
![Screen Shot 2022-10-20 at 1 51 15 PM](https://user-images.githubusercontent.com/49298813/197022044-7c57e374-dfec-48f9-b46f-9b8d4aa5e003.png)
    * In order to collect more statements without value:
      * Looked for statements with scientific facts
      * Extracted contents from websites using the web crawling script: 
![Screen Shot 2022-10-20 at 1 52 10 PM](https://user-images.githubusercontent.com/49298813/197022181-d645d866-3464-4695-9b1b-4683ba95b2d7.png)
    * Found ~100 for each one of the 10 values and facts. Will collect more.

### Jesse:
   * Researched CNN model. Found a potential implementation:

<img width="942" alt="Screen Shot 2022-10-20 at 2 25 34 PM" src="https://user-images.githubusercontent.com/59927679/197028458-dd93bd9b-a8e0-473a-b9e8-d42447ef7aff.png">

   * Looked into ECE1786 and started doing A2.

   * Researched baseline model and decided to use the same baseline model as the one in A2.

### Eric
   * Research the primary model and determine its architecture
      * Pre-trained model to get statement embeddings: BERT Large Model with Uncase WordPiece tokenization
        * Research the advantages of the BERT model over other static word representations and transformer models.
        * Compare BERT Base with BERT Large
        * Compare BERT Uncased tokenization with BERT Cased tokenization
        * Determine if we need to use domain-specific BERT models
        * Research other versions of the BERT model (ALBERT, DistilBERT) that use fewer parameters and increase computation efficiency.
      * Classifier model: CNN
        * Research the advantages of the CNN model over other models like RNN.
        * Conclude the steps of classification and determine the hyperparameters.
      * Research primary model architecture used in similar applications (Tag Recommendation for Online Q&A Communities based on BERT Pre-Training Technique)

<img width="671" alt="截屏2022-10-16 下午6 27 31" src="https://user-images.githubusercontent.com/66462813/197031892-73f4bfdc-1ca9-4faa-8dda-64278c4a0f52.png">
<img width="659" alt="截屏2022-10-16 下午7 42 50" src="https://user-images.githubusercontent.com/66462813/197031933-00e6e8de-3178-4050-a827-2f83b18cd3d2.png">

<img width="714" alt="截屏2022-10-19 下午4 27 12" src="https://user-images.githubusercontent.com/66462813/197031917-690482ee-c613-4e4f-9040-2577ba22106d.png">


## October 6th


* Made decision on how to label our statements: 
  * target each value:
    * 0: doesn't have this value
    * 1: have this value in a positive way
    * -1: have this value in a negative way
* Discussed our statements and made the final decisions on our own labels
* Validated 100 statements from each value set in ValueNet and verified they are correct
* Model research in progress, still need discussion:
  * Pre-trained Model to get embeddings: Eric
  * CNN: Jesse
  * RNN: Scott
  * KNN: Catherine

* To Do:
  * Baseline Model discussion
  * Research on models + discussion
  * More data collection and process

## September 8th
* All finished PyTorch tutorial.

### To do: 
* Re-write statements
  * DDL Sep 10th
* Re-label statements (for all other team members)
  * DDL Sep 12th

## July 18th
* Problem with Assignment 5. Reaching out for help.

### To do: 
* **[Re-scheduled]** Dataset/Paper research
  * ddl August 3rd
  * Jesse, Scott: Dataset research
  * Cath, Eric: Paper research

## July 11th
* All finished watching lecture recordings
* Assignment 5 is in progress.

### To do:
* **[Re-scheduled]** Assignment 5:
  * ddl July 18th
* **[Re-scheduled]** Dataset/Paper research
  * ddl July 25th
  * Jesse, Scott: Dataset research
  * Cath, Eric: Paper research

## June 27th
* All finished labelling each others' statements 

### To do:
* Lecture 18, 19, 20 and assignment 5:
  * ddl July 11th
* Dataset/Paper research
  * ddl July 18th
  * Jesse, Scott: Dataset research
  * Cath, Eric: Paper research

## June 21st
* All finished 50 statements and labels

### To do:
* ddl June 27th: exchange statements + label others' statements
* Lecture 18, 19, 20 and assignment 5:
  * ddl July 11th
* Dataset/Paper research
  * ddl July 18th
  * Jesse, Scott: Dataset research
  * Cath, Eric: Paper research

## June 13th
* All finished readings on NYT article and Chapter 1-7 of Motivational Interviewing