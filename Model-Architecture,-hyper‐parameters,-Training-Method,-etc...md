
#  **Model Architecture**
For osu!vendetta we settled on Bi-LSTM architecture rather to a Transformer based architecture because of the faster inference of LSTM networks on CPU's when compared to a Transformer. Replay analysis also perfectly suits the strengths of LSTM networks which specialize in analysing long term and short term dependencies. 
We use a Bi-directional model with 1 forwards and backwards pass as it performs significantly better than a Normal LSTM.

### Model sizes

We have trained 2 models with significantly different sizes and hyper-parameters

* 192x2 (192 hidden neurons and 2 hidden layers) with 1,193,091 parameters

* 64x2 (64 hidden neurons and 2 hidden layers) with 135,555 parameters

The larger 192x2 is superior and currently the only publicly available model type, although due to its size it suffers from very slow inference hence why development on the 64x2 model began, The 64x2 model can inferenced quickly with a CPU or a GPU for batch analysis.

## Data format for model to parse

osu! replays (.osr files) are pre-processed before being fed into the model, they get converted into .txt files where each line represents a frame-tick in the replay file, each line abides by the following format [frametime,PosX,PosY,VecX,VecY,Input] the model takes 6 inputs total each representing one of these parameters.

* frametime = total time between frames/replay ticks
* PosX = X coordinate of the cursor
* PosY = Y coordinate of the cursor
* VecX = Movement Vector of X coordinate
* VecY = Movement Vector of Y coordinate
* Input = keyboard or mouse input,  button M1 or  button M2

## Training Methodology 

Due to osu! cheat classification being a Multi-label problem special care has to be taken to make sure the Dataset is balanced and the correct Loss function is used. Some common data augmentation techniques like Mirroring the replays works decently well as a way of doubling the amount of data for a under-represented class although a 1:1 ratio of real to synthetic data leads to very quick overfitting and poor generalization. For training models F1 score and other generalization metrics are preferred as the models ability to generalize is the most important feature. A diverse data set is required as if the replays are all to similar or from the same beat-map it will create over-inflated metrics which don't accurately represent real world performance. Usually the models are trained in till 50 epochs after convergence and the best performing model is saved.

![osu! Vendetta Training Loop](https://cdn.discordapp.com/attachments/1267275665670144152/1268374557740503163/Screenshot_from_2024-08-01_02-03-19.png?ex=672a189b&is=6728c71b&hm=6a7227b97d992ea91822cc9b9df5fdc4b9bf9ce8d0c7a1cb04d33a679013409b&)

## Finding the best hyper-parameters

Hyper-parameters are one of the most important parameters to tune as they are critical for good performance, Right now we use a Optuna setup where anyone with a GPU with enough Vram to fit the model can train it and find the best hyper-parameters. The current Optuna server searches for 10,000 trial each trial being 40 epochs, this is a tad bit overkill but really lets us have confidence that we are as close as possible to the most optimal hyper-parameters

All of our models to date use a sliding window approach to avoid OOM (out of memory) errors with a context window size of 1000 timesteps with a 500 timestep overlap to help to model understand global context