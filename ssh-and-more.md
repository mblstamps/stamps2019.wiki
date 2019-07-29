# Setting up our computers & connecting to a remote computer using ssh

## Setting up our computers: Installation Bonanza!

During this lesson, we aim to have a Unix-like terminal and R & RStudio installed on everyone’s local system. We’ll take a half hour to do this. There is help for both if you’d like on [this page here](https://github.com/mblstamps/stamps2019/wiki/installation-help). As we will be moving forward tonight with using the Unix command line on your computer, try to prioritize getting that done first. Please put up a pink sticky if you need help installing anything locally. We’ll come around and look for specific programs as well. 

## Connecting to a remote computer using ssh

In the course we’ve been using remote computers. We’ve been accessing them by going through a web interface so far, but there is a more typical way to access them. That way is using a command called `ssh`, and we will be covering how to use that in this lesson. 

Why use a remote computer? Often times, our laptops and desktops are not powerful enough to do the analyses we want. For example, a typical dada2 workflow will take >8GB of ram, while a megahit assembly will take at minimum the amount of ram that you have in gigabytes of sequencing data (it needs to look at all the data at once). In cases like this, you will need to use a remote computer like the ones you have been using in the workshop. 

There are a few places you can look for these resources. We have links to those things (linked below), and talk to us if you want to figure out how you can do your remote computing after the workshop. Please, please talk to us. It will be much easier for us to help you figure it out now than you on your own when you get back! 

So, the computers we’ve been using throughout the class are remote computers. They’re actually located in Texas and Indianna in massive rooms that require special AC units to keep the servers cool (side note -- with the really cold weather in Indiana, there was a jetstream outage because those computers couldn’t run at the appropriate temperature). 

<img align="center" width="90%" src="https://github.com/mblstamps/stamps2019/blob/master/ssh-key-authentication-article-image-2000x1000.png">

We’ve been accessing these remote computers through Jupyter notebook and R Studio, and that’s been great! But not every remote computer is going to have access like that.

What they will all have is `ssh`. It’s a direct connection to those remote computers. It will put you at the command line of your remote computer. 

We learned some general Unix commands at the start of the workshop, like `head` and `cp`. `ssh` Is just another command, it requires one positional argument that specifies where we want to connect to – we can provide this by specifying: 1) our remote instance user name (which is also our group names); 2) followed by the “@“ symbol; and then 3) the IP address of our remote instance. This looks something like this:

```
username@IP_address
```

Here’s an example of what this would look like for someone in the group “stamps19”, though it won’t work because it’s not the right IP address:
```
ssh stamps19@162.259.122.12
```

We can get our correct user name and IP address from the [page we’ve been using to link to our Jupyter and RStudio environments](https://hackmd.io/@astrobiomike/stamps2019). 

Try to connect to your remote instance using `ssh`!

After we do, we are in our cloud computers just like if we used the Jupyter link we used before :) 

We can exit with `exit`.

## Resources

### Cloud Compute

#### Amazon Web Services

Pros: anyone can use AWS any time! It's very reliable, and allows access to really large computers.  
Cons: $$$  
[Instructions](https://datacarpentry.org/genomics-workshop/AMI-setup/index.html) for how to start an AWS Instance  


#### Jetstream

Pros: Free, allows access to the exact computers we are using during STAMPS.  
Cons: Have to apply, limited computer sizes (~120GB Ram), sometimes finicky.  
[Instructions](https://angus.readthedocs.io/en/2019/jetstream/boot.html) for how to start an Jetstream Instance  

### Institutional HPCs

Sometimes, institutions have their own high performance compute clusters. Usually, institutions prepare their own guidelines on how to interact with these systems.

A general overview of how clusters work can be found [here](https://angus.readthedocs.io/en/2019/Intro_to_Cluster.html).


HOMEWORK: [Homework Google doc](https://docs.google.com/document/d/1iWk8XKoe-wf3PWsfI0CAfLHag-YproJDtN0n7YZz7kE/edit#)

On this Google doc, under your name, answer the question: 
"I have a working Unix-like command line on my local computer: yes/no"
"I have installed and open RStudio on my local computer: yes/no"
"I have installed the ‘tidyverse’ package in R on my computer: yes/no"
"My plans for remote computing are:  And fill in the info"

