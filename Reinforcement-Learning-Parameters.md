# Reinforcement Learning Parameters

This section provides an in-depth explanation of the parameters used in the DDPG algorithm implementation.

## Actor Network Architecture

The actor network is a fully-connected neural network with architecture as follows: 
* 8 input neurons
* 256 hidden neurons
* 256 hidden neurons
* 2 output neurons

ReLu activation functions are used on the hidden layers and a tanh activation function is used on the output layer. 

<img width="427" alt="image" src="https://github.com/Gibson431/ai-in-robotics-41118/assets/69025240/62950533-4aa9-4890-91d6-5eda61858cde">

Note the above image shows smaller hidden layers for the sake of illustration. 

## Critic Network Architecture

The critic network is a fully-connected neural network with architecture as follows: 
* 10 input neurons
* 256 hidden neurons
* 256 hidden neurons
* 1 output neurons

ReLu activation functions are used on the hidden layers. 

<img width="462" alt="image" src="https://github.com/Gibson431/ai-in-robotics-41118/assets/69025240/d64eb287-4fc3-47b7-a91f-cb1c8f52532b">

Note the above image shows smaller hidden layers for the sake of illustration. 

## DDPG Hyperparameters

- The ADAM optimiser was used for both networks. 
- Actor and critic learning rates were set to 0.0001 and 0.001, respectively. These were set low to prevent overfitting, helping the model generalise over any track condition. Further it was enabled by the momentum present in the ADAM optimiser, preventing getting stuck in local minima. 
- A discount factor of 0.99 was used to encourage the model to think long-term.
- A soft update rate of 0.005 was used to stabilise learning over frequent target network updates, as is typical for DDPG learning. 

## Other Implementation Details

To improve training, an epsilon greedy exploitation algorithm was implemented. More details can be found in the [Training Page](https://github.com/Gibson431/ai-in-robotics-41118/wiki/Training)

