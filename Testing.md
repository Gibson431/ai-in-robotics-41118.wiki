# Testing

This section explains how to evaluate the performance of the trained DDPG agent in the PyBullet simulation.

## Setting up the Testing Environment

1. Loading the trained agent model
- Ensure you have trained the model and the weights have been saved. 
- Initialize the agent and use the `agent.load_weights()` function

2. Configuring the simulation for testing and load a random track. Change 

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/aec0436c-27bd-4ae9-b950-1e975c400bb1)

![image](https://github.com/Gibson431/ai-in-robotics-41118/assets/125931151/23239bbb-3a2e-4526-ad26-cf37149a08a8)


## Running Evaluation Scenarios

You can evaluate the agent's performance in various tracks by generation of random track configurations to test the agent's adaptability and generalization abilities.

## Performance Metrics
Two main performance metrics to use: 

- Number of points scored
- Stability and smoothness of control (visual) 

## Visualizing and Analyzing Results

Visualize and analyze the agent's performance using various tools and techniques:

1. Rendering the simulation
- Render the simulation environment to visually inspect the agent's behavior.
- Capture videos or screenshots to document the agent's performance.

2. Plotting performance metrics
- Plot rewards over time
- Use line plots, histograms, or box plots to visualize the data.

3. Generating reports or logs
- Generate comprehensive reports summarizing the testing results.
- Log episode rewards

***
Must be a UTS student/staff to view these videos due to the required privacy settings. Be sure to log in using UTS credentials

[Sample Video - Speedy and Smooth](https://studentutsedu.sharepoint.com/:v:/s/AIRoboticsProject/EctRCuhM6ApOogzdVKJ0MdQBwbB3SBtoGVKI71tRU_0sOw?e=plGYd3)

[Sample Video - Jittery](https://studentutsedu.sharepoint.com/:v:/s/AIRoboticsProject/EVZS17Xtp5tHvDgMINtXOuoBjuLZaifR7LGV2U00plZzQA?e=gmeXHK)

[Sample Video - Slow](https://studentutsedu.sharepoint.com/:v:/s/AIRoboticsProject/ESQ-MH0qOdtGnT7hBQQXov4BzyNDL7QjK6OZsBonR8dcZA?e=SnAvkY)

