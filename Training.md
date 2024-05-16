# Training

This section details the process of training the DDPG agent to control the racing car in the PyBullet simulation.

The training of this model started with the use of teleoperations (keyboard controls) to build a dataset of how the car should act. This would provide a base of 'good' driving practice. From here, an Epsilon Greedy was used to switch between exploration and exploitation to further develop training. 



## Setting up the Training Environment

Ensure the below line of code is run in terminal to ensure all required packages and dependencies are installed

`cd /path to your repo/ai-in-robotics-41118`

`pip install -r 'requirements.txt` 

Run through the train.ipynb module and complete the following: 

* Load relevant classes to use (note: if you update them, ensure that you restart the kernel and reload) 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/48b57a6b-85c5-4314-8d4e-546e3dbbf988)

* Initialize the environment (without rendering for training) 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/b2f92bc8-2e2a-4e3e-a2c9-6eb6391f561c)

* Update hyperparameters if required and initialize the agent/ training (values we used below). Note: load_from_csv to be used if you want to expand on a dataset for training

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/19e31edf-2506-4434-9971-7ee88fcb8bd5)

## Training Configuration

The exploration strategy used in this training is epsilon greedy. This will switch between exploration and exploitation, and over time preference exploitation over exploration. 

`greedy = EpsilonGreedy(1, 0.1, 0.001, num_episodes, 0.4)`

This indicates that the epsilon will start at 1 (100% exploration) and end at 0.1. After each training episode, the epsilon will degrade 0.001 for a maximum of num_episodes. The final input (0.4) is used to create a normal distribution's maximum for random values to select for the car's turning. 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/6ba0fd1f-894c-41a2-9a61-1151da641ed6)

The replay buffer will fill as the training is operating. Once complete, the user can save this using the below line for use later

`replay_buffer.save_as_csv(FileName)`

`replay_buffer.load_from_csv(FileName)`

## Running the Training Process
The training process is set to run 100 episodes before a quick test on the collected samples to track progress. Every 10 episodes, there is a logger of the average points scored during the recent sequence. This can be tracked to ensure that training is stopped at the right time. 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/2fd18517-e526-499f-953d-1cab78fd9d81)

Good point to stop training! 
![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/d7f7e87f-dec5-4c8e-a9be-c68e28051404)

Training too long... Resulting in either overfitting the functions or forgetting key information
![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/b535ca04-761e-4446-9840-dd8ef38e52d0)

The training model will save weights every 10 episodes if the average goal is larger than the previous largest average goal. Between training sets, a user can also save a .csv of the replay buffer to be loaded again later. 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/f3f9604e-f4c3-4187-86bb-aaa62667f36d)

## Reward Shaping and Other Techniques

The training has been structured to award points to the car for moving further along the track than its previous position. Points will be taken away if the car is not moving forward or stopped. 

Imitation learning was used prior to training through the use of teleoperation to build the initial replay buffer. 

## Resources

- [Source code for training pipeline](link-to-relevant-source-code)
- [Examples of training configurations](link-to-config-examples)