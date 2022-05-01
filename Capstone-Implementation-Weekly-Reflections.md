# Reflections

## Week 2
# Reflection

## What have I accomplished so far?

This week was focused on selection and research of the vulnerability and trying to determine if it would fit into the environment we are trying to build. I also started the process of constructing and documenting the vulnerable system in order for its use. Overall the goal was to get ready and to confirm this vulnerability. 

## Issues

The main issue I had was gaining more information on this topic as it was still very new and overall lacked extensive documentation. Also finding time to dedicate was difficult initially as my classes piled on the homework for the week and had to figure out a time schedule. I am working on this by utilizing my calendar more and by reaching out to other students whos capstone are also tied to the current vulnerability I'm looking at. 

## What ways have I grown?

I think I am becoming better at managing my time and overall trying to expand my skills with this project. I have become better at once I figure something out getting it done with minimal hiccups.

## What needs Improvement

Time management, I have some trouble still divvying up my time for this and my classes. I have not yet found a way to effectively do this and as such need to try to find ways to do that.

## What I need to account for

The timespan that the vulnerability has been known or and the lack of potential resources for study. 

## Week 3
# Reflection

## What have I accomplished so far?

This week was focused on the actual construction of the target box. This involved researching and then implementing different technologies and starting to attack the boxes. I have started this and have a working model of the box and now are working to get a working version of the attacks.   

## Issues

The main issues I have had is with a lack of experience in the types of setups needed. I first had to learn how to setup from a wget source for the Apache version and also try to begin attacking the box as with POC's. I have also had trouble reorienting how files and CGI configs work in a source install rather than an APT install. It has been a bit of a learning curve with different setups and processes and I am still stuck on the CGI part. 

## What ways have I grown?

I have learned a lot in the niche ways to operate with resources such as installing from source, pulling archived github commits and web based attacks through utilities such as Curl and the encoding. 

## What needs Improvement

The thing I need to improve is just getting things done a little quicker, as I from this point on have to be more aware of my timetable, because while it is not the end of the world with a delay making it a recurring situation is desirable for no one. 

## What I need to account for

Timing and the level of documentation involved as well as my other class needs. 

## Week 4

# Reflection

## What have I accomplished this week

This week I had a box built from source for my apache RCE and got a mediawiki box built that had score installed. However neither of there got to the point of successful exploitation so I am continuing to pursue these and to start redeploying the old box I sent my client last semester. This redeployment will pertain to changing the ansible script and re-planning the method of deployment to adapt to needed changes in the environment. 


## Issues

My main difficulties come from inexperience in source install and time management. For one since I installed the apache service from source I have had issues getting CGI to work so I am moving to looking at archived centos files to try and get get one that lets me install the desired service version not from source to allow those links to occur.

## What ways have I grown?

I have learned a lot in the niche ways to operate with resources such as installing from source, pulling archived github commits and web based attacks through utilities such as Curl and the encoding. I also have improved my understanding of how different technologies operate and work with each other. 

## What needs Improvement

Time management and being able to manage the load of other classes with the time I need to sink into getting these boxes to work. My classes assign a significant timeload of homework and therefore I need to take that into account when planning when to work on capstone. 

## What I need to account for

Documentation and what is more important in the short term, a box that I am stuck on or fixing and adapting an older box. 


## Week 5

# Reflection

## What have I accomplished this week?
This week was unfortunately less productive as I wanted. I was forced to focus on only the redeployment of Bree and thus I took an inventory of the software needed so we could have a localized server with the files to pull from. I generated new target flags and new passwords for accounts. I have also started to look for a possible centos distro with the version of apache I need. 

## Issues

My issue this week was underestimating the amount of time I would have to dedicate to my 480 class which wound up taking up the time I would have normally have had to do Capstone. I am planning on not repeating this and budgeting time better.

## What ways have I grown?

I have grown in my time management is getting better slowly and I am learning different ways to configure this service for the future redeploy. 

## What I need to account for

Timing and my other classes as well as the client needs on these boxes. 


## Week 6
# Reflection



## What have I accomplished this week?
This week I have accomplished the following:
- Update the Target Flags on Bree
- Update the Ansible Playbooks
- Update Configs for Environment changes

I also have a plan to build a new version on the cyber.local to avoid the dns issues and have reworked the configs in order to be based on hostname instead of IP. 

## Issues

The main issue was again a problem of time management. While I was able to do more work I again did not realize how much time I had to dedicate to other tasks and issue with this sprint's tasks.

## What ways have I grown?

I have grown in becoming more able to clearly identify my tasks and what is considered a successful sprint and what is not considered a successful sprint. 

## What I need to account for

