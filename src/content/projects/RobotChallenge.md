---
title: Home By 8
subtitle: Autonomous robotics challenge
start: Oct 2026
end: Dec 2026
tags: [robotics, computer vision]
category: Competition
description: Team won 2nd place in the Robotics Innovation Challenge 2026, hosted by SUTD in collaboration with Temasek Laboratories.
thumbNail: 'public\img\robot\team.jpg'
---

## Challenge Outline
As part of both the Intelligent Robotics and Advanced Feedback and Controls courses, we worked in teams of 5-6 members to develop and program autonomous navigation systems. The premise of the competition was a search and rescue mission, where a robot dog would explore a maze to look for survivors and identify key locations. At the exit of the maze, a drone would be launched. The challenge had distinct 2 parts

1. Ground challenge: robot dog navigates a maze and performs tasks
2. Drone: autonomous drone launches from on top of the robot dog to hit a target

For the challenge, both components were alloted a total of 12 minutes. The top 7 teams moved on to the finals. The team with the highest points in the finals won.

## Ground Challenge
I was acting team leader and was responsible for the ground challenge portion.

The ground challenge was scored based on a points system. The maze was cell based, with some cells containing items to perform tasks on. Tasks were worth different amounts of points. For example:
- crossing uneven terrain: 10 points each
- cross stairs autonomously: 10 points
- identify image of survivor: 5 points each
- pass through curtains: 10 points
- decode QR code containing a clue on survivor location: 5 points

<div class="multi-image">
    <img
        src="/portfolio/img/robot/maze.jpg"
    />
</div>

## Ground Strategy
Tasks were split between the 3 ground challenge team members. I was responsible for exploration, uneven terrain crossing, QR code reading and curtain crossing. I also spearheaded the integration of the other task stacks.

### Exploration
Using a grid based system, the algorithm used LiDAR and depth sensors to classify cells, navigating using SLAM. The main cell types were:
- start cell
- junction/path cells: do not contain any task
- room cell: contains toy sets that indicate room type (eg. kitchen set for a kitchen), can contain posters of survivors and QR codes
- uneven terrain cells
- stairs

The curtain was identified as a edge between cells.

Navigation prioritized exploring room cells as they held the most potential points. I the robot is at a junction, it was programmed to take the path that leads to a room first.

Curtains and stairs were crossed last, ensuring that the robot explored all relevant cells first.

### Uneven terrain
The biggest challenge of crossing the uneven terrain cells was the jumps in odometry. We tested crossing sideways and head on with different gaits and found the best combination was entering head on with high step. After crossing into a cell, the robot was programmed to center itself within the cell, pausing to recover from odometry lag.

<div class="multi-image">
    <img
        src="/portfolio/img/robot/terrain.jpg"
    />
</div>

The uneven terrain cells were identified mainly using a depth camera to create a height map. If the height map showed excessive hight variance and obstacles above a minimum height, the cell was marked as a terrain cell.

### Scene understanding
Scene understanding refers to identifying the type of environment represented by objects set in a room tile. To do this, 3 images taken when facing center, 30 degrees to the left and 30 degrees to the right are stitched together into a single image. This new image is then sent to an AI sever for identification.

### Curtain detection
Curtain detection relied on LiDAR and computer vision (CV). 

The LiDAR would look for the curtain frame while CV was used as a backup to the LiDAR.

The CV model used YOLO Ultralytics and was trained on about 1000 images taken from ROSbags and phone videos.
Each detected object is represented as:
- a confidence score from `0.0` to `1.0`
- a bounding box containing the object

The robot was programmed to cross the curtains sideways so the fabric would slip off the robot easier, preventing it from obstruction the sensors.

<div class="multi-image">
    <video controls>
        <source src="../../img/robot/curtain.mp4" type="video/mp4">
        Your browser does not support HTML video.
    </video>
</div>

### Stairs
Staris detection used a combination of the depth camera and LiDAR sensor to identify the discrete steps. Upon identifying the stairs, the robot was programmed to align itself, change gait, and push forward.

## Reflection
Participating in this competition built my problem solving skills and grew my understanding of ROS. I gained experience with using AI workflows and tools to streamline the problem solving process. Even though our team members started off as inexperienced, I am proud that we achieved 2nd place, learning valuable skills along the way. 