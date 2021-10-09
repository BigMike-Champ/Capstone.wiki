# SOP Target/Exploit Selection


# Purpose:
To demonstrate the process of how to select the deployed CVE and what factors have to be included.


## Key Questions:
## What system type are we trying to target?

The OS is a key part of the target because obtaining an ISO for the vulnerability to rest on is a key factor. The goal is to stick to a Windows or Linux distro that is relatively recent, and use a vulnerability that can operate on this distro. 

## What is the end goal of the Exploit?

The end goal has to be determined on where the student is located within a system. Whether the student should be on the actual machine in a shell or extract data from the service or machine, it is important to known what the end goal will be.

## Service or System level?

The depth with which the vulnerability can go is important to know where the machine with the target should go in the environment and whether it is a valuable target. This is also key to knowing whether the vulnerability is setup correctly and to what extent it can be automated.

## What background services are needed?

What the target services require to run will determine what extent is required for installation and also how much data and space is needed to maintain it in a vsphere environment.

## What date was the exploit published?

2017 is the cutoff date as anything before that date can be considered reasonably patched and not within the scope of the project.

## What tools and software is needed to actually exploit the target?

Any software needed for attacking the target will have to be provided to the student and has to run on the Kali box. Open source software is needed and has to not be pre built python installs  or programs and has to be developed.