Time and other homework/issues that I may have in achieving my goal.

## Week 7

# Reflection

## What have I accomplished this week?

This week I wrapped up the redeploy of Bree. I am currently working to rewrite my ansible script to fit better with current plans for deployment as well as generating the cockpit files to be used in the target and pulled over through ansible. 

## Issues

My issue was only in remembering how to do ansible efficiently and for getting the files all in place to be ready for a deployment/adapting to the new way of testing and deployment. I am going to be working on the ansible though so that should clear itself up as well as consulting Richard Nadeau who is more familiar with the technology. 

## What ways have I grown?

I have grown in learning ansible more and planning out my actions more efficiently 


## What I need to account for

Timing and the needs of the client in terms of a timeline. I have this issue a lot but it usually falls down to not anticipating the amount of work needed for other classes work and the issues with that.


## Week 8

# Reflection

## What have I accomplished this week?
Got the ansible for bree to almost done. I will be finishing the redeploy process over break and then moving back to the RCE deployment for the rest of the sprint as needed. I have automated every part possible of the box and have the attack planned out for the students to perform. Also I made the ansible more refined and capable for the target to speedup deployment time and resetting. 

## Issues
The only issue is the strange error occurring when copying the cockpit files from one deployment to another for automation. Through all my research the error that occurs should not be occurring however I still get it. I am currently planning a workaround or fix for the issue.

## What ways have I grown?

I have become more flexible and capable at ansible and have gotten back on the time management wagon.

## What I need to account for

This error, timing/other classes. Also getting the deployment ready so that the redeploy phase can be finished and a new box can be built. 

## Week 9

# Reflection

## What have I accomplished this week?

This week I got the redeploy of Bree done. I will be deploying the box and having Richie test it this week. I will also be testing a box Richie redeployed this week and then moving onto the RCE box for a week and if that is not working then moving to a different privilege escalation vulnerability. 

## Issues

- Moving files breaking
- Ansible Cobwebs

## What ways have I grown?

Learned to work a little more tediously, the issue of the copying of the files was solved by breaking the process down and then moving the storage folder. I also am more comfortable with ansible.


## What I need to account for

The end of the semester fast approaching. 

## Week 10

# Reflection
## What have I accomplished this week?
This week I moved on from the RCE box to a new Priv ESC that Devin wants as well as testing Prancing Pony. I also redeployed Bree and had Richie tests it and Devin deployed it to the range for students to start to exploit it. I am also choosing a new vulnerability for the 

## Issues
- N/A
- RCE Box no longer being needed


## What ways have I grown?
- Better at ansible
- Better at time management
- Better at Communication

## What I need to account for
The end of the semester fast approaching. And the nearing of the last sprint/needs of Devin for the new targets.

## Week 11

# Reflection
## What have I accomplished this week?

This week I focused on the initial stage of finding and testing vulnerabilities and seeing where they fit into different areas. I focused on two vulnerabilities, a Metasploit UAC bypass priv esc and an hp event management arbitrary execution vulnerability.

## Issues

This week was focused on testing vulns and getting ready to run with so that was my focus so I did not have any major issues. Just unsuccessful vulnerabilities. 

## What ways have I grown?

Again this week was testing on windows boxes so I guess the only way that I really grew was learning and becoming more familiar with certain weak points in the 

## What I need to account for

I guess timing as the semester winds down and I have to deal with the wrapping up of classes. 

## Week 12

# Reflection
## What have I accomplished this week?

I was able to get the vulnerability to be exploited and to function correctly. I am now working to ready the machine for deployment and for the ansible script to start being written. The vulnerability is https://www.exploit-db.com/exploits/50011 and it is exploited with this script:
https://github.com/secnigma/CVE-2021-3560-Polkit-Privilege-Esclation

## Issues

- My "graphical" Install lost its graphics
- Learning how polkit is important
- How to install old packages


## What ways have I grown?

I learned about polkit and how it functions and also how crazy simple it is to mess up a software. 
 

## What I need to account for

I guess timing as the semester winds down and I have to deal with the wrapping up of classes. 

## Week 13

# Reflection
## What have I accomplished this week?

This week I got my vulnerability working and I demoed it for Devin now I am working on actually making, documenting and deploying the box. Then I will move on to automation. I also found the ISO needed to run the vuln without reverting Polkit and possibly breaking the box.

## Issues

The main issue I faced was finding out how to get the right polkit verison but this was fixed by finding an older ISO of Ubuntu 20.0 v1. 


## What ways have I grown?

I learned that reverting polkit can break an entire ubuntu install and that was interesting. Also I learned how a chase attack works. 


## What I need to account for

Time as the semester is winding down. 

