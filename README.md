Make the process of **labelling images collected from camera traps** faster through:
* Comparing different methods for feature extraction of camera trap images. 
* Integrating active learning to reduce the effort of labelling animals.
* Building a custom desktop app for interactive model training.

**Results:** reducing the training set by 97.5% resulted in an accuracy drop of only 7.63 points. 

https://github.com/user-attachments/assets/07c20ba2-b600-427b-ad81-a816acdad863


Few selected pages from the dissertation:

<img width="986" height="910" alt="image" src="https://github.com/user-attachments/assets/5a221e86-74d2-4d8e-a0af-c6a14bc92d05" />

<img width="988" height="831" alt="image" src="https://github.com/user-attachments/assets/c74dd654-48b9-4440-a28a-1b3bf7c0c762" />

<img width="633" height="891" alt="image" src="https://github.com/user-attachments/assets/ddc9cf15-47ac-4119-b804-cd3953d127ea" />

<img width="704" height="687" alt="image" src="https://github.com/user-attachments/assets/6599be65-11ce-45da-b408-05644ee22e7f" />

<img width="629" height="896" alt="image" src="https://github.com/user-attachments/assets/4d513124-e980-43cf-b46a-79033b83dd8d" />

Please contact me if you'd like to view the full report. 


In this repository, the best feature extractor along with the best active learning paradigm are integrated with a custom Desktop app developed in ElectronJS, React.js and Node.js. **The code does not stick to clean code and maintenance standards due to tight deadlines, I prioritised working on the graded topics. If you’re still interested, here is the code structure:**
```
├── public                   # Electron static assets
│
├── src                      # Electron source code
│   ├── animals              # images used in front-end
│   ├── animations           # animations used in front-end
│   ├── pages                # all screens/views/pages
│   ├── ...                  # standard Electron files: App.js, App.css, index.js, index.css
│
├── scripts                  # feature extraction and active learning based training
│   ├── encoder              # previously trained feature extractor
│   ├── active learning      # whole logic to perform active learning based training
│   │   ├── start            # first round of training
│   │   ├── continuation     # middle rounds
│   │   ├── finish           # last round, finalising
│   │   ├── main.py          # entry point managing whole training
│   │   ├── classifier.py    # simple classifier to be trained (classifies the img embeddings extracted with model in encoder/)
│   │   ├── Data.py          # managing images and embeddings
│   │   ├── API.py           # interacting with server and Electron app
│
├── server                   # backend in Node.js connecting active learning training with Electron front-end
|
├── save tmp copy            # example results when trained on 2 distinct classes
│
├── package.json             # core Electron manifest file
│
├── ...
```
