# Simulation

This section provides an overview of the PyBullet physics simulation environment used in the FSAE - DDPG Racing Car project.

## Race Track Setup

The race track has been designed to match the official FSAE track parameters as possible. 

The track features a 3 metre wide path with blue cones on the left and yellow cones one the right, with a set of 4 orange cones designating the start position of the track.

The track features no obstacles within the path other than the cones designating the edges of the path.

The starting position of the track is chosen to be a section of the track that is initially straight.

## Car Dynamics

The model of the car in this simulation is a simplified ackerman model with the body represented as a 0.5m long, 0.3m wide, 0.1m tall rectangle. The wheels have a radius of 0.1m and a thickness of 0.05m.

The model features front wheel steering and a rolling friction of 0.2.

## Simulation Customizations

The environment design features a modified version of the [Edinburgh University Formula Student (EUFS)](https://gitlab.com/eufs/eufs_sim) track generator. The EUFS system has been modified to provide access to the centre line of the track. 

The EUFS system is incorporated into a pybullet environment which is managed as a [Gymnasium](https://gymnasium.farama.org/) for training AI.
The simulation provides a ground truth observation of the closest 2 left and 2 right cones within the camera FOV, as well as the capability to retrieve RGB and Depth buffers from the camera for Computer Vision.

The designed reward function in the gym utilises the EUFS track centre points to calculate the distance traveled along the track, with the step reward being the distance the car traveled along the track in the current step - both positive or negative. This results in the total reward for an episode being the final distance along the track the car traveled.

## Resources

- [PyBullet Documentation](link-to-pybullet-docs)
- [Source code for simulation setup](link-to-relevant-source-code)