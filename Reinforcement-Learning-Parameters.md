# Reinforcement Learning Parameters

This section provides an in-depth explanation of the parameters used in the DDPG algorithm implementation.

## Actor Network Architecture

The actor network is a fully-connected neural network with architecture as follows: 
* 8 input neurons
* 256 hidden neurons
* ReLu activation layer
* 256 hidden neurons
* ReLu activation layer
* 256 hidden neurons
* Tanh activation layer
* 2 output neurons

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/69025240/bfd60f4b-5201-4a03-aa7d-e9ee47b3fccd)

Note the above image shows smaller hidden layers for the sake of illustration. 

## Critic Network Architecture

Describe the architecture of the neural network used for the critic (value function) model, including:

- Input and output dimensions
- Number of layers and layer types
- Activation functions
- Weight initialization strategies

## DDPG Hyperparameters

Explain the various hyperparameters used in the DDPG algorithm implementation, such as:

- Actor and critic learning rates
- Discount factor
- Soft update rates for target networks
- Exploration noise parameters

## Other Implementation Details

If there are any other relevant implementation details or techniques used in the reinforcement learning algorithm, document them here. For example:

- Batch normalization
- Gradient clipping
- Prioritized experience replay

## Resources

- [Source code for DDPG implementation](link-to-relevant-source-code)
- [References or research papers related to DDPG](link-to-relevant-papers)