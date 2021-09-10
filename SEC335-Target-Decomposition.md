
![](https://github.com/BigMike-Champ/Capstone/blob/main/Capture.PNG)


Created with Mindmup and located [here](https://atlas.mindmup.com/2021/09/2d1824b011e611eca587657ba21b61bf/free_mind_map/index.html)

# Mind Map Outline
## Targets

The end goal is to have several of these generated for the projects containing different vulnerabilities

## CVE

Have to include different CVE's to be exploited and the ways they can be exploited in the machine will be researched utilizing various online resources

## Difficulty

Have to be able to be done within reasonable skill levels for a student. Have to take this into account throughout design process I.E no state level actor difficulty

## Service

Will need tp find versions of common services that are vulnerable to be attacked that wish to be utilized. Services such as Apache, SMB, and others are included

## How its found in an environment

Will need to take into account how the vulnerability is exploited in the real world and found in the wild

## Research

Identify how and where different vulnerabilities are going to be located within these machines

## What type of vulnerability

How is this attacked and is that able to be replicated within a vsphere environment without compromising the whole setup will be crucial for this project.

## How is this beneficial

How beneficial is this vulnerability for a classroom environment and within the goals of the class. Will it teach students the intended pentesting goal or will it just be another lab

## Image

The vm's have to be made into a vsphere image to be utilized upon granting to a student, these have to operate on vsphere and use the allotted resources for the size of classes.

## Build the machine

The VM has to be generated from scratch utilizing the vulnerabilities found and chosen and while maintaining the purpose it was designed for

## Configure the machines

The machine has to be properly configured to contain the vulnerability to have intended attacks and exploitations performed upon it as necessary

## Services

All services on the machine have to be able to work in tandem effectively to allow exploitation and not have conflicts that render the machine ineffective

## Compatibility

The Services to be exploited have to be able to function concurrently on the image to allow for a more realistic setting for these attacks to be performed

## Clone

Utilize VM clones to save space and allow for scalability for classes. These are smaller and will permit for ease of deployment and lessen the strain on the central resources.

## Scalability

The machines have to be stable enough and the environment robust enough to scale for class sizes and different attack stages for more complex attacks.

## Ability to revert

These clones have to permit us to be able to reuse them for future classes and if a student messed up and needs a fresh box they can be reverted to a fresh stage.

## Ansible

Utilizing Ansible the clones will be deployed and allow for maintenance and updating of the machines

## Automating the deployment

The deployment of these machines has to be scalable for classes so will need to be automated to lessen manpower needs.

## Debugging and anticipating failures

There has to be a system in place to fix any issues with ansible deployments and general issues that can occur with large scale deployments.

## Network

Deploying and designing the network to allow for network based attacks and for secure environments for each student to have an insulated attack space.

## ESXI

Utilizing the Vsphere ESXI to host these images the machines have to be secure and deployable utilizing the vSphere tools and be secured to prevent attacks from spreading through the network and compromising the system integrity.

## Subnetting

The environment has to be separated along subnets to allow for different types of network attacks and for a tiered difficulty system allowing for escalating stages and different types of network movement.

## Difficulty Level

Different ways to move through targets as in Network traversal should be addressed and allow for a greater degree of attack complexity.

## Escalating Difficulty

Different skill levels and complexity need to be included as students move further into the network environment and become more experienced.

## Solutions for traversal

Port forwarding and other techniques need to be utilized to permit students to traverse different targets and experience a full attack such as persistence and deep network traversal.

## Vulnerabilities

Decide the vulnerability focus and decide what types should be present within different machine for goals (Web, Network, Shell) etc.

## Identify

Identify what the vulnerability actually is that we want implemented on different machines and that are needed to obtain the desired skills for the course.

## Test

Perform tests to make sure the vulnerabilities are the intended difficulty and are set up correctly as if they were found in a production network.

## How exploited

Maintain and record how the vulnerability is actually exploited for future alterations and understanding of the process.

## Document

Record what is implemented and how it will be incorporated into the network

## Build Attack Machine

These attacks will have to be performed from a system that contains different offensive tools to attack and utilize the CVE's.

## Kali

One possible solution is Kali and would allow for the utilization for the built in tools on the system.